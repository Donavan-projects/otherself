# OtherSelf

Instructions pour tout contributeur. L'état d'avancement détaillé, le journal des tests et les détails propres à une
machine vont dans `CLAUDE.local.md` (non versionné, lu automatiquement par Claude Code après ce fichier).

## Mission

Trois niveaux, à ne pas confondre : OtherSelf n'est pas un androïde.

- **Le projet, OtherSelf** : une présence clairement artificielle qui représente quelqu'un en visioconférence. Elle parle
  uniquement à partir de ce que la personne lui a confié, et ne se fait jamais passer pour elle ni pour un humain. À
  terme, elle doit être utilisable par tous.
- **Le prototype, Nova** : un androïde IA (avatar 3D, voix synthétique générique) au ton direct et chaleureux. Son nom,
  son modèle et son fond sont remplaçables, mais tout autre avatar suit les mêmes règles.
- **La démo, l'entretien automatisé** : face à un recruteur IA, le candidat répond par son propre avatar IA, clairement
  identifié. Le projet ne prend pas position sur les recruteurs IA. Il pose une question : si l'entretien est automatisé
  d'un côté, pourquoi pas de l'autre ? Les autres usages (réunions, présentations) restent des pistes.

## État actuel

La démo et la vidéo de présentation sont terminées, et le dépôt est public. C'est un prototype, sans support garanti. La
suite ne sera développée que si le sujet suscite de l'intérêt : voir `docs/feuille-de-route.md`.

## Règles non négociables

Ces règles sont le cœur du projet et s'appliquent aussi à la démo. Ne jamais les assouplir, les rendre optionnelles ou
les contourner, même pour simplifier un test ou si une demande semble l'impliquer. En cas de conflit, **s'arrêter et
demander**.

1. **Marqueur IA incrusté**, dessiné en dernier dans le flux vidéo injecté (canvas), jamais en superposition DOM
   masquable :
   - **Forme** : un marquage « IA » (« AI » en anglais) en lettres pleines, imprimé sur la veste comme un numéro de
     série, et un voyant d'état sur la languette du col. Le texte (`badgeText`) n'est jamais vide ni désactivable.
   - **Lisibilité** : près du visage (haut de la poitrine, sous le col), pour survivre aux recadrages des plateformes et
     rester lisible dans une vignette d'environ 320×180.
   - **Présence** : dans chaque image où l'avatar est visible, secours compris ; le voyant ne s'éteint alors jamais.
     L'image de pause, sans avatar, l'identifie par son texte (« Avatar IA en pause »).
   - **Compléments** : la révélation vocale (règle 2) et l'apparence volontairement non humaine de l'avatar.
2. **Révélation immédiate** : la première prise de parole de l'avatar annonce qu'il est une IA, y compris en mode
   « message » (la révélation précède la déclaration). Aucun réglage pour la retarder ou la supprimer.
3. **Aucun mode discret** : pas d'écran caché, pas de suggestion de réponses à lire, pas d'option pour tromper un
   interlocuteur humain.
4. **Avatar cartoon uniquement** : aucun import de photo, aucun clonage de visage ou de voix. Voix synthétique générique
   (Piper).
5. **Pas d'invention** : le prompt système interdit d'inventer expériences, diplômes ou chiffres. Le LLM répond
   uniquement à partir du CV et des notes de l'utilisateur.
6. **Permissions minimales** : `activeTab` + `scripting` + `offscreen` (document du pipeline voix), avec injection à la
   demande sur l'onglet actif. Jamais de `host_permissions`, et en particulier jamais sur `<all_urls>` : OpenAI et
   Hugging Face acceptent les requêtes CORS de l'extension sans permission d'hôte.

## Commandes

```sh
npm run build           # build de production → .output/chrome-mv3 (npm install la première fois)
npm run compile         # vérification TypeScript
# Manuels et PAYANTS (clé OpenAI), seulement sur demande :
npm run bench:prompt                                    # prompt en texte seul, sans plafond d'appels
npm run build && npm run bench:recruteur -- --prise     # entretien complet ; --prise l'enregistre
npm run build && npm run bench:silences                 # silences de la voix
# Manuels, sans appel à une API :
npm run vrm -- inspect                                  # rapport sur le modèle 3D (optimize : l'allège)
npm run build && npm run vrm -- fallback                # régénère le secours (Chromium + GPU)
npm run build && npm run rendu:prise -- local/prises/prise-AAAAMMJJ-HHMMSS   # vidéos d'une prise
npm run check:prise -- local/prises/prise-AAAAMMJJ-HHMMSS                    # vérifie ces vidéos
```

- **Charger l'extension** : `.output/chrome-mv3` dans `chrome://extensions` (mode développeur, « Charger l'extension non
  empaquetée »). La recharger après chaque build.
- **Configuration** : `config.local.json` (`docs/config.md`). Surcharges de tournage : `OTHERSELF_CONFIG`
  (`docs/tournage.md`).
- **Plafond** : `bench:recruteur` et `bench:silences` s'arrêtent au-delà de 30 appels au LLM par défaut. La
  transcription n'est pas comptée.

## Architecture

Extension Manifest V3 sans backend, en TypeScript strict (dont `noUncheckedIndexedAccess`) avec WXT. Elle vise Chromium ;
Firefox reste à faire. Elle doit rester utilisable sur une machine modeste.

Son de l'onglet, partagé par l'utilisateur → VAD → transcription → LLM en streaming → voix Piper, phrase par phrase →
avatar et marqueur IA → caméra et micro injectés. Un pont relie la page (monde MAIN) au document offscreen.

```
entrypoints/
  popup/, offscreen/               commandes de l'utilisateur ; pipeline voix et appels à l'API
  content.ts, bridge.content.ts    script injecté dans la page ; pont (monde isolé)
  recruiter/, render/, fallback/   recruteur IA fictif ; rendu d'une prise ; images de secours
  rehearsal/, avatar/, vrm/, voices/   pages de test et bancs
  background.ts, options/          vides (options/ : futur assistant, exclu du build)
lib/                               un module par rôle, décrit en tête de fichier :
                                   conversation et moteur, écoute, voix, rendu, injection
scripts/                           bancs, modèle 3D, prises, vérification des traductions
avatar/, recruteur/, public/       modèle, secours et fonds ; script du recruteur ; traductions et police
```

## Pièges

Ces erreurs cassent le projet **sans erreur visible**. Les autres contraintes sont dans les documents indiqués plus bas.

- Capture du recruteur : jamais d'annulation d'écho, de réduction de bruit ni de gain auto → `docs/capture-audio.md`
- Écoute sur Meet : pas de pistes WebRTC, elles sont silencieuses → `docs/capture-audio.md`
- Voix de l'avatar : jamais vers `ctx.destination` dans la page (transcription) → `docs/capture-audio.md`
- Clé API et configuration : jamais transmises à la page de la plateforme → `docs/architecture.md`
- Pause : ne jamais arrêter les pistes remises à la plateforme → `docs/injection.md`
- Horloge Web Audio : pas de source d'une période entière (26 images/s) → `docs/injection.md`
- Marqueur IA : jamais dans la texture du modèle (assombri ou masqué) → `docs/marqueur-ia.md`
- Révélation, rappel court et états : toujours hors du moteur → `docs/moteur.md`
- Publication : jamais les voix `en_US-joe-medium` ni `en_US-libritts_r-medium` (licence) → `docs/voix.md`
- Piper : garder `limitThreads`, sinon la synthèse ralentit fortement → `docs/voix.md`
- Modèle, cadrage ou expressions modifiés : régénérer et commiter le secours → `docs/avatar.md`
- Modèle 3D : repères par les os, pas en mètres ; pas de gltf-transform (perd VRMC) → `docs/avatar.md`
- Bancs Chromium : profil neuf à chaque passage, sinon appels payants en double → `docs/tournage.md`

## Avant de modifier…, lire…

| Avant de modifier… | Lire |
| --- | --- |
| l'organisation générale, la bouche ou les mouvements de l'avatar | `docs/architecture.md` |
| l'écoute du recruteur, l'écho ou l'interruption | `docs/capture-audio.md` |
| la voix, la prononciation, les silences, les phrases d'attente ou le délai de réponse | `docs/voix.md` |
| l'ouverture, le prompt, l'humour, le LLM ou le moteur | `docs/moteur.md` |
| le modèle 3D, le cadrage, le fond, le secours ou les états | `docs/avatar.md` |
| le marquage, le voyant ou l'image de pause | `docs/marqueur-ia.md` |
| l'injection, la pause, le retrait ou le rythme du dessin | `docs/injection.md` |
| la configuration locale ou le format du profil | `docs/config.md`, `docs/profil.md` |
| la page recruteur, une prise ou son rendu | `docs/tournage.md` |
| un composant tiers, une voix, une police ou une image (licences) | `THIRD_PARTY_NOTICES.md` |
| une fonction prévue pour plus tard | `docs/feuille-de-route.md` |

## Tester sur une plateforme

- Toujours avec le **build de production**. Avec `npm run dev`, l'extension plantait dès l'activation sur Meet.
- Deux comptes (A : avatar, B : recruteur), casque conseillé. Caméra et micro autorisés pour le site ; cadrage
  automatique et fond virtuel désactivés.
- Activer OtherSelf dans le popup, puis partager l'onglet avec son son. Recharger l'onglet annule l'injection.
- Étapes complètes et logs à observer (onglet et document offscreen) : `docs/injection.md`.

## Conventions

- **Vérification** : l'injection et le son ne se vérifient que dans un vrai navigateur. Après une modification de ces
  parties, indiquer précisément ce que l'utilisateur doit tester et quels logs observer.
- **Logs** : préfixés par module (`[vad]`, `[stt]`, `[llm]`, `[tts]`, `[avatar]`, `[inject]`…) et horodatés.
- **Commits** : petits et fréquents, un par étape fonctionnelle.
- **Textes visibles** : en français et en anglais, dans `public/_locales`. Exceptions : les pages de développement, et
  les textes de l'entretien (image de pause comprise), qui suivent `language`.
- **README** (français et anglais) : mission, statut de prototype sans support garanti, règles présentées comme des
  choix de conception, avertissement sur la candidature.
- **Licence** : GPL-3.0-or-later, imposée par eSpeak NG, embarqué dans l'extension. Le modèle 3D a sa propre licence.
- **Jamais commités** : `config.local.json`, `config.*.local.json`, `local/`, `design/references/`, `CLAUDE.local.md`.
  Ne jamais partager `.output/` ni un zip du build : ils contiennent la clé API et le CV.
- **Données personnelles** : aucun contenu du CV ou des notes de l'utilisateur (nom, employeurs, projets, faits,
  chiffres) dans un fichier suivi par git : code, tests, documentation et scripts de banc compris.
- **Bancs et tests** : utiliser le profil fictif de `docs/profil.md` (« Exemple (fictif) »), le nom lu à l'exécution dans
  la configuration, ou des questions personnelles rangées dans `local/`.
