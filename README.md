# Test de Stroop

Un jeu du test de Stroop en français, qui se joue uniquement à la voix.

Un mot de couleur s'affiche dans une autre couleur d'encre. Il faut dire à voix haute **la couleur de l'encre**, pas le mot écrit. Le micro valide dès que tu dis la bonne couleur.

Exemple : le mot **Bleu** écrit en rouge, il faut dire « rouge ».

On peut jouer **en local**, sur un seul téléphone qu'on se passe, ou **en ligne** : chacun sur son téléphone, dans la même partie, grâce à un lien d'invitation.

## Comment jouer

1. Choisis tes réglages (niveau, mode, durée).
2. Touche **Commencer** et autorise le micro si le navigateur le demande.
3. Après le décompte 3‑2‑1, dis la couleur de l'encre de chaque mot.
4. Une bonne réponse affiche ✓ et passe au mot suivant. Une mauvaise couleur affiche ✗ et compte une erreur.
5. Bloqué sur un mot que le micro ne comprend pas ? Dis **« passe »** ou **« suivant »** : le mot est sauté, sans point ni erreur.

### Points
- 1 point par bonne réponse.
- **Bonus de série** : chaque série de 5 bonnes réponses d'affilée donne 1 point de plus.
- En chrono, **chaque erreur coûte 2 secondes**.

### Écran de fin
Tes points, tes bonnes réponses, tes erreurs, ton **temps moyen par mot**, ta meilleure série, les **encres qui t'ont le plus piégé**, et un petit graphique de tes 10 dernières parties.

## Réglages

**Niveau**
- **Facile** : 4 couleurs.
- **Normal** : toutes les couleurs.
- **Difficile** : toutes les couleurs, et le mot bouge, change de taille et de place, sur un fond d'une autre couleur.

**Mode**
- **Chrono** : 30, 60 ou 90 secondes.
- **Mort subite** : pas de limite de temps, la partie s'arrête à la première erreur.

**Options**
- **Couleurs pour daltoniens** : voir plus bas.
- **Son** : un bip pour une bonne réponse, un buzz pour une erreur, le décompte et les 3 dernières secondes.

**Tester le micro** : dis chaque couleur une fois. Celles que le micro comprend s'allument. Pratique pour repérer un mot mal compris avant de jouer, et pour voir chaque couleur avec son nom.

Chaque combinaison de réglages a son propre classement, pour que les records restent comparables.

## Couleurs et daltonisme

Il y a 11 couleurs : bleu, noir, jaune, rouge, rose, marron, gris, violet, vert, orange et blanc.

Les teintes ont été choisies avec une simulation du daltonisme rouge-vert (protanopie et deutéranopie), la forme la plus courante, pour que deux couleurs ne se ressemblent jamais trop. Les couleurs claires (blanc, jaune, rose) ont un contour sombre pour se voir sur l'écran blanc.

L'option **Couleurs pour daltoniens** garde les 6 couleurs qui restent les plus faciles à distinguer : **noir, blanc, jaune, rouge, gris et violet** (en facile : bleu, noir, blanc et jaune).

## Jouer en ligne avec un lien

1. Touche **En ligne, avec un lien** en haut de la page.
2. Écris ton pseudo et touche **Créer une partie**. Tu es l'hôte.
3. Choisis les réglages : ils s'appliquent à tout le monde.
4. Touche **Envoyer l'invitation** pour partager le lien (WhatsApp, SMS…), ou **Copier**.
5. Tes amis ouvrent le lien dans Chrome, écrivent leur pseudo, touchent **Rejoindre la partie**, puis **Je suis prêt**. Ça ouvre leur micro.
6. Touche **Lancer la partie**. Tout le monde joue **en même temps** : même décompte, mêmes mots dans le même ordre, et chacun avance à son rythme.
7. Les scores s'affichent en direct, puis le classement à la fin.
8. L'hôte peut lancer une **Nouvelle manche**, **Retirer** un joueur, ou **Fermer la partie**.

Jusqu'à 12 joueurs par partie. Ceux qui ne sont pas prêts au lancement **regardent l'écran d'un joueur** en direct, et peuvent changer de joueur. Ils jouent la manche suivante.

Si quelqu'un quitte la page ou change d'app, la connexion revient toute seule à son retour. En rouvrant le lien, on retrouve directement sa partie.

Dans la même pièce, écartez-vous un peu : le micro d'un joueur peut entendre la réponse de son voisin.

Les messages passent par un relais public gratuit (broker.emqx.io), sans compte à créer. Il ne reçoit que les pseudos et les scores, jamais le son. Comme il est public, n'utilise pas ton vrai nom comme pseudo.

## Joueurs et scores (mode local)

Sous les réglages, la partie **Joueurs** garde les scores de chacun :

- **Ajouter** : écris un pseudo et touche Ajouter. Le nouveau joueur devient celui qui joue.
- **Choisir qui joue** : touche le nom d'un joueur avant de lancer la partie.
- **Classement** : selon le record de chacun pour les réglages choisis.
- **Scores à zéro** : efface les records d'un joueur. Touche deux fois pour confirmer.
- **Retirer** : supprime un joueur. Touche deux fois pour confirmer.
- **Remettre tous les scores à zéro** : efface les records de tout le monde, sans retirer les joueurs.

Seules les parties allées jusqu'au bout comptent. Sans joueur, on joue en invité et le score n'est pas gardé.

Les joueurs, les scores et les réglages sont enregistrés **dans le navigateur du téléphone ou de l'ordinateur** : ils restent quand on ferme la page, mais ne passent pas d'un appareil à l'autre.

## Navigateurs compatibles

| Où | Micro |
|---|---|
| Chrome ou Edge sur ordinateur | Oui |
| Chrome sur Android | Oui |
| Safari (Mac, iPhone, iPad) | Non |
| Firefox | Non |

Il faut aussi une **connexion internet** et une page ouverte en **https** quand elle est en ligne (GitHub Pages le fait tout seul).

## Jouer sur ton ordinateur

Ouvre `index.html` dans Chrome ou Edge, en double-cliquant dessus.

## Jouer sur téléphone

Sur téléphone, le micro **ne marche pas** si tu ouvres `index.html` depuis les téléchargements (adresse en `content://`). Il faut ouvrir la page en ligne, en `https://`.

## Mise en ligne avec GitHub Pages

1. Crée un dépôt public sur GitHub et mets `index.html` à sa racine.
2. Va dans **Settings → Pages**.
3. Dans **Source**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, et enregistre.
4. Après une minute, ouvre `https://<ton-pseudo>.github.io/<nom-du-depot>/` dans Chrome et autorise le micro.

## En cas de problème

- **« Le micro est refusé »** : touche l'icône à gauche de l'adresse, puis Autorisations (ou Paramètres du site), autorise le micro, puis touche Réessayer.
- **« Sur téléphone, le micro ne marche pas quand le fichier est ouvert depuis les téléchargements »** : ouvre le lien `https://` du jeu.
- **« La reconnaissance vocale a besoin d'une connexion internet »** : vérifie ta connexion.
- **Un mot n'est jamais reconnu** : fais le **test du micro**, et regarde ce qui s'affiche sous « Micro : à l'écoute ». En attendant, dis « passe ».
- **En ligne, « Connecté » ne s'affiche pas** : vérifie ta connexion, puis recharge la page.

## Fichiers

- `index.html` : le jeu complet (HTML, CSS et JavaScript), sans rien à installer.
- `README.md` : ce fichier.
