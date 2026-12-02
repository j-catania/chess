# P2P Chess

Jeu d’échecs à deux joueurs dans le navigateur. Les coups et les messages du
chat sont échangés directement entre les navigateurs via WebRTC et PeerJS.

## Fonctionnalités

- Partie entre un hôte (Blancs) et un invité (Noirs), sans serveur de jeu.
- Lien d’invitation à copier et à partager.
- Échiquier adapté aux écrans mobiles, historique des coups et chat P2P.
- Réinitialisation de la partie synchronisée entre les deux joueurs.

## Jouer

1. Ouvrez [chess.jcatania.io](https://chess.jcatania.io/) pour créer une partie.
2. Copiez le lien affiché et transmettez-le à votre adversaire.
3. L’adversaire ouvre ce lien : la partie commence dès que la connexion est établie.

L’hôte joue les Blancs et commence ; l’invité joue les Noirs. Les deux joueurs
doivent garder la page ouverte pendant la partie.

## Lancer en local

Le projet est une page statique : aucune installation ni compilation n’est
nécessaire. Servez le dossier avec un serveur HTTP local, par exemple :

```bash
python3 -m http.server 8000
```

Ouvrez ensuite <http://localhost:8000/> dans votre navigateur. Pour jouer à
deux, l’autre joueur doit pouvoir accéder à cette page et à l’URL d’invitation.
La connexion WebRTC peut nécessiter un accès Internet et dépend du réseau de
chaque joueur.

## Règles prises en charge

Les déplacements de base des pièces sont gérés, ainsi que les prises et la
promotion automatique du pion en dame. Cette version ne gère pas l’échec,
l’échec et mat, le roque ni la prise en passant ; elle ne remplace donc pas un
jeu d’échecs complet.

## Dépendances et déploiement

La page charge PeerJS, Tailwind CSS et Font Awesome depuis des CDN. PeerJS
utilise son infrastructure publique pour établir la connexion ; les données
de jeu et de chat sont ensuite envoyées sur le canal de données WebRTC entre
les deux navigateurs.

Le fichier `CNAME` configure le domaine personnalisé `chess.jcatania.io`.
Le site peut être déployé comme site statique en publiant `index.html` et
`CNAME` avec un hébergeur compatible.
