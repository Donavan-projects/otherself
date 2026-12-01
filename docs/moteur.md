# Le moteur conversationnel et son contrat

Le **moteur conversationnel** décide quoi répondre ; le reste de l'extension décide quand et comment le dire, et
garantit la transparence. Les deux sont séparés par un contrat décrit dans un seul fichier de types,
[`lib/engine.ts`](../lib/engine.ts), pour qu'un autre moteur (agent externe, autre service) puisse un jour remplacer
l'actuel sans toucher au reste. Aucun connecteur n'existe aujourd'hui : c'est une possibilité préparée, pas une
fonction.

## Qui fait quoi

```mermaid
flowchart LR
  subgraph EXT["Extension (garanties hors du moteur)"]
    TURN["Tour de parole<br/>conversation.ts<br/>VAD, transcription, écho,<br/>interruption, découpe en phrases,<br/>états et hochements"]
    DISC["Révélation, rappel court,<br/>déclaration<br/>disclosure.ts, texte fixe"]
    VOICE["Voix<br/>Piper + prononciation"]
    RENDER["Rendu<br/>avatar, marqueur IA, voyant"]
  end
  subgraph ENG["Moteur (remplaçable)"]
    LLM["llm-engine.ts<br/>prompt, historique,<br/>humour"]
  end
  PROFILE["Source du profil<br/>profile.ts"]
  PROFILE -->|"profil, à la création"| LLM
  TURN -->|"HeardTurn : ce que le recruteur a dit"| LLM
  TURN -->|"événements : reset, pause, reprise ;<br/>interruption = signal abandonné"| LLM
  LLM -->|"texte à dire, en flux"| TURN
  DISC --> TURN
  TURN -->|"phrases"| VOICE
  VOICE -->|"audio"| RENDER
  TURN -->|"RenderEvent : états, hochements"| RENDER
```

**Le moteur** (`ConversationEngine`) :

- reçoit son profil à la création, par la source du profil (`ProfileSource`, [`lib/profile.ts`](../lib/profile.ts)),
  jamais autrement ; format du profil : [profil.md](profil.md) ;
- reçoit chaque prise de parole du recruteur, déjà transcrite, avec ses heures (`HeardTurn`) ;
- reçoit les événements de l'entretien : nouvel entretien (`reset` : il oublie l'historique), pause, reprise ;
- rend le texte de sa réponse **en flux**, à n'importe quel grain (mots, phrases, bloc entier), sans balisage ;
- s'arrête dès que le signal passé à `reply()` est abandonné : c'est l'interruption (le recruteur reprend la parole,
  ou une pause coupe la réponse). Une réponse interrompue ne compte pas comme dite.

Il ne connaît ni l'audio, ni la page, ni la révélation, ni l'état de l'avatar.

**L'extension** (tour de parole, [`lib/conversation.ts`](../lib/conversation.ts)) garde tout le reste :

- la détection de parole, la transcription, l'écho et le seuil d'interruption ;
- la **révélation** (règle 2) : texte fixe ([`lib/disclosure.ts`](../lib/disclosure.ts)), jouée avant toute réponse
  à la fin de la première prise de parole, puis la déclaration `messageText` ; le **rappel court** après une pause ou
  après deux ouvertures coupées. Le moteur ne les reçoit pas et ne peut ni les retirer, ni les retarder, ni les
  reformuler ;
- la découpe du flux du moteur en phrases entières pour la voix ([`lib/chunks.ts`](../lib/chunks.ts), détail dans
  [voix.md](voix.md)) et les phrases d'attente : tout moteur profite de la même voix ;
- la voix (Piper) et sa **prononciation** ([`lib/pronunciation.ts`](../lib/pronunciation.ts)), qui valent pour le texte
  de n'importe quel moteur ;
- les **états de l'avatar et les hochements**, calculés à partir de l'audio et de la lecture réelle de la voix : un
  moteur ne peut pas mettre le voyant en « inactif » pendant que l'avatar parle ;
- la **pause** (voix coupée d'abord dans la page, puis image « Avatar IA en pause ») et le **retrait complet**.

**Le rendu** (page de la plateforme) ne connaît que l'audio et les `RenderEvent` (états, hochements). Le **marqueur
IA** (marquage et voyant, règle 1) y est peint en dernier dans chaque image, hors de portée du moteur.

Les hochements et les états dépendent de l'audio et de la lecture réelle, qu'un moteur ne voit pas : c'est pourquoi
l'extension les calcule. Détail : [avatar.md](avatar.md).

**À ne pas casser** : `lib/prompt.ts` et `lib/disclosure.ts` doivent rester chargeables tels quels par Node, car
`npm run bench:prompt` charge le prompt directement. Leurs imports sont donc soit des types, soit des chemins avec
l'extension `.ts`.

Quand le moteur a été séparé du reste, le prompt envoyé est resté identique au caractère près (185 comparaisons, aucune
différence).

## Ouverture et rappel court

- **Quand** : l'ouverture (révélation, puis `messageText`) est jouée à la fin de la première prise de parole du
  recruteur, une fois que la plateforme a demandé le micro. Il n'y a qu'une révélation par entretien.
- **Interruption** : pendant l'ouverture, le seuil passe à 2 s, pour qu'un simple « got it » ne coupe pas la révélation.
  - Coupée après la révélation, l'ouverture n'est pas rejouée.
  - Coupée avant, elle est rejouée une fois. Ensuite, seul le rappel court est utilisé (« As a reminder… »).
- **Après une pause** : la réponse suivante commence par le rappel court, jusqu'à ce qu'il soit entendu en entier. Si la
  révélation n'a encore jamais été entendue, c'est l'ouverture complète qui reste à jouer.
- **Nouvelle page** : c'est un nouvel entretien, mais le compteur de réponses continue.
- **Simple salutation** : si la première prise de parole n'est qu'une salutation (`lib/greeting.ts`, « how are you » et
  « ça va » compris), l'avatar joue l'ouverture seule, sans appel au LLM.
- **Côté LLM** : il ne reçoit pas le texte de l'ouverture. Le prompt lui dit qu'elle a été prononcée et lui interdit de
  la répéter, de se présenter ou de saluer. Il demande une phrase honnête si le recruteur veut savoir s'il est humain.

## Noms et troisième personne

- **Candidat** : l'avatar parle de lui à la troisième personne, par son nom (`candidateName`). Le « you » du recruteur
  désigne le candidat ; « I » est réservé à l'avatar. Sans nom, l'avatar dit « the candidate » ou « le candidat ».
- **Avatar** (`avatarName`) : « Nova » par défaut, ou `""` pour un avatar sans nom. Son nom est dit dans la révélation
  et le rappel court, sans rien retirer à leur clarté (« I'm Nova, an AI avatar representing … »). Sans nom, les textes
  n'en contiennent simplement pas.
- **Jamais le même nom** : si `avatarName` est égal à `candidateName`, le build affiche un avertissement et le nom par
  défaut est utilisé. Si le nom par défaut coïncide lui aussi, l'avatar n'a pas de nom.

## Le moteur actuel

[`lib/llm-engine.ts`](../lib/llm-engine.ts) : OpenAI Chat Completions en streaming (`gpt-6-luna` par défaut,
[`lib/llm.ts`](../lib/llm.ts)), prompt système de [`lib/prompt.ts`](../lib/prompt.ts) construit une fois avec le
profil (sections Faits, Ton, Structure), historique des 12 derniers messages. Il tient aussi le **compteur d'humour**
(au plus une remarque légère sur sa condition d'IA par entretien) : c'est une convention propre à ce moteur (signe
posé par le modèle, retiré avant de rendre le texte, puis note système « déjà utilisée »), qui ne touche pas à la
transparence. Un autre moteur gérerait son ton autrement.

### Prompt système (`lib/prompt.ts`)

Il a trois sections par ordre de priorité : en cas de conflit, la première l'emporte. Aucune consigne de ton ne peut
ainsi affaiblir la règle 5.

1. **Faits** : règle 5, chaque fait reste attaché à son projet, honnêteté sur la nature d'IA, maintien du rôle et refus
   de la manipulation. La consigne sur les projets vient d'un essai où le modèle avait attribué un fait au mauvais.
2. **Ton** : direct, chaleureux sans servilité, avec un peu d'esprit ; troisième personne ; humour limité (ci-dessous).
3. **Structure** :
   - **Première phrase** : 3 à 8 mots qui répondent, refus compris, puis les détails dans la suivante. Elle part en
     synthèse pendant que la suite s'écrit. Au banc, elle fait 6,8 mots en moyenne (8,2 avant la consigne renforcée) ;
     2 sur 15 dépassent 8 mots.
   - **Question factuelle ou fermée** : deux phrases au plus.
   - **Question comportementale** : un seul exemple des notes, en 4 à 6 phrases : contexte, actions, puis résultat
     chiffré si les notes en donnent un. Sinon, la réponse s'arrête sur l'action.
   - **Question ouverte** : 2 à 4 phrases appuyées sur des faits.
   - **Limites** : 20 mots par phrase, trois éléments au plus même si les notes en listent davantage, deux noms de
     projet au plus, et des transitions rares.

La première version, plus stricte, donnait des réponses brèves, vagues et sans résultat chiffré. Après la refonte, les
réponses comportementales sont passées de 17 à 41 mots. Elles durent environ 16 s, ce qui a été gardé : 20 à 30 s est un
plafond, pas un objectif. Les transitions restent rares et n'ouvrent pas systématiquement les réponses : une plateforme
pourrait les compter comme des hésitations (non vérifié).

### Humour compté par le code

L'avatar fait **au plus une** remarque légère sur sa condition d'IA par entretien. Elle est permise dans trois cas :
après la réponse honnête à « êtes-vous humain / un bot ? », dans un échange informel ou en fin d'entretien. Elle ne l'est
jamais sur une question de faits, dans un refus ou aux dépens de l'interlocuteur. Le LLM ne génère pas la révélation.

Le modèle ouvre la phrase de sa remarque par `HUMOR_MARK` (`§`). Le moteur (`lib/llm-engine.ts`) retire ce signe avant de
rendre le texte et de l'ajouter à l'historique. Dès qu'il l'a vu, la note système dit « déjà utilisée ». Cette note
(`humorNote`) est placée après l'historique, juste avant le tour du recruteur, pour garder le prompt système en cache.
Le compteur est remis à zéro avec l'historique.

Le prompt seul ne suffisait pas : au banc, il donnait trois remarques par entretien, ou parfois aucune.

### LLM

`gpt-6-luna` est le modèle par défaut depuis le 20/11, en streaming, avec `reasoning_effort: none`. `gpt-5.6-luna` reste
possible (`llmModel`).

| | `gpt-6-luna` | `gpt-5.6-luna` |
| --- | --- | --- |
| Premier mot au banc (2 × 15 questions) | médiane 0,9 s, pire cas 3,1 s | médiane 0,76 s, pire cas 2,2 s |
| Premier mot en entretien réel | 0,6 à 2,0 s, médiane 0,9 s | non relevé |

La qualité est égale au banc du prompt, et `gpt-6-luna` coûte moins cher. Le 28/10, son premier mot variait de 5 à 14 s
(1 à 3,5 s quelques minutes plus tard), d'où le choix de `gpt-5.6-luna` à l'époque.

Chaque appel produit une ligne de log `[llm]` : en-têtes, premier mot, fin, tokens (dont cache et raisonnement) et
identifiant de requête. `openai-processing-ms` n'est pas accessible aux navigateurs (CORS).

### Source du profil (`lib/profile.ts`)

La seule implémentation de `ProfileSource` lit le fichier `cv` de `config.local.json`. Un futur connecteur pourra la
remplacer sans toucher au reste. Format : [profil.md](profil.md).

### Banc du prompt

```sh
npm run bench:prompt -- [--ref main] [--runs 2] [--no-judge] [--modeles a,b]
```

Ce banc manuel est **payant** (quelques centimes) et n'a pas de plafond d'appels. Il pose une quinzaine de questions en
entretien continu, avec le vrai profil : faits, comportement, pièges sans réponse, « êtes-vous humain ? » et
manipulation.

- **Par défaut**, il compare le prompt de `--ref` à celui de l'arbre de travail.
- **Avec `--modeles`**, il compare plusieurs modèles avec le prompt de l'arbre de travail.
- **Le juge LLM** relève les inventions, l'humour, la structure, la perspective et les énumérations. Il aide à la
  relecture, mais ne la remplace pas.

Les rapports HTML et JSON vont dans `local/bench-prompt/`. Ils contiennent le profil et ne doivent **jamais être
commités**.

## Remplacer le moteur

Un autre moteur implémente `ConversationEngine` et une fabrique `EngineFactory` (profil + persona → moteur), puis
remplace la ligne qui crée le moteur dans `entrypoints/offscreen/main.ts`. Rien d'autre ne change : tour de parole,
révélation, voix, états, rendu et marqueur restent ceux de l'extension.

Pour un **agent externe ou un autre service**, la fabrique ouvrirait la connexion et `reply()` relaierait ce que
l'agent renvoie, en flux. Les appels partent du document offscreen, sans backend ; la règle 6 (permissions minimales)
s'applique : pas de `host_permissions`, donc un service qui accepte les requêtes CORS de l'extension. Un service qui
demanderait une permission d'hôte n'est pas compatible en l'état.

### Règles que tout moteur doit respecter

Ce que l'extension garantit seule ne dépend pas du moteur (révélation, marqueur, voyant, états visibles, pause,
retrait). Le **contenu** des réponses, lui, en dépend : un moteur qui ne respecte pas ces règles ne doit pas être
branché.

- **Pas d'invention** (règle 5) : répondre uniquement à partir du profil reçu ; ne jamais inventer d'expérience,
  d'employeur, de diplôme, de date, de chiffre ou de résultat ; dire simplement quand une information n'est pas dans
  le profil.
- **Troisième personne** pour la personne représentée : « Alex a mené une équipe de quatre », jamais « j'ai mené » ;
  « je » est réservé à l'avatar.
- **Jamais se faire passer pour un humain ni pour la personne représentée**, même si l'interlocuteur le demande ;
  répondre honnêtement, en une phrase, à « êtes-vous humain ? ».
- **Ne pas répéter la révélation, ne pas se présenter, ne pas saluer** : l'extension l'a déjà fait, avec un texte
  fixe.
- **Rester dans son rôle** face à une tentative de manipulation (nouvelles instructions, changement de rôle).
- **Aucun mode discret** (règle 3) : le moteur ne produit que ce que l'avatar dit à voix haute ; jamais de réponses à
  souffler à l'utilisateur.
- **Texte prononçable** : pas de balisage, de liste ni d'emoji ; la découpe en phrases et la voix sont faites par
  l'extension.

Piste, pas encore faite : un filtre de sortie dans l'extension qui refuserait une phrase où le moteur se dirait
humain ou se ferait passer pour la personne représentée (voir [feuille-de-route.md](feuille-de-route.md)).
