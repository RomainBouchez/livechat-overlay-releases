# 🎮 LiveChat Overlay

Les mèmes que tes potes envoient sur Discord s'affichent **directement sur ton écran**, par-dessus ton jeu. Pas d'OBS, pas de stream : une petite appli Windows et c'est parti.

> ⏱️ Compte environ **2 minutes**. L'installeur pèse 1,5 Mo.

---

## ⚡ Démarrage rapide

| # | Ce que tu fais | Où |
| :-: | :-- | :-- |
| 1 | **Télécharge et installe** l'appli | [⬇️ Télécharger l'installeur](https://github.com/RomainBouchez/livechat-overlay-releases/releases/download/v0.1.1/LiveChat.Overlay_0.1.1_x64-setup.exe) |
| 2 | **Crée ton lien d'overlay** | Sur Discord : `/gérer-mes-overlays` |
| 3 | **Colle le lien** dans l'appli | Fenêtre *LiveChat Overlay* → **Enregistrer & Activer** |
| 4 | **Passe ton jeu en « Plein écran fenêtré »** | Réglages vidéo du jeu |

Détails de chaque étape juste en dessous 👇

---

## ✅ Ce qu'il te faut

- Un PC **Windows 10 ou 11** (64 bits).
- Être membre de notre **serveur Discord** (le bot LiveChat y est déjà installé).
- Pour jouer avec : un jeu en **Plein écran fenêtré** (voir [Jeux](#-et-dans-les-jeux-)).

---

## 1️⃣ Installer l'appli

1. Télécharge [`LiveChat.Overlay_0.1.1_x64-setup.exe`](https://github.com/RomainBouchez/livechat-overlay-releases/releases/download/v0.1.1/LiveChat.Overlay_0.1.1_x64-setup.exe).
2. Double-clique dessus et suis l'installation.

> ⚠️ **Windows affiche « Windows a protégé votre ordinateur » ?** C'est normal : l'installeur n'est pas signé numériquement.
> Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## 2️⃣ Récupérer ton lien d'overlay

Ton lien, c'est ce qui relie l'appli à ton compte. Tu le crées une seule fois, depuis Discord :

1. Dans notre serveur, tape **`/gérer-mes-overlays`**.
2. Dans le champ `choix`, sélectionne **➕ Créer un nouvel overlay**.
3. Saisis un **pseudo** (3 caractères minimum). Seuls les lettres, chiffres et `_` sont gardés, et tout passe en minuscules : `Jean-Michel` devient `jeanmichel`. C'est ce nom que tes potes choisiront pour t'envoyer des mèmes.
4. Le bot te répond avec ton lien, dans un message **visible par toi seul** :
   `https://live-chat.romainbouchez.fr/v2/overlay.html?token=…`
   Copie-le en entier.

> 🔒 **Garde ce lien privé** : c'est ta clé personnelle, ne le partage à personne. S'il fuite, retape `/gérer-mes-overlays`, choisis ton overlay (🎥) et clique sur **🔄 Régénérer le lien**.
>
> 🔁 Tu as perdu ton lien ? Même commande, choisis ton overlay existant : le bot te le réaffiche.

## 3️⃣ Brancher l'appli

1. Lance **LiveChat Overlay** (menu Démarrer). Au premier lancement, la fenêtre de configuration s'ouvre toute seule.
2. Colle ton lien dans **URL de ton overlay LiveChat**.
3. Choisis ton **écran d'affichage** si tu en as plusieurs.
4. Clique sur **Enregistrer & Activer**.

Le badge en haut à droite passe sur **Actif**. Tu peux fermer la fenêtre : l'appli reste active près de l'horloge Windows (voir [Au quotidien](#-au-quotidien)).

## 4️⃣ Tester

Dans Discord, envoie-toi un mème :

```text
/livechat lancer-url   cible: ton-pseudo   url: <lien d'un GIF ou d'une vidéo>
```

Il doit apparaître sur ton écran. 🎉

> 💡 Ton pseudo n'apparaît pas dans la liste `cible` ? L'appli doit tourner avec ton lien enregistré (badge **Actif**). Voir [Problèmes fréquents](#-problèmes-fréquents).

---

## 📨 Envoyer des mèmes à tes potes

Tu peux aussi envoyer des mèmes sur l'écran des potes qui ont l'appli lancée.

| Commande | Ce qu'elle fait |
| :-- | :-- |
| `/livechat lancer-url` | Envoie un **lien** : Giphy, Tenor, TikTok, YouTube, Instagram Reels, X / Twitter, lien Discord |
| `/livechat lancer-fichier` | Envoie un **fichier** : mp4, webm, mkv, mov, mp3, wav, ogg, jpg, jpeg, png, gif, webp |
| `/livechat passer-au-suivant` | Passe au mème suivant de la file |
| `/livechat stop-et-vider` | Arrête le mème en cours et vide la file |
| `/liste-des-plateformes` | Affiche les plateformes acceptées |

**Options pratiques** sur `lancer-url` et `lancer-fichier` :

- `cible` : le pseudo de la personne visée, ou **📌 Envoyer à tous les streameurs connectés** (proposé quand au moins deux personnes sont connectées).
- `texte` : ajoute un texte style mème sous le média.
- `fullscreen` : affiche le mème sur tout l'écran (16:9).
- `anonyme` : cache ton pseudo et ta photo de profil.

---

## 🖱️ Au quotidien

L'appli vit dans la **zone de notification**, près de l'horloge (clique sur `^` si tu ne vois pas l'icône).

- **Clic gauche** sur l'icône : ouvre la fenêtre de configuration.
- **Clic droit** : menu rapide (paramètres, taille de l'affichage, bordure, pause, son coupé, recharger, quitter).
- **Fermer la fenêtre ne ferme pas l'appli** : pour la quitter pour de vrai, utilise **Quitter** (dans la fenêtre ou dans le menu de l'icône).

**Raccourcis clavier**, utilisables même en plein jeu :

| Raccourci | Action |
| :-: | :-- |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> | Couper / remettre le son |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> | Pause : masque l'overlay et coupe le son |

**Dans la fenêtre de configuration**, sous **Options avancées**, tu peux aussi régler le **volume**, cocher *Lancer automatiquement au démarrage de Windows* (recommandé : tu n'y penses plus), et cliquer sur **Recharger** si l'overlay se comporte bizarrement.

---

## 🎯 Choisir où les mèmes s'affichent

Par défaut, les mèmes occupent **tout l'écran**. Pour les cantonner à un coin, ouvre **Options avancées** dans la fenêtre de configuration :

- **🎯 Modifier la taille** : un cadre apparaît à l'écran. Glisse-le pour le déplacer, tire sur ses bords pour le redimensionner, puis clique sur **✅ Valider cette zone**. Le bouton **📐 Ratio 16:9** cale le cadre au bon format.
- **Revenir à tout l'écran** : rouvre le cadre et clique sur **🖥️ Plein écran**.
- **👁️ Bordure** : affiche un contour pour voir où se trouve la zone.

---

## 🕹️ Et dans les jeux ?

L'overlay s'affiche par-dessus les jeux en **Plein écran fenêtré** (aussi appelé *Borderless*, *Fenêtré sans bordure*) ou en fenêtré.

**Il ne s'affichera pas en « Plein écran » exclusif** : le jeu prend alors la main sur l'écran et rien ne peut s'afficher par-dessus. Change simplement le mode d'affichage dans les options vidéo du jeu.

L'overlay est transparent et laisse passer tous les clics : il ne vole pas le focus et ne gêne pas ta souris.

---

## 🛠️ Problèmes fréquents

| Symptôme | Quoi faire |
| :-- | :-- |
| **Je ne vois aucun mème** | Vérifie que le badge est sur **Actif** (pas *Non configuré* ni *En pause*). En pause ? <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>. Puis essaie **Recharger**. |
| **Rien par-dessus mon jeu** | Passe le jeu en **Plein écran fenêtré** (voir plus haut). |
| **Mon pseudo n'est pas dans la liste `cible`** | L'appli doit tourner avec ton lien enregistré. Clique sur **Recharger**. Vérifie que tu as copié le lien en entier, avec le `?token=…` à la fin. |
| **Pas de son** | Regarde le bouton 🔊 / 🔇 et le curseur de volume, ou appuie sur <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>. |
| **Les mèmes sont sur le mauvais écran** | Change l'**Écran d'affichage** (Options avancées), puis **Enregistrer & Activer**. |
| **Le fond n'est pas transparent** | Coche **Forcer le fond transparent** (Options avancées, activé par défaut), puis **Enregistrer & Activer**. |
| **« Vous n'avez pas le rôle requis »** sur Discord | Demande à Romain de te donner le rôle nécessaire. |
| **« Le pseudo … est déjà utilisé »** | Choisis-en un autre : un pseudo est unique sur le serveur. |
| **J'ai perdu ou fait fuiter mon lien** | `/gérer-mes-overlays` → ton overlay → **🔄 Régénérer le lien**, puis colle le nouveau dans l'appli. |

Toujours bloqué ? Envoie un message à Romain avec une capture de la fenêtre de configuration.

---

## 🔄 Mettre à jour / désinstaller

- **Mise à jour** : quand une nouvelle version est publiée, un bandeau **Nouvelle version disponible** apparaît dans la fenêtre de configuration, avec un bouton **Télécharger**. Tu peux aussi reprendre l'installeur depuis [cette page](https://github.com/RomainBouchez/livechat-overlay-releases/releases/latest) et le relancer.
- **Désinstaller** : *Paramètres Windows → Applications → LiveChat Overlay → Désinstaller*.
