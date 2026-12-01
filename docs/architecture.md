# Architecture d'OtherSelf

Vue d'ensemble. Les choix, les mesures et les solutions écartées sont détaillés par thème :

- [capture-audio.md](capture-audio.md) : son du recruteur, écho ;
- [voix.md](voix.md) : voix, silences, phrases d'attente ;
- [moteur.md](moteur.md) : ouverture, prompt, LLM ;
- [avatar.md](avatar.md) : avatar 3D, secours, états ;
- [marqueur-ia.md](marqueur-ia.md) : marquage et voyant ;
- [injection.md](injection.md) : caméra et micro injectés, pause, rythme du dessin, tests.

OtherSelf est une extension Chromium (Manifest V3, WXT) sans serveur. Firefox n'est pas pris en charge aujourd'hui : les
scripts de build existent, mais le code dépend de `chrome.offscreen`. L'extension travaille dans trois contextes :

- les **pages de l'extension** : le popup, qui prépare l'avatar et lance tout le reste ;
- l'**onglet de l'entretien**, où un script injecté à la demande remplace la caméra et le micro, et où un pont relaie
  le son ;
- le **document offscreen** de l'extension, qui fait tourner le pipeline voix.

Par défaut, seules la transcription et la rédaction des réponses passent par l'API OpenAI ; le reste tourne dans le navigateur. La
voix est synthétisée en local par Piper : seul son modèle est téléchargé, une fois, depuis Hugging Face, sans qu'aucune
donnée de l'entretien ni du candidat soit envoyée.

L'extension doit rester utilisable sur une machine modeste (ordinateur portable de quelques années). Le VAD, Piper et le
rendu de l'avatar sont les seuls traitements lourds exécutés localement. Sans GPU utilisable par le navigateur, l'avatar
de secours remplace le 3D. Le document offscreen n'est pas isolé (cross-origin), mais Piper utilise quand même plusieurs
threads (voir [voix.md](voix.md)).

`entrypoints/background.ts` est vide : le popup et la page recruteur lancent l'activation (`lib/activation.ts`), et les
appels à l'API partent du document offscreen.

## Vue d'ensemble

```mermaid
flowchart TB
  subgraph EXT["Extension"]
    POPUP["Popup<br/>Activer / Pause / Retirer"]
    PREP["Préparation de l'avatar<br/>avatar-assets.ts · vrm-assets.ts"]
    subgraph OFF["Document offscreen : pipeline voix"]
      VAD["Détection de parole<br/>Silero VAD"]
      CONV["Tour de parole<br/>conversation.ts<br/>révélation, états, découpe"]
      ENGINE["Moteur conversationnel<br/>llm-engine.ts<br/>contrat engine.ts"]
      TTS["Synthèse vocale<br/>Piper, locale"]
      MON["Retour audio<br/>pour l'utilisateur"]
    end
  end

  subgraph TAB["Onglet de l'entretien"]
    subgraph MAIN["Script injecté, monde MAIN"]
      SHARE["Son de l'onglet partagé<br/>share-tab.ts"]
      RENDER["Rendu de l'avatar<br/>VRM three.js, repli sur le secours<br/>+ marqueur IA en dernier"]
      VOICE["Voix de l'avatar<br/>page-audio.ts"]
      INJ["Caméra et micro injectés<br/>inject.ts"]
    end
    BRIDGE["Pont<br/>bridge.content.ts, monde isolé"]
    PLATFORM["Plateforme d'entretien<br/>Meet, etc."]
  end

  subgraph CLOUD["Services externes"]
    STT["OpenAI<br/>transcription"]
    LLM["OpenAI<br/>réponse en streaming"]
    HF["Hugging Face<br/>modèle de voix Piper<br/>téléchargé une fois"]
  end

  POPUP --> PREP
  PREP -->|"images et modèle 3D"| INJ
  POPUP -->|"crée"| OFF
  PLATFORM -->|"son du recruteur"| SHARE
  SHARE -->|"PCM 24 kHz"| BRIDGE
  BRIDGE --> VAD
  VAD -->|"prise de parole"| CONV
  CONV <-->|"audio / texte"| STT
  CONV <-->|"ce que le recruteur a dit / texte en flux"| ENGINE
  ENGINE <-->|"profil + question / réponse"| LLM
  CONV -->|"révélation, déclaration, réponse"| TTS
  HF -.->|"modèle de voix seulement"| TTS
  TTS --> MON
  TTS -->|"voix PCM"| BRIDGE
  BRIDGE --> VOICE
  VOICE -->|"piste micro"| INJ
  VOICE -->|"niveau de la voix"| RENDER
  RENDER -->|"canvas 1280×720"| INJ
  INJ -->|"getUserMedia remplacé"| PLATFORM
```

### Popup et préparation de l'avatar

`entrypoints/popup/main.ts`. Au clic sur « Activer sur cet onglet », le popup lit `config.local.json` (copié dans le
build sous `local/`), puis prépare l'avatar :

- `lib/fallback-assets.ts` prépare toujours l'avatar de secours : fond et personnage composés, zones des yeux et de la
  bouche, position du marqueur, à partir des images de `avatar/secours/` rendues à l'avance depuis le modèle 3D
  (`npm run vrm -- fallback`) ;
- `lib/vrm-assets.ts` (rendu `vrm`, par défaut) lit `avatar/otherself.vrm`, calcule le cadrage d'après les os du
  squelette (`lib/vrm-frame.ts`) et rastérise le fond ;
- `lib/avatar-assets.ts` rend le marquage « IA » dans la police embarquée (la page ne peut pas la charger).

Le popup injecte ensuite `content.js` (monde MAIN) et `bridge.js` (monde isolé) dans l'onglet actif, avec
`scripting.executeScript` : la page reçoit des images et le modèle 3D, jamais la configuration ni la clé API. Il crée
enfin le document offscreen. Permissions : `activeTab`, `scripting`, `offscreen`, rien d'autre.

### Pipeline voix

Dans le document offscreen (`entrypoints/offscreen/main.ts`, `lib/conversation.ts`). Le tour de parole est séparé du
moteur conversationnel par un contrat (`lib/engine.ts`) : voir [moteur.md](moteur.md).

- **Écoute** : le bouton OtherSelf injecté dans la page ouvre la fenêtre de partage standard de Chrome sur l'onglet
  courant, son compris (`lib/share-tab.ts`). La vidéo du partage est arrêtée aussitôt ; le son, c'est-à-dire ce que la
  plateforme joue vraiment, part en PCM 24 kHz vers le document offscreen par le pont. Il ne contient ni le micro de
  l'utilisateur ni la voix de l'avatar.
- **Détection de parole** : Silero VAD v5 en WebAssembly (`lib/vad.ts`) découpe le son en prises de parole ; la fin
  d'une question est un silence de `silenceMs` (800 ms).
- **Transcription** : session Realtime d'OpenAI (`gpt-live-transcribe`), alimentée pendant que le recruteur parle ; repli
  sur `/v1/audio/transcriptions` (`gpt-transcribe`) (`lib/stt.ts`).
- **Réponse** : le moteur conversationnel (`lib/llm-engine.ts`) reçoit la transcription et rend le texte en flux :
  Chat Completions en streaming (`gpt-6-luna` par défaut), avec un prompt système qui contient le profil (reçu par
  `lib/profile.ts`) et interdit d'inventer (`lib/llm.ts`, `lib/prompt.ts`). Le tour de parole découpe ce flux en
  phrases pour la voix et calcule les états de l'avatar.
- **Synthèse vocale** : Piper en WebAssembly dans des workers (`lib/tts.ts`, deux voix en parallèle si la machine le
  permet), phrase par phrase au fil du streaming (`lib/chunks.ts`), voix normalisée à −18 dBFS. Le modèle de voix est téléchargé une seule fois depuis Hugging Face
  (simple téléchargement de fichier, aucune donnée de l'entretien ni du candidat envoyée), puis gardé dans le stockage
  privé de l'extension ; la synthèse se fait ensuite entièrement en local.
- **Révélation et déclaration** : à la fin de la première prise de parole du recruteur, l'avatar annonce qu'il est une
  IA, puis lit `messageText` s'il est configuré, avant toute réponse ; ce texte fixe (`lib/disclosure.ts`) est joué par
  le tour de parole et ne passe jamais par le moteur.
- **Retour** : la voix repart vers la page par le pont, et l'utilisateur l'entend par le document offscreen
  (`lib/monitor.ts`), jamais par les haut-parleurs de l'onglet, dont le son est partagé.

### Rendu de l'avatar et marqueur IA

Dans la page (`lib/inject.ts`), à la première demande de caméra :

- **VRM** (`lib/avatar-vrm.ts`) : three.js et three-vrm dessinent le modèle dans un canvas WebGL hors DOM, à fond
  transparent. Il est recopié à chaque image dans le canvas 2D de 1280×720, par-dessus le fond.
- **Secours** (`lib/avatar.ts`) : si WebGL est logiciel (SwiftShader, llvmpipe), si le modèle ne se charge pas ou si le
  contexte WebGL est perdu, l'avatar de secours (images rendues depuis le même modèle, sans respiration ni mouvement
  de tête) prend le relais dans le même canvas, sans changer de piste vidéo.
- **Marqueur IA** (`lib/badge.ts`) : marquage « IA » imprimé sur la veste et voyant d'état sur la languette du col
  (bleu, ambre, vert selon l'état), peints en dernier dans le canvas 2D, à chaque image où l'avatar est visible, près du
  visage pour survivre aux recadrages. Ils font partie de l'image envoyée : la plateforme ne peut pas les masquer.
  L'image de pause, sans avatar, l'indique en toutes lettres.

### Injection de la caméra et du micro

`lib/inject.ts` remplace `getUserMedia` et `enumerateDevices` dans l'onglet, et propose un faux périphérique « Avatar IA
– OtherSelf ». La caméra est le canvas capturé à 30 images/s (`captureStream`). Le micro est une piste Web Audio où
`lib/page-audio.ts` joue la voix de l'avatar. La plateforme reçoit des pistes ordinaires. « Retirer complètement »
remet les fonctions d'origine et arrête les pistes ; la pause, elle, ne les arrête jamais
([injection.md](injection.md)).

### Ce qui reste local, ce qui passe par OpenAI

| Local, dans le navigateur | API OpenAI (clé de l'utilisateur, à ses frais) |
| --- | --- |
| Partage du son de l'onglet, routage audio, pont | Transcription : son du recruteur pendant ses prises de parole |
| Détection de parole (Silero VAD) | Réponse : prompt système avec le CV et les notes, transcription des questions |
| Synthèse vocale (Piper, modèle téléchargé une fois depuis Hugging Face), retour audio | Synthèse vocale OpenAI seulement si `ttsProvider` vaut `openai` (pas par défaut) |
| Rendu de l'avatar (WebGL ou secours), marqueur IA, injection | |

La clé API reste dans les pages de l'extension, n'est envoyée qu'à OpenAI et n'est jamais transmise à la page de la
plateforme. `LICENSE` et `THIRD_PARTY_NOTICES.md` sont copiés dans l'extension construite. Hugging Face ne sert qu'à télécharger le modèle de voix Piper, une
fois, sans clé ni donnée de l'entretien ou du candidat (comme toute requête web, ce téléchargement fait connaître
l'adresse IP) ; le modèle est ensuite gardé dans le stockage privé de l'extension et la synthèse se fait en local.

## Animation de l'avatar

### Du son de la voix à la bouche

```mermaid
flowchart LR
  P["Piper<br/>voix normalisée −18 dBFS"] -->|"pont, PCM"| B["page-audio.ts<br/>lecture dans le micro injecté"]
  B --> A["AnalyserNode<br/>niveau RMS, 1024 échantillons"]
  A -->|"à chaque image, 30/s"| M["MouthAnimator<br/>lissage et seuils"]
  M --> F{"Forme<br/>repos · M · E · A · O"}
  F -->|"avatar de secours"| S["image de bouche"]
  F -->|"avatar VRM"| V["expressions aa ih ou ee oh<br/>transitions 45 ms / 80 ms"]
```

Le niveau est mesuré sur la piste du micro injecté, c'est-à-dire sur la voix réellement envoyée à la plateforme : la
bouche suit ce qu'entend le recruteur, sans décalage dû à la synthèse ou au pont.

`MouthAnimator` (`lib/avatar.ts`) lisse ce niveau (montée rapide, coefficient 0,6 par image ; descente 0,35), puis
choisit une forme :

| Niveau lissé (RMS) | Forme |
| --- | --- |
| moins de 0,015 | repos |
| 0,015 à 0,035 | M (lèvres fermées) |
| 0,035 à 0,095 | E |
| 0,095 et plus | A ou O, en alternance à chaque nouvelle ouverture |

Une forme est gardée au moins 70 ms, pour éviter le scintillement.

L'avatar VRM traduit chaque forme en poids d'expressions VRM (`lib/avatar-vrm.ts`) :

| Forme | aa | ih | ou | ee | oh |
| --- | --- | --- | --- | --- | --- |
| repos | 0 | 0 | 0 | 0 | 0 |
| M | 0 | 0 | 0 | 0 | 0 |
| E | 0 | 0,3 | 0 | 0,6 | 0 |
| A | 0,8 | 0 | 0 | 0 | 0 |
| O | 0 | 0 | 0,2 | 0 | 0,7 |

Chaque poids rejoint sa cible de façon exponentielle : constante de temps de 45 ms à l'ouverture, de 80 ms à la
fermeture. Les formes s'enchaînent donc sans saut.

### Yeux, tête, corps

Les réglages qui dépendent de l'état sont dans `STATE_STYLES` (`lib/avatar-states.ts`) ; le choix des états est décrit
dans [avatar.md](avatar.md).

| État | Clignements | Saccades : intervalle, amplitude (côté / haut-bas) | Coup d'œil | Respiration |
| --- | --- | --- | --- | --- |
| Inactif | 2,5 à 6 s | 1,2 à 3,5 s, 3° / 1,8° | 30 % | 12 par minute |
| Écoute | 2,8 à 6,5 s | 1,5 à 4 s, 0,6° / 0,4° | jamais | ≈ 14 par minute |
| Réflexion | 3,5 à 7 s | 1,2 à 3,5 s, 0,5° / 0,4°, regard posé de côté | jamais | ≈ 14 par minute |
| Parole | 2,5 à 6 s | 1,2 à 3,5 s, 1° / 0,7° | 8 % | ≈ 19 par minute, jusqu'à 24 selon la voix |

- **Clignements** : yeux fermés 110 ms, parfois deux de suite (15 %, 180 ms d'écart). L'avatar VRM
  ferme les paupières en 25 ms environ et les rouvre en 50 ms (expression `blink`).
- **Regard** : vers la caméra, par les os des yeux du modèle, avec de petites saccades ; en réflexion, il est posé de
  côté et vers le haut. Le coup d'œil est un bref regard de côté et vers le haut (5 à 9°, 1 à 5°), pendant 0,5 à 1,1 s.
  Les yeux se déplacent en une trentaine de millisecondes.
- **Tête** : dérive lente (sinusoïdes de 0,04 à 0,3 Hz, jusqu'à 2,2° de rotation, 1,4° d'inclinaison avant, 1,2° de
  côté), réduite en écoute et en réflexion. Elle suit un peu le regard. Elle s'incline et hoche aux courtes pauses quand
  l'avatar écoute ; des mouvements plus rapides s'ajoutent quand il parle. Le mouvement est réparti entre le cou (40 %)
  et la tête (60 %).
- **Respiration** : rythme selon l'état. La poitrine se soulève (jusqu'à 0,9°),
  les épaules montent de 0,7°, et les bras compensent pour que les mains ne bougent pas. Le buste se balance très
  légèrement (moins de 1°).
- **Pose des bras** : VRoid exporte en T-pose ; les bras sont baissés le long du corps (72°), coudes à peine pliés.
- **Cheveux** : physique du modèle (spring bones VRM, 69 articulations), mise à jour à chaque image. Avant la première
  image, 60 images de physique laissent les cheveux retomber depuis la T-pose.

### Partagé avec l'avatar de secours, propre au VRM

| Partagé | Propre au VRM |
| --- | --- |
| Mesure du niveau de la voix et choix de la forme de bouche (`MouthAnimator`) | Poids des expressions et transitions lissées |
| Rythme des clignements (`BlinkAnimator`) | Fermeture progressive des paupières |
| Marqueur IA (marquage et voyant), peint par l'appelant | Regard, saccades, mouvements de tête, respiration, pose des bras, physique des cheveux |
| | Plan serré par les os (cheveux à y = 54, languette du col à y = 470) ; marquage qui suit le tissu |

L'avatar de secours n'a que cinq images de bouche et trois d'yeux (ouverts, fermés, regard de côté), rendues à l'avance
depuis le modèle 3D ; il ne redessine que les zones des yeux, de la bouche et du marqueur à chaque image.

### Limites actuelles

- **Synchronisation par le volume, pas par les phonèmes** : la bouche s'ouvre selon l'intensité de la voix, pas selon le
  son prononcé. Un « o » fort peut donner la forme A, l'alternance A / O est arbitraire, et les lèvres ne se ferment pas
  sur les « m », « b » ou « p » au milieu d'un mot.
- **Piste reportée** : piloter la bouche par le texte. piper-tts-web ne renvoie que l'audio, et les voix Piper standard
  ne donnent pas la durée des phonèmes. Il faudra soit réexporter la voix avec les durées, soit aligner les phonèmes sur
  l'audio, puis associer chaque phonème à une expression VRM, synchronisée sur la lecture réelle de la voix.
