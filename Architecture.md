# Base de données

### 1ère version

![Database](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/BDD.png)

# Interface utilisateur / Maquette

## 1ère version

### Page d'accueil

La page d'accueil introduit le nouveau client au site. Il comprend une description et permet de se connecter et de s'inscrire dans le jeu. Un accès vers un mode d'essai est également permis pour tester l'application (2ème version).

![Home page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/home.png)

### Pop-ups d'inscription et de login

Les Pop-ups d'inscription et de login sont de types classiques avec des formulaires.

Login
- Nom
- Password

Inscription
- Nom
- Password
- email
- Captcha?

### Page de choix du camp

Cette page a pour but de permettre au joueur de choisir un des 2 camps lors de son inscription. Le choix est définitif.

![Choose side Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/chooseside.png)

### Page d'accueil de connexion

La page d'accueil de connexion accueil le joueur lors de sa connexion, on peut y voir des informations générales par exemple sur le serveur, des événements ou des nouveautés.

Cette page remplace la page d'accueil une fois l'utilisateur connecté.

![Connected Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/connected.png)

### Page de la liste des adversaires

Lorsque le joueur connecté appuie sur le bouton de menu "combat" il va accéder à une page avec la liste des adversaires possibles. Les joueurs sont obligatoirement de la faction adverse et si possible avec un niveau assez proche.

![Opponent list Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/opponentlist.png)

### Page de détails de l'adversaire

Lorsque le joueur connecté choisi un adversaire dans liste des adversaires possibles, il a droit a un aperçu des détails de l'adversaire ainsi que les siennes afin de comparer pleinement ses possibilités de victoire. Finalement il peut combattre son adversaire en cliquant sur le bouton associé.

Une fonction avancé permettrait également un aperçu globale des chances de victoire calculée par le programme.

![Opponent detail Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/opponentdetail.png)

### Page de résultat du combat

À la fin du combat, le serveur affiche le résultat du combat (victoire/défaite ou éventuellement égalité. À voir avec le système de combat) et les récompenses du joueur qui sont de l'argent virtuelle et de l'expérience pour monter de niveau.

![Opponent result Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/opponentresult.png)

### Page de profil du joueur

La page de profil de joueur permet à celui-ci d'avoir un aperçu de ses équipement et de son image. informations, de ses attributs (force, défense, vitesse, agilité) ainsi que de ses statistiques. Cette page permet également (comme le bouton de menu du même nom) d'accéder à l'inventaire des armes et boucliers du joueur.

![Character page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/character.png)

![Character attributs Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/characterattributs.png)

![Character statistiques Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/characterstatistiques.png)

### Page d'inventaire du joueur

La page d'inventaire liste les objets que le joueur possède. La 1ère version comprend armes et boucliers. Il n'y a pas de restrictions d'équipements.

![Inventory Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/inventory.png)

### Page du magasin

La page du magasin liste les objets que le joueurs peut acheter. Le design est presque similaire à celui de l'inventaire mais le bouton "Équiper" est remplacé par le bouton "Acheter" et que l'affichage comprend le prix des armes. Il n'y a pas de mode de vente des objets du joueur pour le moment.

![Shop Page](https://github.com/HE-Arc/BlackOrWhite/blob/master/doc/shop.png)