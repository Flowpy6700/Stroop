# Test de Stroop

Un jeu du test de Stroop en français, qui se joue uniquement à la voix.

Un mot de couleur s'affiche dans une autre couleur d'encre. Il faut dire à voix haute **la couleur de l'encre**, pas le mot écrit. Le micro valide dès que tu dis la bonne couleur. Fais le maximum de bonnes réponses avant la fin du temps.

Exemple : le mot **Bleu** écrit en rouge, il faut dire « rouge ».

## Comment jouer

1. Choisis la durée : 30, 60 ou 90 secondes.
2. Clique sur **Commencer** et autorise le micro si le navigateur le demande.
3. Après le décompte 3‑2‑1, dis la couleur de l'encre de chaque mot.
4. Une bonne réponse affiche ✓ et passe au mot suivant. Une mauvaise couleur affiche ✗ et compte une erreur.
5. À la fin, ton score s'affiche. Le meilleur score de chaque durée est gardé dans le navigateur.

Les quatre couleurs sont **bleu**, **noir**, **jaune** et **rouge**. Le micro accepte aussi « bleue », « noire », « rouges »…

Le bouton **Arrêter** interrompt la partie à tout moment.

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
