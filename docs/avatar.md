# Avatar 3D, avatar de secours et états

Choix et valeurs du rendu. Principe de l'animation (bouche, regard, tête, respiration) : [architecture.md](architecture.md).
Marquage et voyant : [marqueur-ia.md](marqueur-ia.md). Les positions sont données dans le cadre de 1280×720.

## Avatar 3D

`avatarRenderer: "vrm"`, rendu par défaut. Code : `lib/avatar-vrm.ts`, `lib/vrm-assets.ts` et `lib/vrm-frame.ts`.

### Rendu et repli

Le modèle VRoid (VRM 1.0) est dessiné par three.js et three-vrm dans un canvas WebGL hors DOM. Il est recopié à chaque
image dans le canvas 2D capturé, par-dessus le fond, puis le **marqueur IA est peint en dernier** (règle 1).

- **Repli automatique** sur l'avatar de secours, dans le même canvas et sans changer de piste, dans trois cas : rendu
  WebGL logiciel (SwiftShader, llvmpipe), échec du chargement ou contexte WebGL perdu.
- **Textures** : décodées depuis le fichier par `createImageBitmap` (plugin de `GLTFLoader`), jamais par URL blob +
  fetch, que la CSP d'une plateforme peut bloquer. Les textures de couleur sont en sRGB (three-vrm les marque lui-même).
- **Éclairage** : une seule lumière directionnelle d'intensité π, comme dans les exemples de three-vrm. Une lumière
  ambiante délave MToon : la peau, mesurée à 241,212,191 comme sur la miniature de VRoid, passait à 255,246,222 avec une
  ambiante de 0,4π (mesures faites sur un modèle précédent).
- **Coût** : la physique des cheveux et l'anticrénelage sont gardés, car le mode allégé n'apporte aucun gain mesuré
  intéressant. Le compteur de triangles de three.js (≈ 65 000) compte deux fois les primitives à contour MToon
  (≈ 35 000 triangles réels). Ces chiffres aussi viennent d'un modèle précédent ; l'androïde en a 38 736.

### Plan serré (`lib/vrm-frame.ts`)

La page de l'extension qui active l'avatar (popup ou page recruteur) calcule le cadrage de la tête et des épaules.
L'angle de vue est de 10,8° (18° en plan large), à environ 3,5 m. Un angle étroit agrandit le visage sans le déformer,
contrairement à une caméra rapprochée. Comme le visage remplit déjà l'image, le cadrage automatique des plateformes n'a
plus de raison de zoomer.

| Repère | Position |
| --- | --- |
| Haut des cheveux (`VRM_HEAD_TOP`) | y = 54 |
| Visage (cheveux → menton) | y ≈ 54 à 407 |
| Centre de la languette du col (`VRM_COLLAR_Y`) | y = 470 |
| Languette | x 564 à 592, y 458 à 482, au-dessus de y ≈ 536 (limite du cadrage automatique de Meet) |

- **Les repères sont définis par les os du squelette, pas en mètres**, pour suivre les proportions du modèle à chaque
  réexport. Celui de la languette (`VRM_FRAME_ANCHOR`) est à 102,7 % de `upperChest` vers `neck`. Les positions des os
  sont calculées avec les matrices glTF, car VRoid met des rotations sur la colonne.
- **La profondeur est prise au devant de la veste, à la hauteur de `upperChest`** (`VRM_DEPTH_REFERENCE`). Au bord du
  col, la veste recule de plusieurs centimètres en très peu de hauteur, et la caméra sautait.
- La languette est un motif de la texture de la veste, pas une pièce séparée.
- Les cheveux ont 18 px de marge au-dessus de la coupe 2:1 de Meet. Si des mèches étaient coupées, descendre le cadrage
  d'environ 15 px (languette vers y ≈ 485).

### Bouche

`MouthAnimator` est partagé avec le secours. Ses formes sont traduites en expressions VRM, avec un lissage de 45 ms à
l'ouverture et de 80 ms à la fermeture. Les seuils et les poids sont dans [architecture.md](architecture.md).

### Fond

Les fonds sont des SVG qui contiennent une image WebP (`avatar/fonds/`, copiés dans `fonds/` du build). `atrium` est le
fond par défaut, flouté à 4 px : à 8 px, le lieu devient méconnaissable. Sa source PNG n'est pas commitée.

### Modèle et allègement

`npm run vrm -- optimize` est **manuel** : la source `avatar/android-source.vrm` n'est pas commitée, et le build ne doit
pas en dépendre. `npm run vrm -- inspect` donne seulement un rapport.

- **Retirés** : la miniature, le pantalon, les chaussures et les morph targets inutilisés. Les sourcils `Fcl_BRW_*` sont
  gardés pour remplacer un jour `angry` en réflexion.
- **Textures** : 1024 px au plus. L'androïde passe de 16,4 à 6,5 Mo.
- **Retrait des cordons de capuche** (modèle précédent) : désactivé, car la règle pourrait retirer la languette du col.
- **gltf-transform** : écarté, car il supprime les extensions VRMC.

Un nouveau modèle doit garder le squelette humanoïde, le regard et les expressions VRM (`aa`, `ee`, `ih`, `oh`, `ou`,
`blink`). Vérifier chaque export avec `vrm.html?mouth=A&still=1`, puis E et O. Un modèle généré par IA (Meshy, par
exemple) n'a pas ces expressions : il peut servir d'inspiration, pas de source. L'apparence doit rester volontairement
non humaine : sa raideur se lit comme un style, et elle participe à la transparence.

### Licence

Le modèle est sous VRM Public License 1.0 (usage commercial autorisé), hors GPL : voir
[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

**Pièces VRoid** : utiliser un modèle fait avec VRoid Studio est autorisé. En revanche, une application qui génère des
avatars à partir des pièces de VRoid (cheveux, vêtements, textures prédéfinis) demande une
[licence séparée de pixiv](https://vroid.pixiv.help/hc/en-us/articles/4405813333657). Un futur créateur d'avatar dans
OtherSelf ne doit donc utiliser que des pièces qui ne viennent pas de VRoid.

## Avatar de secours

Code : `lib/avatar.ts` et `lib/fallback-assets.ts`. Il sert quand le 3D ne peut pas fonctionner, notamment sans GPU
utilisable par le navigateur. `avatarRenderer: "fallback"` force son utilisation (`"svg"` reste accepté comme synonyme).

### Contenu

Les images sont rendues à l'avance depuis `avatar/otherself.vrm`, au même plan serré. Elles sont dans `avatar/secours/`
(commité, copié dans `avatar-secours/` au build) :

- **Personnage entier au repos** sur fond transparent, sans marqueur : état inactif, `relaxed` fixe, tête immobile.
- **Yeux** (ouverts, fermés, regard de côté) **et bouche** (repos, M, E, A, O). Leurs zones sont trouvées par différence
  avec le rendu au repos, plus une marge.
- **`secours.json`** : positions des zones et du marqueur, relevées sur le modèle au repos.

### Animation

La page de l'extension qui active l'avatar compose le fond et le personnage en 0,10 à 0,18 s. `AvatarRenderer` ne
redessine ensuite que les zones des yeux, de la bouche et du marqueur. **Il n'y a ni respiration, ni mouvement de
tête** : seuls bougent la bouche, les yeux, le voyant et le marquage.

La bouche suit le niveau RMS du micro injecté : repos, M, E, puis A et O en alternance. Bouche, clignements aléatoires
et regard de côté suivent la machine à états. La page ne reçoit que des images, jamais la configuration ni la clé.

### Régénérer le secours

**Obligatoire après tout changement du modèle 3D, du cadrage ou des expressions.**

1. Lancer `npm run build && npm run vrm -- fallback`.
2. Comparer `avatar.html?state=…` et `vrm.html?state=…&still=1`.
3. Commiter `avatar/secours/`.

La génération (`scripts/render-fallback.ts`) ouvre le build dans un Chromium sans interface **avec le GPU**
(`--enable-gpu --ignore-gpu-blocklist --use-angle=gl`). Sans accélération, elle échoue, car le rendu 3D refuse le WebGL
logiciel.

Depuis la version 137, Chrome de marque ne charge plus d'extension non empaquetée en ligne de commande. Le script
cherche un Chromium dans cet ordre :

1. Un Chromium « for Testing » ou de distribution : `OTHERSELF_CHROMIUM=/chemin/vers/chrome npm run vrm -- fallback`.
2. Celui de Playwright (`npx playwright install chromium`), trouvé dans `~/.cache/ms-playwright/chromium-*`.
3. `chromium` ou `chromium-browser` dans le PATH.

Le résultat est déterministe : les images sont identiques d'une génération à l'autre. Sur la machine de référence, il
faut 5,6 à 5,9 s pour produire 9 images et `secours.json` (49 Ko).

## Machine à états (`lib/avatar-states.ts`)

### Qui décide de l'état

`Conversation` est la seule source de vérité. Elle déduit l'état à chaque événement, dans cet ordre de priorité :

1. pause ;
2. voix de l'avatar en cours : parole ;
3. recruteur qui parle : écoute ;
4. réponse en préparation, ou entre deux phrases déjà jouées : réflexion ;
5. sinon : inactif.

Une réponse envoyée à la page mais pas encore jouée reste « en réflexion » jusqu'au début réel de la lecture. Si elle
n'a pas commencé 4 s après le premier envoi, l'état passe à inactif et la raison est loguée.

- **Message d'état** : `{ type: 'state', state, previous, at, reason }` passe par le pont et est renvoyé à chaque
  connexion. L'offscreen et la page loguent `[etat] ancien → nouveau (raison)`.
- **Hochement** : `{ type: 'nod' }` part aux courtes pauses du recruteur (250 ms de silence), au plus toutes les 1,5 s.

### Ce que fait le rendu

Le rendu ne fait que réagir. Tous les réglages d'état sont dans une seule table, `STATE_STYLES` : regard, inclinaison,
hochements, clignements, respiration et expressions. Les fondus durent environ 300 ms. La bouche n'est pilotée qu'en
« parole » ; elle repart du repos en sortant (`MouthAnimator.reset`).

Le secours suit une version réduite : bouche, rythme des clignements et regard de côté en réflexion.

### Particularités des modèles VRoid

- **Expressions** (`Fcl_ALL_*`, sans `override`) : elles touchent aussi la bouche et les paupières, d'où des poids
  faibles (`relaxed` de 0,1 à 0,25). `relaxed` est atténué quand la bouche s'ouvre, et le clignement est réduit d'autant
  que les yeux sont déjà plissés.
- **`angry`** : dès 0,1, il abîme surtout la bouche (double trait) sans marquer les sourcils, sur l'ancien modèle comme
  sur l'androïde. La réflexion reste donc neutre.
- **Regard** (`lookAt` « bone ») : viser 90° ne tourne les yeux que de 8 à 12°. En réflexion, le regard vise donc 40° de
  côté et 25° vers le haut. La tête ne suit que 12 % de l'écart.

## Pages de test

| Page | Utilité |
| --- | --- |
| `vrm.html` | Aperçu 3D, images/s et temps de dessin ; parcourt les états. |
| `avatar.html` | Aperçu de l'avatar de secours avec une voix simulée ; parcourt les états. |
| `rehearsal.html?inject` | Banc de l'injection, toujours en « parole » (pas de pipeline voix). |

`?state=` impose un état sur `vrm.html` et `avatar.html`. Les autres paramètres sont propres à `vrm.html` :

- `?mouth=A` impose une forme de bouche, et `?speak=0` coupe la voix simulée.
- `?still=1` retire les clignements et les mouvements.
- `?angry=` et `?blink=1|0` imposent une expression ou l'état des paupières.
- `?pause=1` affiche l'image de pause.
- `?software=1` autorise le WebGL logiciel.
- `?model=` charge un autre modèle, copié à la main dans `avatar-vrm/` du build, jamais par le build.
