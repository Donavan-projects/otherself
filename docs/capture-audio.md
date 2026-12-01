# Son du recruteur et écho

Comment OtherSelf entend l'interlocuteur, et pourquoi d'autres solutions ont été écartées. Vue d'ensemble :
[architecture.md](architecture.md).

## Partage de l'onglet (`lib/share-tab.ts`)

Après l'activation, un bouton injecté dans la page ouvre la fenêtre de partage standard de Chrome sur l'onglet courant,
son compris (`getDisplayMedia`, `preferCurrentTab`). L'extension capte ainsi ce que la plateforme joue réellement, quel
que soit son décodage, sans aucune permission.

- Si la plateforme a remplacé `getDisplayMedia`, la version d'origine est reprise d'un cadre vierge.
- La vidéo du partage est arrêtée aussitôt. Le flux n'est jamais remis à la plateforme.
- Le son est lu par un AudioWorklet (URL blob), ou par `MediaStreamTrackProcessor` si la CSP refuse le blob.
- Il part vers le document offscreen à 24 kHz, ramené à 16 kHz pour Silero. Son et voix circulent par un pont en monde
  isolé (`entrypoints/bridge.content.ts`).
- Le partage reste ouvert pendant une pause. Il s'arrête au retrait complet, ou quand l'onglet est fermé ou rechargé.

Le son partagé ne contient ni le micro de l'utilisateur, ni la voix de l'avatar : elle ne sort que par le micro injecté
et par le retour audio du document offscreen (`lib/monitor.ts`). **Dans la page, la voix ne va jamais vers
`ctx.destination`** : elle serait captée avec le son de l'onglet et repartirait dans la transcription.

## Traitements audio : ne jamais les réactiver

L'annulation d'écho, la réduction de bruit et le gain automatique sont coupés dans les contraintes de `getDisplayMedia`.
Leurs réglages effectifs sont logués.

L'annulation d'écho prend la sortie de l'onglet comme référence. C'est justement le son à capter : elle le détruit.

## Solutions écartées

- **`tabCapture`** : Chrome annonce cette permission comme « Lire et modifier toutes vos données sur tous les sites
  Web », ce qui est contraire à la règle 6.
- **Pistes WebRTC** : Meet décode l'audio reçu en WebAssembly (NetEq) et le joue par Web Audio. Ses pistes WebRTC et ses
  éléments `<audio>` restent silencieux.

La page `rehearsal` ne peut pas servir de recruteur pour ce pipeline : sa voix vient de la synthèse vocale du système,
qui ne passe pas par le son de l'onglet. La page recruteur le permet (voir [tournage.md](tournage.md)).

## Écho et interruption

Un casque est recommandé. Sans casque, la voix de l'avatar peut revenir par le micro de l'interlocuteur. Protections,
dans `lib/conversation.ts` :

- **Seuil d'interruption** : `bargeInMs`, 600 ms de parole réelle par-dessus l'avatar ; 2 s pendant l'ouverture (voir
  [moteur.md](moteur.md)).
- **Écho reconnu** : une transcription qui reprend surtout les mots de l'avatar est ignorée.
- **Alerte `[vad]`** si de la parole est détectée pendant que l'avatar parle.
