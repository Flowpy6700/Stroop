# Test de Stroop

Un jeu du test de Stroop en français, qui se joue uniquement à la voix.

Un mot de couleur s'affiche dans une autre couleur d'encre. Il faut dire à voix haute **la couleur de l'encre**, pas le mot écrit. Le micro valide dès que tu dis la bonne couleur. Fais le maximum de bonnes réponses avant la fin du temps.

Exemple : le mot **Bleu** écrit en rouge, il faut dire « rouge ».

On peut jouer **en local**, sur un seul téléphone qu'on se passe, ou **en ligne** : chacun sur son téléphone, dans la même partie, grâce à un lien d'invitation.

## Comment jouer

1. Choisis la durée : 30, 60 ou 90 secondes.
2. Clique sur **Commencer** et autorise le micro si le navigateur le demande.
3. Après le décompte 3‑2‑1, dis la couleur de l'encre de chaque mot.
4. Une bonne réponse affiche ✓ et passe au mot suivant. Une mauvaise couleur affiche ✗ et compte une erreur.
   Bloqué sur un mot que le micro ne comprend pas ? Dis **« passe »** ou **« suivant »** : le mot est sauté, sans point ni erreur.
5. À la fin, ton score s'affiche et ton record est mis à jour si tu l'as battu.

Il y a 11 couleurs : **bleu**, **noir**, **jaune**, **rouge**, **rose**, **marron**, **gris**, **violet**, **vert**, **orange** et **blanc**. Chaque mot a un fin contour sombre, pour que le blanc et le jaune se voient sur l'écran blanc. Le micro accepte aussi les accords (« bleue », « verte », « blanche »…) et quelques mots qu'il comprend souvent de travers (« verre » pour vert, par exemple).

Le bouton **Arrêter** interrompt la partie à tout moment.

## Jouer en ligne avec un lien

1. Touche **En ligne, avec un lien** en haut de la page.
2. Écris ton pseudo et touche **Créer une partie**. Tu es l'hôte.
3. Touche **Envoyer l'invitation** pour partager le lien (WhatsApp, SMS…), ou **Copier**.
4. Tes amis ouvrent le lien dans Chrome, écrivent leur pseudo, touchent **Rejoindre la partie**, puis **Je suis prêt**. Ça ouvre leur micro.
5. L'hôte choisit la durée et touche **Lancer la partie**. Tout le monde a le même décompte et les mêmes mots, dans le même ordre.
6. Les scores de chacun s'affichent en direct sous la console, puis le classement à la fin.
7. L'hôte peut lancer une **Nouvelle manche**, **Retirer** un joueur, ou **Fermer la partie**.

Jusqu'à 12 joueurs par partie. Ceux qui ne sont pas prêts au lancement regardent la manche et jouent la suivante. Si l'hôte quitte la page puis revient sur le lien, il peut **reprendre sa partie**.

Les messages passent par un relais public gratuit (broker.emqx.io), sans compte à créer. Il ne reçoit que les pseudos et les scores, jamais le son. Comme il est public, n'utilise pas ton vrai nom comme pseudo.

## Joueurs et scores (mode local)

Sous la console, la partie **Joueurs** garde les scores de chacun :

- **Ajouter** : écris un pseudo et touche Ajouter. Le nouveau joueur devient celui qui joue.
- **Choisir qui joue** : touche le nom d'un joueur avant de lancer la partie. Son nom s'affiche sur l'écran de gauche.
- **Classement** : les joueurs sont classés selon leur record pour la durée choisie, avec leurs records en 30, 60 et 90 s et le nombre de parties jouées.
- **Scores à zéro** : efface les records d'un joueur. Touche deux fois pour confirmer.
- **Retirer** : supprime un joueur. Touche deux fois pour confirmer.
- **Remettre tous les scores à zéro** : efface les records de tout le monde, sans retirer les joueurs.

Seules les parties allées jusqu'au bout comptent. Sans joueur, on joue en invité et le score n'est pas gardé.

Les joueurs et les scores sont enregistrés **dans le navigateur du téléphone ou de l'ordinateur** : ils restent quand on ferme la page, mais ne passent pas d'un appareil à l'autre. Vider les données du site dans Chrome les efface.

## Navigateurs compatibles

| Où | Micro |
|---|---|
| Chrome ou Edge sur ordinateur | Oui |
| Chrome sur Android | Oui |
| Safari (Mac, iPhone, iPad) | Non |
| Firefox | Non |

Il faut aussi :
- une **connexion internet**, parce que la reconnaissance vocale du navigateur passe par internet ;
- une page ouverte en **https** quand elle est en ligne (GitHub Pages le fait tout seul).

Quand le micro n'est pas disponible, le jeu affiche un message qui explique pourquoi.

## Jouer sur ton ordinateur

Ouvre `index.html` dans Chrome ou Edge, en double-cliquant dessus ou en le glissant dans la fenêtre du navigateur.

## Jouer sur téléphone

Sur téléphone, le micro **ne marche pas** si tu ouvres `index.html` depuis les téléchargements : l'adresse commence alors par `content://` et Chrome refuse le micro, sans aucun réglage pour l'autoriser. Il faut mettre la page en ligne (voir ci-dessous), puis ouvrir le lien `https://` dans Chrome.

## Mise en ligne avec GitHub Pages

1. Crée un dépôt public sur GitHub et mets `index.html` à sa racine.
2. Va dans **Settings → Pages**.
3. Dans **Source**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, et enregistre.
4. Après une minute, ouvre `https://<ton-pseudo>.github.io/<nom-du-depot>/` dans Chrome et autorise le micro.

## En cas de problème

- **« Le micro est refusé »** : touche l'icône à gauche de l'adresse, puis Autorisations (ou Paramètres du site), autorise le micro, puis touche Réessayer.
- **« Sur téléphone, le micro ne marche pas quand le fichier est ouvert depuis les téléchargements »** : mets la page en ligne avec GitHub Pages et ouvre le lien `https://`.
- **« La reconnaissance vocale a besoin d'une connexion internet »** : vérifie ta connexion.
- **« Le micro ne marche que si la page est ouverte en https »** : utilise l'adresse en `https://`, ou ouvre le fichier directement sur ton ordinateur.
- **Le micro comprend mal** : parle distinctement, un mot à la fois, dans un endroit calme.

## Fichiers

- `index.html` : le jeu complet (HTML, CSS et JavaScript), sans rien à installer.
- `README.md` : ce fichier.
