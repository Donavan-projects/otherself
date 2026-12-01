# Voix de l'avatar

Choix de la voix, synthèse, silences et phrases d'attente. Réglages utilisateur et licences des voix :
[config.md](config.md). Les mesures viennent de la machine de référence (i7-4720HQ, 8 fils d'exécution, 16 Go). Une
vitesse de « 0,2 × » signifie que la synthèse prend 0,2 fois la durée de l'audio : plus c'est petit, plus c'est rapide.

## Voix et réglages

Les valeurs par défaut sont dans `lib/config.ts` (`voice`, `openaiVoice`, `pitchSemitones`). Les champs de
`config.local.json` l'emportent.

- **Piper** : `en_US-norman-medium` (LibriVox, domaine public, entraînée de zéro), +1,5 demi-ton, 0,15 à 0,20 ×.
- **Jamais `en_US-joe-medium` ni `en_US-libritts_r-medium` pour une publication** : elles sont affinées à partir de
  `lessac` (licence Blizzard 2013, recherche).
- **Réglages Piper** (`DEFAULT_PIPER_SCALES`) : `length_scale` 0,92, `noise_scale` 0,8, `noise_w` 1. Le débit est
  environ 7 % plus vif. L'écart de variation de hauteur n'est pas net : le choix a été fait à l'oreille.
- **Niveau** : voix normalisée à −18 dBFS RMS, crête ≤ −1 dBFS.
- **Hauteur** (`pitchSemitones`) : synthèse avec `length_scale` × f, où f = 2^(n/12), puis audio déclaré à une fréquence
  f fois plus haute (équivaut à un `playbackRate` de f). Le débit ne change pas, les durées calculées restent justes et
  la bouche suit le son joué. Le surcoût théorique de 6 à 12 % (+1 à +2 demi-tons) se perd dans la variation d'une
  synthèse à l'autre (−16 à +16 %).

### Option `ttsProvider: "openai"`

`gpt-4o-mini-tts`, voix `ash` par défaut, PCM en streaming. Le premier son arrive en 0,4 à 1,2 s, mais le flux est
parfois plus lent que le temps réel, ce qui crée des trous (2 appels sur 7 : 11 et 16 s pour 4,7 et 7,2 s d'audio).
L'option n'a donc pas été retenue pour la démo.

## Prononciation (`lib/pronunciation.ts`)

`pronunciations` associe un mot à une graphie phonétique. Elle remplace des mots entiers, sans tenir compte de la casse,
dans le seul texte envoyé à Piper (`withPronunciations`, offscreen). Elle ne touche ni le LLM, ni la transcription
« Avatar : … », ni la voix OpenAI.

Défaut : `Nova → Nohvuh`, choisi d'après les phonèmes d'eSpeak NG :

| Graphie | Phonèmes | Remarque |
| --- | --- | --- |
| Nova, Nohvah, Nowvah, Novah, Nohva | nˈəʊvə | schwa final, que norman colore en « er » ; Nova dure 0,63 s |
| **Nohvuh** | nˈəʊvʌ | retenue : un seul accent, durée proche de Nova (0,68 s) |
| Nohvaa, Nohvar | nˈəʊvɑː | 0,88 s |
| Noh-vah | | deux accents |

Le worker Piper renvoie les phonèmes reçus par le modèle (`phoneme_id_map` inversée). La page voices les affiche :
`voices.html?prononcer=Nova:Nohvuh,Nohvaa,Noh-vah`.

## Threads de Piper (`lib/tts.worker.ts`)

piper-tts-web demande `navigator.hardwareConcurrency` threads à ONNX Runtime. ONNX les accepte dès que
`SharedArrayBuffer` existe, ce qui est le cas des pages d'extension, même non isolées (cross-origin). Chaque voix
occupait donc tous les cœurs, et deux voix à 8 threads tombaient à 0,4-0,8 ×.

Le worker impose le nombre voulu (`limitThreads`). Deux voix se partagent les fils de la machine, soit 2 × 4 sur 8 fils.
Au-delà de 2 threads, Piper ne gagne presque plus. Le VAD, lui, est volontairement limité à un thread (`lib/vad.ts`).

Mesures au banc des silences (6 questions, au repos) :

| Voix × threads | Vitesse par voix | Processeur |
| --- | --- | --- |
| 1 × 8 | 0,24 × | 193 % |
| 1 × 2 | 0,26 × | 79 % |
| **2 × 4** | 0,32 × | 117 %, aucune attente |
| 2 × 1 | 0,46 × | non relevé |

Avec 3 cœurs occupés, l'ancien réglage donnait 0,44 × et un trou ; 2 × 4 donne 0,52 ×, aucun trou et une attente de
2,1 s.

## Silences dans la voix

Un recruteur automatisé peut prendre un silence de 700 ms pour la fin de la réponse. `lib/silences.ts` mesure donc les
silences à partir des heures de lecture renvoyées par la page (`playback-chunk`). Il en donne la cause : attente du LLM,
synthèse en retard, transport ou pause voulue (logs `[tts] silences de…`). Dans les mesures, le LLM n'en a jamais été la
cause.

1. **Deux voix Piper en parallèle** (`lib/voice-pool.ts`, `lib/avatar-voice.ts`) si la machine a au moins 4 fils
   d'exécution. Le premier morceau d'une réponse part seul, dès que son texte est écrit : en parallèle, il sortait
   1,7 fois plus lentement. Les suivants partent après lui. Exception : un morceau part tout de suite si, d'après le
   modèle de vitesse, il ne serait sinon pas prêt avant la fin de la voix qui le précède.
2. **Phrases entières** (`lib/chunks.ts`) : pas de coupure aux virgules, sauf dans une phrase de plus de 30 mots, et
   jamais devant une conjonction ou une préposition. Couper aux virgules brisait l'intonation et ajoutait des pauses
   dans les énumérations.
3. **Pauses régulières** (`lib/speech-pacing.ts`) : les silences de début et de fin de morceau sont retirés, et une pause
   fixe de 250 ms suit chaque phrase. Les silences intérieurs de plus de 350 ms sont ramenés à 300 ms. Avec `noise_w` à
   1, Piper produit des débuts de 500 à 800 ms et des pauses de plus de 700 ms à une virgule.
4. **Attente avant de jouer** (`lib/speech-queue.ts`), avant le premier morceau seulement et de 4 s au plus. Si les
   morceaux déjà écrits risquent d'arriver après la fin de la voix qui les précède, le début est retardé d'autant. La
   prévision utilise un modèle de vitesse appris, majoré de 30 %, avec une marge de 350 ms depuis que le premier morceau
   part seul. Il n'y a jamais d'attente au milieu d'une réponse : elle allongerait le trou.

**Résultats** (recruteur impatient, 700 ms) : 2 réponses coupées sur 11 avant ces corrections, 0 sur 11 dans la version
retenue. Avec une marge de 200 ms, 1 sur 11 était coupée (trou de 697 ms).

**Banc** : `npm run bench:silences` (manuel, payant), ou `voices.html?silences` (payant aussi), avec la même voix et la
même file qu'en entretien. `&voix-paralleles=` et `&threads=` permettent de comparer les réglages.

## Délai avant la réponse

L'objectif initial était de moins de 1,5 s entre la fin de la question et le début de la réponse. Il n'est pas atteint :
sur la machine de référence, **la médiane est d'environ 3,9 s**. Les étapes ci-dessous se chevauchent en partie.

| Étape | Durée médiane |
| --- | --- |
| Silence de fin (`silenceMs`, gardé à 800 ms) | 800 ms |
| Transcription (API) | ≈ 640 ms |
| Premier mot du LLM | ≈ 680 ms après la transcription |
| Synthèse de la première phrase | 1,0 à 1,4 s ; ≈ 0,8 s avec une première phrase plus courte |
| Acheminement | ≈ 100 ms |
| Attente de sécurité | 0 (jusqu'à 1,7 s) |

Une première phrase plus courte (3 à 8 mots) n'a pas réduit ce délai : l'attente de sécurité pour la phrase suivante
absorbe le gain. Il faudrait un processeur plus rapide ou une marge plus faible, au risque de couper des réponses.

## Phrases d'attente (`lib/fillers.ts`)

Elles sont gérées par `Conversation.maybeFiller` et `scheduleFiller`, hors du moteur : elles ne vont ni au LLM ni dans
l'historique. Elles sont rares.

**Quand**
- Seulement après une vraie question : un point d'interrogation ou une tournure interrogative, et 4 mots au moins.
  Jamais après une conclusion ou un au revoir.
- Seulement si le délai prévu atteint 4 s (moyenne glissante du moment où la réponse est prête). Une réflexion de 2 à
  3 s reste naturelle : le regard et le voyant ambre la montrent déjà.
- Pas pour deux réponses de suite, sauf si le délai prévu atteint 6 s.
- Jamais pendant l'ouverture, donc jamais avant la révélation, ni pendant que le recruteur parle.

**Lesquelles**
- Six phrases de trois mots ou plus en anglais (« Let me see. », « Give me a second. »…) et leurs équivalents français,
  tirées sans remise dans l'entretien.
- Jamais un mot isolé : Piper rend mal « Okay. » (2,1 s), « Right. » (1,4 s) ou « Hmm. ».
- Une phrase dont la durée par lettre dépasse de 50 % la médiane est jugée déformée et écartée au démarrage.
  « Let me see. » est à la limite (×1,37 à ×1,72 selon la synthèse). Validation à l'oreille : `voices.html?jeu=attente`.

**Calage** : la phrase doit finir, pause d'environ 300 ms comprise, au début prévu de la réponse
(`SpeechQueue.predictedStart`). Ce calcul inclut la synthèse du premier morceau et l'attente avant de jouer, et il est
refait à chaque morceau écrit. La phrase n'est pas jouée si la réponse est prête avant, ou si elle finirait après le
début prévu (dépassement toléré : 150 ms). Elle est marquée `[phrase d'attente]` dans le SRT.

## Moteurs de voix écartés (29/10/2026)

**Ne pas refaire ces tests sans élément nouveau** : machine plus rapide, multi-thread vérifié ou WebGPU fiable. En
WebAssembly, tous les moteurs mesurés étaient à peu près au temps réel ou plus lents, contre 0,15 à 0,20 × pour Piper
medium. Ces mesures ont été notées « sur un thread », mais le nombre réel n'a pas été revérifié depuis la découverte
décrite dans « Threads de Piper ».

| Moteur | Vitesse | Autres raisons |
| --- | --- | --- |
| **Pocket TTS** (Kyutai, code MIT, poids CC BY 4.0 en accès conditionné ; voix Michael = VCTK p360, CC BY 4.0) | non mesurée, estimée à 0,7-1,1 × | Pas de portage navigateur prêt avec Michael. phonon-tts demande une conversion et des poids auto-hébergés. L'export ONNX de KevinAHM n'a pas Michael, porte un fichier de licence CC BY-NC et charge ONNX Runtime depuis un CDN. |
| **Kokoro-82M** (Apache 2.0) | 3 à 3,5 × | Voix `am_echo` peu entraînée, en partie sur de l'audio synthétique de TTS commerciaux, provenance non documentée. kokoro-js ne gère que l'anglais ; la seule voix française, `ff_siwis`, est féminine. |
| **KittenTTS 0.8** (poids Apache 2.0) | nano-int8 et micro : 0,8 à 1,06 × ; mini : 1,8 à 2 × | Provenance des voix non documentée. Pas de paquet navigateur officiel : `@kittentts/web` n'existe pas, kitten-tts-js est non officiel. |
| **Piper `libritts-high`** | 1,3 à 1,5 × | Trop lent. `libritts_r-medium` est affinée à partir de `lessac` (à éviter pour une publication). |
| **Piper `ljspeech-high`** | 1,25 à 2,7 × | Trop lent. |

**WebGPU** n'est pas fiable sous Linux avec un GPU ancien (aucun adaptateur proposé par Chrome sur la GTX 960M). On ne
peut pas compter dessus pour les utilisateurs.

**Multi-thread par COOP/COEP** : cette piste supposait que le multi-thread exigeait des pages isolées, et donc une
modification du manifeste. Piper utilise déjà plusieurs threads sans cela. Le gain noté à l'époque était nul en
« medium » et de ×2 en « high » ; ces chiffres ne sont pas revérifiés.
