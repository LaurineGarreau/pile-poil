# Pile-Poil

Jeu d'ambiance multijoueur pour les soirées. Une télé ou un ordinateur sert d'écran commun, et chaque joueur joue sur son téléphone. Ça marche aussi à distance.

Tout le jeu tient dans un seul fichier : `index.html`.

## Le principe

À chaque manche, un joueur devient **le Souffleur**. Son téléphone lui montre en secret où se cache la cible sur une roue en demi-cercle, entre deux extrêmes (par exemple *Ennuyeux ↔ Palpitant*). Il dit son indice **à voix haute** (*« Un match de curling »*), appuie sur « J’ai dit mon indice », et les autres plantent leur fléchette à l'endroit où l'indice les amène.

- **Solo** : tout le monde vise en même temps sur son téléphone. Pile au centre, c'est 4 points, puis 3, puis 2. Le Souffleur gagne la moyenne des points de la tablée. Chacun est Souffleur 1, 2 ou 3 fois.
- **Duo** : les joueurs sont regroupés par deux (un trio si le nombre est impair), sans limite de nombre de duos. À chaque manche, chaque duo a sa propre carte et sa propre cible : l'un souffle l'indice à son partenaire, l'autre lance la fléchette, puis on inverse. Les points vont au duo, et le classement se fait par duo. Quelqu'un qui arrive en cours de partie est ajouté à un duo à la manche suivante.
- **Équipes** (Cerise contre Myrtille) : l'équipe du Souffleur place ensemble une seule fléchette (tout le monde peut la bouger en direct), puis l'équipe adverse parie que la cible est « à gauche » ou « à droite » pour 1 point. La première équipe à 7, 10 ou 15 points gagne. Une équipe qui fait 4 alors qu'elle est derrière au score rejoue tout de suite.

Seul(e) ? Lance la partie avec un seul joueur : c'est un **entraînement** de 5 manches où tu dois deviner où se cache la cible, sans Souffleur. Pratique pour tester.

Le maître du jeu peut ajouter ses propres cartes dans la salle d'attente (une par ligne, au format `Gauche / Droite`).

## Lancer une partie

1. Le maître du jeu ouvre le jeu sur la télé ou l'ordinateur et clique sur **Créer une partie**. Un QR code et un code de 4 lettres s'affichent.
2. Chaque joueur scanne le QR code avec son téléphone (ou ouvre l'adresse du jeu et tape le code), puis choisit un pseudo.
3. Le premier qui rejoint reçoit la **couronne** : il règle et lance la partie depuis son téléphone. L'écran a aussi tous les boutons (manche suivante, révéler, passer le tour, terminer). Sur l'écran, le bouton ♛ à côté d'un joueur lui donne la couronne et × le retire de la partie.

Pour jouer **à distance**, chacun rejoint avec le code depuis chez soi : tout s'affiche aussi sur les téléphones. L'hôte peut en plus partager l'écran de jeu en visio.

Pour afficher la partie sur **une deuxième télé**, ouvre le jeu sur cet écran, clique sur Rejoindre, tape le code puis choisis « Afficher sur une 2ᵉ télé ».

Si quelqu'un recharge sa page ou si son téléphone se met en veille, il revient automatiquement dans la partie. L'écran de jeu peut aussi être rechargé sans perdre la partie.

## Mettre le jeu en ligne (une seule fois)

Les téléphones doivent pouvoir ouvrir le jeu depuis une adresse web. Le plus simple et gratuit :

**GitHub Pages**
1. Crée un compte sur github.com, puis un nouveau dépôt public (par exemple `pile-poil`).
2. Dans le dépôt : *Add file → Upload files*, dépose `index.html`, puis *Commit changes*.
3. *Settings → Pages* : sous *Branch*, choisis `main` et `/ (root)`, puis *Save*.
4. Au bout d'une minute, le jeu est disponible à l'adresse `https://TON-PSEUDO.github.io/pile-poil/`.

**Netlify** : crée un compte gratuit sur netlify.com, puis glisse le dossier qui contient `index.html` sur la page app.netlify.com/drop.

Le jeu ouvert directement depuis le fichier (double-clic) fonctionne sur l'ordinateur, mais les téléphones ne pourront pas le rejoindre : il faut l'adresse web.

## Comment ça marche techniquement

- Pas de serveur à installer ni de compte pour les joueurs. L'écran de jeu garde l'état de la partie et les téléphones communiquent avec lui à travers un relais public gratuit (protocole MQTT sur WebSocket). Le jeu essaie dans l'ordre `broker.emqx.io`, `broker.hivemq.com`, `mqtt.eclipseprojects.io` puis `test.mosquitto.org`, et passe au suivant si l'un ne répond pas.
- Ces relais sont publics et sans garantie : n'écris rien de confidentiel dans les pseudos, indices ou cartes.
- Il faut une connexion internet sur l'écran et sur chaque téléphone (Wi-Fi ou 4G/5G, peu importe).
- Pour utiliser ton propre relais MQTT, ajoute `?broker=wss://ton-serveur/mqtt` à l'adresse du jeu sur l'écran : le QR code transmet ce réglage aux téléphones.
- Le QR code est généré par la bibliothèque qrcode-generator de Kazuhiko Arase (licence MIT), incluse dans le fichier.

## Photos

Avant de rejoindre (ou depuis la salle d'attente), chacun peut prendre un selfie avec son téléphone. La photo est réduite à une petite vignette et s'affiche à la place de l'initiale, et sur la fléchette du joueur quand il vise. Elle reste enregistrée sur le téléphone pour les parties suivantes ; « Retirer la photo » l'efface.

## Classement

En Solo et en Duo, après les résultats de chaque manche, le maître du jeu affiche le classement : sur l'écran, le top 5 se réorganise en direct (places gagnées, points de la manche, « X passe en tête ! »), et chaque téléphone affiche sa place et l'écart avec le joueur juste devant. À la fin, le podium se dévoile dans l'ordre : 3ᵉ, 2ᵉ, puis le gagnant.
