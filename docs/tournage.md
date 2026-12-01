# Tournage de la démo

Deux méthodes :

- **Page recruteur IA (méthode principale)** : un recruteur automatisé fictif, Maren, qui annonce lui-même être une IA,
  face à l'avatar injecté dans la même page. Pas de vraie plateforme (conditions d'utilisation, image d'un recruteur
  réel, marque). La page enregistre elle-même la prise (voix séparées, sous-titres, journal du rendu), puis les
  vidéos sont rendues après coup : pas d'OBS.
- **Plateforme réelle avec OBS** (plus bas) : enregistrement d'écran d'un vrai entretien, l'onglet de la plateforme et
  la fenêtre d'aperçu de l'avatar.

## Page recruteur IA et enregistrement intégré

Page `chrome-extension://<identifiant>/recruiter.html` (identifiant de l'extension non empaquetée : voir
`chrome://extensions`). Script de l'entretien : `recruteur/entretien.json` (prénom, poste, voix, répliques ; un
`npm run build` après modification ; les répliques modifiées sont resynthétisées au premier chargement). `?tours=n` :
entretien court (n − 1 premières répliques, puis la clôture), pour un essai.

**Prise sans le nom du candidat** : surcharges de tournage dans un fichier ignoré par git, appliquées au build
par-dessus `config.local.json`, qui reste intact :

```sh
# config.tournage.local.json (exemple) :
# { "candidateName": "", "messageText": "The candidate would prefer to be interviewed by a human, ..." }
OTHERSELF_CONFIG=config.tournage.local.json npm run build
```

Prénom vide : l'avatar dit « the candidate » (révélation, rappel court, « Let me check the notes. »), et le prompt lui
interdit de nommer la personne, même si le CV et les notes contiennent son nom. Remplacer aussi `messageText` s'il
contient le nom. `npm run check:prise` compte le prénom (`candidateName` de `config.local.json`) et le nom de famille
(lu dans les notes) dans le SRT : objectif zéro. Après le tournage, `npm run build` sans `OTHERSELF_CONFIG` revient à
la configuration habituelle. Même variable pour le banc du prompt (`OTHERSELF_CONFIG=… npm run bench:prompt`).

Avant : mêmes réglages que ci-dessous (« Avant la prise ») ; casque ou haut-parleurs bas (la voix de l'avatar est
jouée pour vous par le retour audio de l'extension, jamais dans l'onglet) ; garder l'onglet au premier plan pendant
toute la prise.

1. **Préparer les répliques** : la voix du recruteur (`en_US-ljspeech-medium`) les synthétise une seule fois, puis
   elles sortent du cache (prises identiques).
2. **Activer l'avatar** : même code que sur une plateforme ; puis cliquer le bouton OtherSelf apparu dans la page et
   partager **cet onglet, avec son son** (c'est ainsi que l'avatar entend le recruteur).
3. **Recruteur** : `patient` (2,5 s de silence avant d'enchaîner) pour le tournage ; `impatient` (700 ms, comme une
   plateforme) pour vérifier les silences.
4. **Dossier des prises…** (une fois par session) : choisir `local/prises/` du dépôt (ignoré par git). Sans dossier
   choisi, les fichiers vont dans les téléchargements.
5. **Démarrer l'entretien** avec « Enregistrer la prise » coché. À la fin (dernière réplique, réponse et 4 s), les
   fichiers sont écrits ; « Arrêter » termine la prise plus tôt.
6. **Rendre les vidéos** : `npm run rendu:prise -- local/prises/prise-AAAAMMJJ-HHMMSS` (après `npm run build` ; `--remplacer` efface les
   vidéos existantes, `--images 15,62` extrait des images de contrôle ; aucun appel à une API) (ou page
   `render.html`, bouton « Dossier des prises… »). Quelques minutes, hors temps réel.

**La vidéo est un nouveau rendu de la prise, pas l'image envoyée en direct.** Pendant l'entretien, aucune vidéo n'est
encodée : la page n'enregistre que les deux voix et un journal horodaté de tout ce qui pilote l'image (graine du hasard
du rendu, états, hochements, clignements, saccades, pause, répliques du recruteur, phrases d'attente, sous-titres).
Encoder trois vidéos pendant que l'avatar synthétise sa voix et dessine le rendu 3D saturait le processeur (mesuré le
20/11 : vidéo à 22,9 images/s, trous jusqu'à 1,6 s, à chaque réponse), et retardait les réponses. Après la prise, la
page `render.html` (Chromium sans interface, GPU) refait les images à 30 images/s exactes d'un temps virtuel, **par la
même logique et le même code qu'en injection** (`lib/avatar-frames.ts` : avatar 3D, marqueur IA peint en dernier,
image de pause ; même graine, mêmes états aux mêmes instants), la bouche pilotée par la voix enregistrée ; le
recruteur par le même dessin (`entrypoints/recruiter/visual.ts`) piloté par sa voix enregistrée. Les clignements et les
saccades sont tirés dans l'ordre de leurs heures prévues, pas image par image (`lib/render-random.ts`) : ils restent
donc identiques à ceux du direct. Les vidéos sont encodées par WebCodecs (VP8, Opus) et écrites en WebM sans dépendance
(`entrypoints/render/webm.ts`). Ce qu'un
interlocuteur réel aurait vu en direct suit les mêmes règles, mais son image dépendait de la charge de la machine.

Fichiers d'une prise (`prise-AAAAMMJJ-HHMMSS…`, heure UTC) :

| Fichier | Contenu |
| --- | --- |
| `…-voix-avatar.webm`, `…-voix-recruteur.webm` | voix séparées (Opus), enregistrées pendant l'entretien, démarrées dans le même instant (fond continu à −120 dB : sans lui, Chrome n'écrit rien pendant les silences et la voix se décalait) |
| `….srt` | sous-titres horodatés, interlocuteur nommé (« Maren: … », « Nova: … »), d'après les heures réelles de lecture ; phrases d'attente marquées `[phrase d'attente]` |
| `…-journal.json` | journal du rendu : graine, événements de l'avatar depuis son activation, répliques du recruteur, phrases d'attente, sous-titres (ms depuis le début de la prise) |
| `…-infos.json` | réglages de la prise (recruteur, patience, modèle), durée, taille des pistes |
| `…-avatar.webm` | **rendu après coup** : vidéo de Nova, 1280×720, 30 images/s exactes, marqueur IA compris |
| `…-recruteur.webm` | **rendu après coup** : vidéo du recruteur (visuel abstrait, 1280×720) |
| `…-apercu.webm` | **rendu après coup** : écran partagé (recruteur à gauche, Nova à droite, 1920×540), voix mixées |

Vérification d'une prise rendue : `npm run check:prise -- local/prises/prise-…` (images par seconde et écarts entre
images de chaque vidéo, voix continues et calées sur les sous-titres). Le rendu indique aussi combien de clignements
et de saccades de la prise il a reproduits à l'identique (même heure prévue).

Logs utiles (console de la page) : `[recruteur]` (début de chaque réponse, plus long silence entendu, réponse coupée
si le recruteur enchaîne trop tôt), `[tts] silences de la réponse …` (silences mesurés par l'extension et leur
cause), `[prise]` (pistes, fichiers écrits).

Prise automatique, sans intervention (manuelle à lancer, payante) :
`npm run build && npm run bench:recruteur -- --patience patient --prise` (aussi `--tours n`, `--charge n`,
`--plafond 30`, `--sortie fichier.json` ; le plafond compte les appels au LLM, pas la transcription). Chromium sans interface avec le GPU, l'option de test
`--auto-accept-this-tab-capture` (partage de l'onglet accepté sans fenêtre), les fichiers déposés directement dans
`local/prises/` ; appels OpenAI facturés sur la clé de `config.local.json` (quelques centimes par prise). Toujours un
profil Chromium neuf : un profil réutilisé rouvre les onglets des passages précédents, qui tournent alors en double et
font des appels payants en plus. `scripts/bench-chromium.ts` l'impose, limite le banc à une seule page et plafonne les
appels au LLM.

## Plateforme réelle avec OBS

Enregistrement d'écran d'un entretien : l'onglet de la plateforme et la fenêtre d'aperçu de l'avatar, son compris.
Méthode testée sous Linux (X11) avec Chrome et OBS Studio.

## Avant la prise

Dans `config.local.json` (détail : `docs/config.md`), puis `npm run build` et rechargement de l'extension dans
`chrome://extensions` :

- `avatarRenderer` absent ou à `vrm` (avatar 3D ; `fallback` forcerait l'avatar de secours, sans mouvement de tête) ;
- `avatarName` (Nova par défaut) et `pronunciations` : le nom doit être bien prononcé (à l'oreille, page
  `voices.html?prononcer=…`) ;
- `language` et `badgeText` cohérents avec la plateforme : en anglais, marquage « AI » et image de pause « AI avatar
  paused » ;
- voix par défaut (`en_US-norman-medium`, +1,5 demi-ton) ou une autre voix publiable : jamais `en_US-joe-medium` ni
  `en_US-libritts_r-medium` (voir `THIRD_PARTY_NOTICES.md`) ;
- `messageText` relu : il est dit tel quel après la révélation ;
- `previewWindow` absent ou à `true` (bouton « Aperçu de l'avatar »).

Dans Chrome : `chrome://gpu` doit indiquer « WebGL: Hardware accelerated » ; sans accélération, l'avatar de secours
prend le relais (images fixes, sans respiration ni mouvement de tête).

Sur la plateforme : pas de fond virtuel, cadrage automatique désactivé (Meet : Paramètres → Vidéo → Cadrage).

## Checklist de l'écran

Tout l'écran est capturé, même si seules deux zones sont gardées au montage : rien de personnel ne doit être visible.

- [ ] Barre de favoris masquée dans Chrome (Ctrl+Maj+B), aucun onglet personnel ouvert dans la fenêtre filmée.
- [ ] Autres fenêtres fermées (messagerie, courriel, gestionnaire de fichiers, terminal).
- [ ] Notifications coupées (mode « Ne pas déranger » du bureau) ; notifications de Chrome et de la plateforme aussi.
- [ ] Casque branché : la voix de l'avatar ne doit pas revenir par le micro du recruteur.
- [ ] Rien de confidentiel dans le profil (`local/cv.md`, modèle : `docs/profil.md`) : l'avatar peut citer tout ce
      qu'il contient, à voix haute.
- [ ] Les boutons injectés dans la page (bouton OtherSelf de partage, bouton « Mettre en pause » / « Reprendre »)
      seront filmés avec l'onglet : c'est attendu, ils font partie de la démo.

## Lancer l'entretien et l'aperçu

1. Ouvrir la plateforme, autoriser caméra et micro pour le site.
2. Popup → « Activer sur cet onglet », puis bouton OtherSelf dans la page : partager l'onglet avec son son.
3. Rejoindre l'entretien (la plateforme demande alors la caméra et le micro).
4. Rouvrir le popup → « Aperçu de l'avatar » : une fenêtre Picture-in-Picture montre le flux vidéo envoyé à la
   plateforme, à l'endroit (la vignette de la plateforme est souvent en miroir), sans son. Seul un clic dans le popup
   peut l'ouvrir : Chrome transmet ce geste au script injecté.
5. Agrandir la fenêtre d'aperçu par un coin et la placer à côté de l'onglet, sans chevauchement. Éloigner la souris :
   les commandes de la fenêtre disparaissent. Chrome affiche l'adresse du site en haut à gauche : la rogner (voir plus bas).
6. Vérifier dans la console de l'onglet la ligne « rendu : avatar 3D (VRM) » (et non « avatar de secours »), et dans
   l'aperçu le marquage « AI » et le voyant du col, entiers, non recadrés par la plateforme.

Les fenêtres restent **fixes pendant toute la prise** : les zones de rognage d'OBS ne suivent pas une fenêtre déplacée.
Si l'aperçu se ferme, le rouvrir depuis le popup et le replacer au même endroit.

## Réglages d'OBS

La capture de fenêtre (Xcomposite) peut ne pas fonctionner avec Chrome : la capture d'écran est utilisée à la place.

1. **Mode studio désactivé.**
2. **Deux sources « Capture d'écran (XSHM) »** du même écran, par exemple « Entretien » et « Aperçu avatar ».
3. Sur chacune, **filtre « Rogner/Remplir »** (clic droit sur la source → Filtres → Filtres d'effets) :
   - « Entretien » : ne garder que la zone de l'onglet de la plateforme (sans barre d'adresse ni onglets) ;
   - « Aperçu avatar » : ne garder que l'image de la fenêtre d'aperçu, sans l'adresse du site affichée en haut.
4. Placer et redimensionner les deux sources dans la scène, puis les **verrouiller** (cadenas) pour ne pas les
   déplacer par erreur.
5. **Son : une source « Capture audio de sortie (PulseAudio) »** sur la sortie utilisée par Chrome. Elle reçoit la
   voix du recruteur (son de l'onglet) et la voix de l'avatar (retour audio de l'extension, `monitorAvatar`).
   Désactiver la capture du micro dans OBS.
6. Faire un essai de quelques secondes et le relire : zones de rognage justes, son des deux voix, aucune notification.

## Pendant et après la prise

- Ne pas déplacer les fenêtres, ne pas changer d'onglet : ce qui est filmé doit rester à l'écran (l'avatar, lui,
  continue à 30 images/s même onglet masqué).
- Moments à faire apparaître :
  - la révélation avec le nom (« I'm Nova, an AI avatar representing… »), puis `messageText` ;
  - le voyant qui change de couleur : bleu à l'écoute, ambre pendant la réflexion, vert pendant la parole ;
  - une question comportementale (« tell me about a time… ») : un exemple tiré des notes, avec son résultat ;
  - une question sans réponse dans les notes : l'avatar le dit au lieu d'inventer ;
  - éventuellement « are you human? », et une pause / reprise : image « AI avatar paused », puis rappel court à la
    reprise.
- Logs utiles :
  - console de l'onglet : `[inject]` et `[preview]` donnent les images par seconde du flux envoyé, avant et pendant
    l'aperçu (vers 30 images/s attendues) ;
  - console du document offscreen (`chrome://extensions` → « Inspecter les vues : offscreen.html ») : transcription
    horodatée `Recruteur : …` / `Avatar : …` (utile pour les sous-titres) et ligne `LATENCE` de chaque réponse.
- Fin : arrêter l'enregistrement, puis popup → « Retirer complètement » (l'aperçu se ferme avec) ; la plateforme
  reprend ensuite la vraie caméra et le vrai micro dans ses réglages.
