# Feuille de route

La démo et la vidéo de présentation sont terminées. La suite ne sera développée **que si le sujet suscite de
l'intérêt** : ce sont des pistes, pas des promesses. Les règles non négociables de [CLAUDE.md](../CLAUDE.md)
s'appliquent à tout ce qui suit.

## Direction

- **OtherSelf n'est pas vous.** C'est une autre présence, clairement artificielle, qui vous représente. Elle peut avoir
  sa propre personnalité, mais ce qu'elle affirme vient toujours de vos notes : **ton libre, faits verrouillés**.
- **Un look volontairement non humain.** Les défauts du personnage (raideur, bouche approximative) se lisent comme un
  style, et son apparence participe à la transparence.
- **Une transparence qui résiste aux recadrages** : un marqueur IA près du visage, imprimé sur le personnage, et une
  révélation vocale immédiate.
- **Positionnement.** L'entretien automatisé reste la démonstration principale. Les réunions et les présentations sont
  des pistes : face à des humains, les règles 2, 3 et 5 s'appliquent sans exception.

## Déjà fait, et ce qui reste

| Sujet | Fait | Reste à faire |
| --- | --- | --- |
| Avertissement sur la candidature (l'utiliser, c'est probablement renoncer au poste) | README | L'ajouter à l'assistant |
| Phrases d'attente | Rares, si le délai prévu atteint 4 s ([voix.md](voix.md)). La version jouée dès la fin de chaque question n'a pas été retenue. | |
| Latence (objectif : 1,5 s) | Médiane d'environ 3,9 s ([voix.md](voix.md)) ; `silenceMs` gardé à 800 ms | Réduire le délai sans couper de réponses |
| Traductions (`public/_locales`) | Popup, boutons injectés, page recruteur. L'image de pause suit la langue de l'entretien, et la page voices reste en français (choix assumés). | Traduire l'assistant |
| Export avec sous-titres | Page recruteur ([tournage.md](tournage.md)) | Vraies plateformes |
| Cadrage automatique | Meet ne recadre plus depuis le plan serré ([marqueur-ia.md](marqueur-ia.md)) | Vérifier les autres plateformes, ajouter une consigne au guide |
| Compatibilité Teams et Zoom | Constats publiés dans le README | Tester les hypothèses ci-dessous |

## Projet (reporté)

### Utilisable par tous

- Assistant de configuration pour les non-techniciens, qui remplacerait `config.local.json`. La page
  `entrypoints/options/` est vide et exclue du build (balise `manifest.exclude`, à retirer le moment venu). La clé API serait dans `chrome.storage.local`.
- Guide pas à pas pour obtenir la clé API, avec une estimation du coût par entretien.
- Publication sur le Chrome Web Store.
- Version Firefox : il faudrait notamment remplacer `chrome.offscreen`, que Firefox n'a pas.
- Lien vers une explication des droits des candidats face aux décisions automatisées (RGPD, AI Act), à faire vérifier
  juridiquement.
- Modèle de Nova : remplacer autant que possible les pièces prédéfinies de VRoid par des pièces et des textures faites
  maison.
- Créateur d'avatar, uniquement avec des pièces qui ne viennent pas de VRoid Studio ([avatar.md](avatar.md)).

### Contenu et moteur

- **Contrôle du contenu**
  - À l'activation, vérifier la déclaration (`messageText`) et les notes avec l'API de modération d'OpenAI, et refuser
    d'activer si quelque chose est signalé.
  - Ajouter au prompt la consigne de ne jamais répéter d'insultes ni de propos haineux, discriminatoires ou
    diffamatoires, même s'ils figurent dans les notes.
  - Éventuellement, modérer les réponses avant qu'elles soient dites.
- **Filtre de sortie**, appliqué dans l'extension au flux de tout moteur avant la voix. Il refuserait une phrase où
  l'avatar se dirait humain (« I am human », « je suis humain ») ou se ferait passer pour la personne représentée
  (« I am Alex »). Aujourd'hui, seul le moteur applique ces règles, par son prompt. Il faudra éviter les faux positifs :
  une citation du recruteur, « he is human-centered »…
- **Conversion du profil** depuis n'importe quelle source (CV en PDF, Notion, second brain, Dots, Muse…) vers le format
  de [profil.md](profil.md), automatiquement ou avec l'aide d'un LLM. L'utilisateur relirait le résultat avant usage.
  Aucune invention : chaque fait doit renvoyer à la source par une citation ou un lien vers le passage.
- **Sélection des passages utiles** à chaque question, par recherche sémantique ou par mots-clés, si le profil est trop
  gros pour le prompt. La règle 5 reste entière : ce qui n'est pas retrouvé n'est pas inventé.

### Caméra, micro et plateformes

- **Permission micro sans réglage manuel du site** (solution B) : Meet ne demande pas le micro tant que la permission
  réelle n'est pas accordée. Le script injecté remplacerait aussi `navigator.permissions.query` pour répondre « granted »
  à `camera` et `microphone`. Aucune permission d'extension en plus, mais Meet peut avoir gardé l'ancienne réponse en
  mémoire.
- **`enumerateDevices`** : Meet affichait « Speaker not found » avec la liste injectée (fausse caméra, faux micro,
  sorties audio réelles). À vérifier.
- **Vraie caméra et vrai micro pendant la pause**, sans coupure côté plateforme (source remplacée derrière les mêmes
  pistes). Il faudrait d'abord revoir la règle 1 : pas de marqueur IA sur l'humain.
- **Teams** fonctionne si OtherSelf est activé dans l'écran d'avant-réunion, pas pendant la réunion.
  - Hypothèse : Teams ouvre ses périphériques avant d'entrer et ne les redemande plus.
  - À tester : changer de caméra et de micro dans Teams après l'activation.
- **Zoom (navigateur)** fonctionne de façon aléatoire.
  - Hypothèses : caméra ouverte depuis un cadre intégré ou un worker, liste des périphériques gardée en mémoire, ou
    course entre l'injection et le premier appel de la page.
  - À tester : les logs `[inject]` et une activation à différents moments.
- **Guide utilisateur** : demander d'activer OtherSelf avant d'entrer en réunion.

### Voix et bouche

- **Bouche pilotée par le texte** (avatar 3D) : piper-tts-web (`predict()`) ne renvoie que l'audio, et les modèles Piper
  standard ne donnent pas les durées. Les identifiants de phonèmes sont déjà accessibles, car `lib/tts.worker.ts`
  remplace `session.run`.
  1. Obtenir les durées : vérifier les sorties du modèle norman (`outputNames`), réexporter la voix avec les durées, ou
     aligner les phonèmes sur l'audio.
  2. Associer les phonèmes aux expressions VRM, synchronisées sur la lecture réelle (`playback-started`).
- **Performances de Piper** : la piste COOP/COEP supposait que le multi-thread exigeait des pages isolées, ce qui est
  faux. Avant de la reprendre, mesurer de nouveau ([voix.md](voix.md)).
- **Autres moteurs de voix** : déjà étudiés et écartés. Ne pas refaire les tests sans élément nouveau
  ([voix.md](voix.md)).

## Hors périmètre pour l'instant

- Plusieurs personnalités au choix.
- Connecteurs vers d'autres agents : le contrat existe ([moteur.md](moteur.md)), mais aucun connecteur.
- Réunions avec des humains comme usage mis en avant.
