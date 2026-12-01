# Marqueur IA

Mise en œuvre de la règle 1 de [CLAUDE.md](../CLAUDE.md), qui fait foi. Code : `lib/badge.ts` ; réglages : `MARKING` dans
`lib/avatar-states.ts`. Les positions sont données dans le cadre de 1280×720.

## Marquage « IA »

- **Texte** : « IA » ou « AI » (`badgeText`, défaut selon `language`, 12 caractères au plus, jamais vide).
- **Police** : DejaVu Sans Mono Bold, en lettres pleines, embarquée (licence Bitstream Vera). Le popup ou la page
  recruteur rend le texte une fois (`lib/activation.ts`) : la page de la plateforme ne peut pas charger une police de
  l'extension.
- **Aspect** : gris froid #4b5361, capitales de 38 px, flou de 0,5 px, peint en « multiply » à 78 %. Il paraît imprimé
  et laisse transparaître les ombres du tissu.
- **Position (avatar 3D)** : centre en (652, 516), texte x 624 à 683, y 495 à 535.
  - Il tient entre les coutures de la veste : l'horizontale du bas du col à y ≈ 485-488, la verticale du milieu à
    x ≈ 600-608.
  - Il reste au-dessus de y ≈ 536, limite du cadrage automatique de Meet.

## Voyant d'état

La languette du col est repeinte à sa forme (quatre coins relevés), avec un halo de 26 px et un fondu entre états. Le
bleu a été choisi pour se distinguer des bandes turquoise du fond Atrium (≈ #3ad4e0).

| État | Couleur |
| --- | --- |
| Inactif, écoute | bleu #3b6cff |
| Réflexion | ambre #ffaa1f, respiration à 0,8 Hz |
| Parole | vert #2fd36b |

## Suivi du buste

- **Avatar 3D** : le voyant et le marquage sont épinglés à l'os `upperChest`, puis projetés à chaque image. Le marquage
  utilise en plus un repère du tissu : la normale du triangle de veste touché, avec les axes droite et bas dans le plan
  de la surface et des longueurs compensées pour garder sa taille. Il suit la pente de la veste, le buste et la
  respiration.
- **Avatar de secours** : même marquage et même voyant, à la position relevée sur le modèle au repos (fixe, marquage
  légèrement incliné).

## Image de pause (`lib/pause-frame.ts`)

Ni avatar, ni marquage, ni voyant : seulement le texte « Avatar IA en pause » ou « AI avatar paused ». Il suit la langue
de l'entretien (`language`), pas celle du navigateur, car c'est l'interlocuteur qui le lit.

## Toujours peint en dernier, jamais dans la texture

Le marqueur est peint en dernier dans le canvas 2D. Dans la texture du modèle, l'éclairage l'assombrirait, les cheveux
ou un bras pourraient le masquer, et le voyant ne pourrait pas changer de couleur à chaque image.

Autres choix écartés :

- **Pastille « ● IA »** (pilule sombre, voyant et texte) : rejetée sur planche, trop étrangère au personnage.
- **Texte sur la languette** : à 28 × 24 px, elle est trop petite. Elle sert de voyant, et le texte est imprimé à côté.

## Cadrage automatique des plateformes

Avec l'ancien plan large, le cadrage automatique de Meet (Framing) détectait le visage cartoon, zoomait et coupait le
bas de l'image, y compris avec un fond virtuel. Depuis le plan serré (voir [avatar.md](avatar.md)), Meet ne recadre
plus, avec ou sans cadrage automatique ni fond virtuel. Le marqueur est près du visage, au-dessus de y ≈ 536. Les autres
plateformes restent à vérifier ([feuille-de-route.md](feuille-de-route.md)).
