# Test de Stroop

Un jeu du test de Stroop en français, qui se joue uniquement à la voix.

Un mot de couleur s'affiche dans une autre couleur d'encre. Il faut dire à voix haute **la couleur de l'encre**, pas le mot écrit. Le micro valide dès que tu dis la bonne couleur.

Exemple : le mot **Bleu** écrit en rouge, il faut dire « rouge ».

On peut jouer :
- **seul**, pour battre ses records ;
- **en soirée**, sur un seul téléphone qu'on se passe, chacun son tour ;
- **en ligne**, chacun sur son téléphone, dans la même partie, grâce à un lien ou un QR code d'invitation ;
- au **défi du jour** : la même suite de mots pour tout le monde, et le plus rapide gagne.

En bas de la page, une partie explique **l'effet Stroop** et permet de **mesurer le tien** en une minute.

## Sommaire
- [Comment jouer](#comment-jouer)
- [Réglages](#réglages)
- [Couleurs et daltonisme](#couleurs-et-daltonisme)
- [Joueurs et scores](#joueurs-et-scores-mode-local)
- [Soirée : chacun son tour](#soirée--chacun-son-tour)
- [Défi du jour](#défi-du-jour)
- [Jouer en ligne avec un lien ou un QR code](#jouer-en-ligne-avec-un-lien-ou-un-qr-code)
- [L'effet Stroop et ta mesure](#leffet-stroop-et-ta-mesure)
- [Navigateurs compatibles](#navigateurs-compatibles)
- [Mise en ligne avec GitHub Pages](#mise-en-ligne-avec-github-pages)
- [En cas de problème](#en-cas-de-problème)

## Comment jouer

1. Choisis tes réglages (niveau, mode, durée, daltonisme, options).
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
- **Progressif** : on commence avec 4 couleurs, et une nouvelle couleur s'ajoute toutes les 10 bonnes réponses, jusqu'à les avoir toutes.
- **Difficile** : toutes les couleurs, et le mot bouge, change de taille et de place, sur un fond d'une autre couleur.

**Mode**
- **Chrono** : 30, 60 ou 90 secondes.
- **Mort subite** : pas de limite de temps, la partie s'arrête à la première erreur.

**Daltonisme** : Aucun, Rouge-vert ou Bleu-jaune. Voir plus bas.

**Options**
- **Mode inversé** : de temps en temps (environ un mot sur cinq), la consigne **« Lis le mot »** s'affiche au-dessus du mot. Pour ce mot-là, il faut dire **le mot écrit**, pas la couleur de l'encre. Les deux règles se mélangent pendant toute la partie : c'est très piégeur.
- **Son** : un bip pour une bonne réponse, un buzz pour une erreur, le décompte et les 3 dernières secondes.

**Tester le micro** : dis chaque couleur une fois. Celles que le micro comprend s'allument. Pratique pour repérer un mot mal compris avant de jouer, et pour voir chaque couleur avec son nom.

Chaque combinaison de réglages a son propre classement, pour que les records restent comparables.

## Couleurs et daltonisme

Il y a 11 couleurs : bleu, noir, jaune, rouge, rose, marron, gris, violet, vert, orange et blanc.

Les teintes ont été choisies avec une simulation du daltonisme, pour que deux couleurs ne se ressemblent jamais trop. Les couleurs claires (blanc, jaune, rose) ont un contour sombre sur fond clair, et les couleurs foncées (noir, marron, bleu) un contour clair sur fond sombre.

Le réglage **Daltonisme** ne garde que les couleurs qui restent bien différentes pour ton type de daltonisme :

| Réglage | Pour qui | Couleurs | En facile |
|---|---|---|---|
| Aucun | vision normale | les 11 | bleu, noir, jaune, rouge |
| **Rouge-vert** | protanopie, deutéranopie (le plus courant) | noir, blanc, jaune, rouge, violet, gris | noir, blanc, jaune, rouge |
| **Bleu-jaune** | tritanopie (plus rare) | noir, rouge, rose, vert, blanc, marron, gris | noir, rouge, rose, vert |

Chaque type a son propre classement. Si une paire de couleurs te pose encore problème, fais le **test du micro** : chaque couleur s'y affiche avec son nom.

## Soirée : chacun son tour

Pour jouer à plusieurs sur **un seul téléphone**. Il faut au moins 2 joueurs dans la liste.

1. Dans **Joueurs**, touche **🎉 Soirée : chacun son tour**.
2. Choisis **qui joue**, le nombre de **tours par joueur** (1, 2 ou 3) et, si tu veux, **Ordre au hasard**.
3. Touche **Commencer la soirée**. Le micro s'ouvre une seule fois pour toute la soirée.
4. Le jeu annonce **« Au tour de … »** avec un compte à rebours de 5 secondes, le temps de passer le téléphone, puis la partie démarre toute seule.
5. Entre deux tours, le micro ignore ce qu'on dit : pas de risque de compter une réponse par erreur.
6. À la fin, le **classement de la soirée** s'affiche, avec le total de points de chacun.

Pendant la soirée, on peut faire une **Pause**, **Passer son tour**, ou **Terminer la soirée** pour voir le classement tout de suite. Si la page se ferme, la soirée reprend où elle en était. Chaque tour compte aussi pour les records personnels.

## Défi du jour

Touche **🏁 Défi du jour** sur l'écran de départ.

- **20 mots**, la **même suite pour tout le monde** ce jour-là, sur tous les téléphones. Elle change chaque jour. (Avec un réglage Daltonisme, les couleurs ne sont pas les mêmes : la suite est alors commune à ceux qui ont le même réglage.)
- Le but est d'aller **le plus vite possible** : le chrono compte le temps pour dire les 20 couleurs.
- Chaque **erreur ajoute 2 secondes**, et dire **« passe » ajoute 5 secondes**.
- Les réglages sont imposés (niveau normal, pas de mode inversé), pour que tout le monde fasse le même défi. Seul le réglage **Daltonisme** est gardé. Tes réglages reviennent après le défi.
- On peut le refaire autant de fois qu'on veut : ton **meilleur temps du jour** est gardé pour le joueur choisi, avec un classement du jour des joueurs du téléphone.
- Touche **Partager mon temps** pour envoyer ton temps à tes amis, avec le lien du défi. Ce lien (`…/Stroop/?defi`) ouvre directement le défi du jour.

## Jouer en ligne avec un lien ou un QR code

1. Touche **En ligne, avec un lien** en haut de la page.
2. Écris ton pseudo et touche **Créer une partie**. Tu es l'hôte.
3. Choisis les réglages : ils s'appliquent à tout le monde.
4. Invite tes amis :
   - à distance, touche **Envoyer l'invitation** pour partager le lien (WhatsApp, SMS…), ou **Copier** ;
   - dans la même pièce, montre le **QR code** affiché sous le lien. Touche **Afficher en grand** pour qu'il remplisse l'écran du jeu. Les autres le scannent avec l'appareil photo de leur téléphone.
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

Les joueurs, les scores, les réglages, les meilleurs temps du défi et ta dernière mesure de l'effet Stroop sont enregistrés **dans le navigateur du téléphone ou de l'ordinateur** : ils restent quand on ferme la page, mais ne passent pas d'un appareil à l'autre.

## L'effet Stroop et ta mesure

En bas de la page, la partie **« L'effet Stroop : pourquoi c'est si dur ? »** explique simplement :
- ce qu'est l'effet Stroop, décrit en 1935 par John Ridley Stroop ;
- pourquoi la lecture, devenue automatique, gêne quand on doit nommer la couleur ;
- quelle partie du cerveau fait l'arbitre, et à quoi sert ce test en psychologie ;
- pourquoi le mode inversé est piégeur, et si on peut s'améliorer.

Le lien **« Pourquoi c'est si dur ? »**, en haut de la page, y mène directement.

**Mesurer mon effet Stroop** (1 minute) : 24 mots, de trois sortes, mélangés :
- **8 mots pareils** : le mot et l'encre disent la même couleur (le mot Rouge en rouge) ;
- **8 sans mot** : des XXXX en couleur ;
- **8 mots contradictoires** : le mot contredit l'encre (le mot Jaune en bleu).

Il n'y a pas de chrono : prends ton temps et dis la couleur de chacun. À la fin, le jeu affiche ton **temps médian** pour chaque sorte de mot, et ton **effet Stroop** : combien de millisecondes de plus tu mets quand le mot contredit l'encre. Ta dernière mesure reste affichée dans la partie explicative, avec tes erreurs.

Le micro ajoute un délai, à peu près le même pour chaque mot : les temps sont plus longs qu'en laboratoire, mais l'écart entre les trois sortes reste parlant.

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

## Thème clair ou sombre

Le jeu suit le thème du téléphone ou de l'ordinateur. En thème sombre, l'écran du jeu passe aussi en sombre, et les couleurs foncées (noir, marron, bleu) prennent un contour clair pour rester visibles.

## Fichiers

- `index.html` : le jeu complet (HTML, CSS et JavaScript), sans rien à installer.
- `README.md` : ce fichier.
