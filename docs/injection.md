# Injection, pause et rythme du dessin

Comment l'extension remplace la caméra et le micro, et ce qu'il faut tester. Vue d'ensemble :
[architecture.md](architecture.md).

## Voie A, injection

L'extension remplace `getUserMedia` et `enumerateDevices` dans l'onglet de l'entretien (`lib/inject.ts`, installé par
`entrypoints/content.ts`). Elle y ajoute un faux périphérique « Avatar IA – OtherSelf » et récupère le son du recruteur
depuis la page. Il n'y a pas de routage audio du système, et la plateforme ne peut pas retirer le marqueur IA.

La voie B (caméra virtuelle OBS et routage PipeWire) a été écartée.

**Micro sur Meet** : Meet n'affiche pas toujours « Avatar IA – OtherSelf » tant qu'on ne change pas de micro dans son
menu. `devicechange` est donc envoyé à l'installation, puis après 1 s et 3 s.

## Pause et reprise

Elles se commandent depuis le popup ou le bouton dans la page (`setPaused` dans `entrypoints/content.ts`). À la pause,
dans cet ordre :

1. La voix est coupée dans le micro injecté.
2. Le son du recruteur n'est plus envoyé et le pipeline est mis en pause (`Conversation.pause`). Le partage de l'onglet
   et le document offscreen restent ouverts, et Piper reste chargé.
3. L'image fixe « Avatar IA en pause » remplace l'avatar, au même rythme ([marqueur-ia.md](marqueur-ia.md)).

**Les pistes remises à la plateforme ne sont jamais arrêtées** : elle ne voit aucune coupure. La réponse qui suit la
pause commence par le rappel court ([moteur.md](moteur.md)).

Les délais sont logués depuis le clic : `pause : voix coupée … ms après le clic`, `première image dessinée …` et
`[llm] pause : pipeline d'écoute arrêté …`.

La vraie caméra et le vrai micro ne sont pas rendus pendant la pause : la règle 1 ne le permet pas en l'état (voir
[feuille-de-route.md](feuille-de-route.md)).

## Retirer complètement

Ce bouton du popup retire l'injection, arrête les pistes et le partage, puis ferme le document offscreen. Il faut
ensuite choisir de nouveau la vraie caméra et le vrai micro dans les réglages de la plateforme.

Si l'onglet est fermé ou rechargé, le partage et le pont s'arrêtent d'eux-mêmes.

## Rythme du dessin (`lib/frame-clock.ts`)

L'objectif est de 30 images/s, même quand l'onglet est masqué. Les horloges sont essayées dans cet ordre :

1. **Minuteur dans un worker** (URL blob). Il n'est **jamais tenté sur une page qui impose les Trusted Types**, comme
   Meet : Chrome y loguait une erreur à chaque activation. `lib/trusted-types.ts` les détecte dans les balises meta et
   dans l'en-tête CSP, lu par une requête HEAD de même origine.
2. **Horloge Web Audio**, si le worker est exclu ou refusé par la CSP. Elle n'a aucune URL à charger.
   - Des `ConstantSourceNode` d'un tiers de période (≈ 11 ms) s'enchaînent sur l'horloge audio. La fin de chacun
     (`onended`) donne un battement.
   - Ils sont reliés à une destination MediaStream privée, jamais à `ctx.destination`.
   - **Pas de source d'une période entière** : en arrière-plan, les fins arrivaient groupées et la page ne recevait que
     26 images/s.
   - Pas de `ScriptProcessorNode` : il est déprécié, et Chrome affichait un avertissement sur Meet.
3. **`setInterval`**, en dernier recours. Chrome le ralentit en arrière-plan.

Le log `[inject] vidéo : … (horloge …, onglet masqué)` indique l'horloge utilisée.

**Banc** (page à Trusted Types, images comptées à leur réception) : 30,0 images/s onglet visible et 29,99 pendant
5 min 30 onglet masqué. L'ancienne horloge `ScriptProcessorNode` donnait 29,97 et 29,99.

## Tester sur une plateforme

L'injection et le son ne se vérifient que dans un vrai navigateur, **avec le build de production** (`npm run build`,
dossier `.output/chrome-mv3`). Avec `npm run dev`, WXT ajoute ses propres permissions et son rechargement à chaud :
l'extension plantait dès l'activation sur Meet.

**Préparation**

1. Utiliser deux comptes, A pour l'avatar et B pour le recruteur, de préférence avec un casque.
2. Autoriser la caméra et le micro pour le site (cadenas de la barre d'adresse).
3. Côté avatar, désactiver le cadrage automatique (Meet : Paramètres → Vidéo → Cadrage / Framing) et le fond virtuel.
4. Dans le popup, cliquer sur « Activer sur cet onglet ». Sur Teams, le faire avant d'entrer en réunion.
5. Cliquer sur le bouton OtherSelf dans la page, puis partager l'onglet avec son son.
6. Si besoin, changer de micro dans la plateforme pour qu'elle redemande les flux.

Recharger l'onglet annule l'injection.

**Logs**

| Console | À observer |
| --- | --- |
| Onglet | `[inject]`, toutes les 5 s : images/s, temps de dessin, formes de bouche et niveau max ; `[etat]` ; `[preview]` |
| Document offscreen | `[llm]`, `[tts]`, `[vad]`, `LATENCE …`, transcription horodatée `Recruteur : …` / `Avatar : …` |

La console du document offscreen s'ouvre depuis `chrome://extensions` → « Inspecter les vues : offscreen.html ». Ce lien
n'apparaît qu'après l'activation et le rechargement de `chrome://extensions`.

**Sans plateforme** : la page recruteur ([tournage.md](tournage.md)), la page voices ([voix.md](voix.md) ; jeu
`?jeu=entretien`) et les pages de test de [avatar.md](avatar.md).
