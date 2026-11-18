# Server

Play the modpack with friends on your own server. Every player installs the modpack as usual ([[Installation]]); the server only needs the few mods below.

## What you need

- **Java 25** on the machine that runs the server.
- **Memory**: 4 GB for the server is a good start, 6 to 8 GB for 5 players or more.
- **Minecraft 26.3** with **Fabric Loader 0.20.1**.

## 1. Make a Fabric server

1. Download the Fabric server launcher from [fabricmc.net/use/server](https://fabricmc.net/use/server/): Minecraft **26.3**, Loader **0.20.1**.
2. Put the jar in an empty folder, for example `one-health-bar-server/`.
3. Start it once (see step 3). It creates the folders and stops on the EULA.

## 2. Put the mods in `mods/`

Only these mods go on the server, all for Fabric 26.3:

| Mod | Why |
|---|---|
| One Health Bar - Ultra Hardcore | The mod itself |
| Fabric API | Needed by the mod |
| GeckoLib | Needed by the mod |
| Simple Voice Chat | Proximity voice chat |
| Lithium | Performance |
| FerriteCore | Memory |

Easiest way to get the exact same versions as the modpack: in the CurseForge app, open the modpack profile, "..." then "Open Folder", go to `mods/` and copy these 6 files into the server's `mods/` folder. Do not copy the other mods (shaders, Sodium, Iris...): they are client only and can stop the server from starting.

## 3. Start the server

Create a start file next to the jar:

- Windows, `start.bat`:
  ```
  java -Xms4G -Xmx8G -jar fabric-server-launch.jar nogui
  pause
  ```
- Linux, `start.sh`:
  ```
  #!/bin/sh
  exec java -Xms4G -Xmx8G -jar fabric-server-launch.jar nogui
  ```

(Use the name of the jar you downloaded.) First launch: open `eula.txt`, set `eula=true`, start again.

## 4. Let your friends in

- **Whitelist**: 26.3 servers start with the whitelist on (`white-list=true`). In the server console, `whitelist add <name>` for each player, or `whitelist off`.
- **Operator**: `op <your name>` in the console, to use the run commands ([[Commands]]).
- **Ports**: open **25565 TCP** (Minecraft) and **24454 UDP** (Simple Voice Chat) on your router or at your host. Without the UDP port, the game works but voice chat does not.
- **Joining**: each player launches the modpack, Multiplayer, Add Server, and types the server's address.

## 5. Playing

- The run starts in the class corridor. The tutorial can be skipped with `/run tuto passer`, the run started without waiting for the bell with `/run depart`.
- The run is saved in the `sharedhearts` folder of the world (`world/sharedhearts`). Keep it with the world when you back up or move the server.
- More players works, but the mod was mostly tested with 3: with 5 or more, some on-screen elements may be tighter.

## Without a server

For a quick session, one player can host: create a world, Esc, "Open to LAN". It only works on the same network, unless you add a mod that opens the world to the internet.

---

## Français

Jouer au modpack entre amis sur votre propre serveur. Chaque joueur installe le modpack normalement ([[Installation]]) ; le serveur n'a besoin que de quelques mods.

**Il faut** : Java 25 sur la machine du serveur ; 4 Go de mémoire pour le serveur, 6 à 8 Go à partir de 5 joueurs ; Minecraft 26.3 avec Fabric Loader 0.20.1.

**1. Le serveur Fabric** : télécharger le lanceur serveur sur [fabricmc.net/use/server](https://fabricmc.net/use/server/) (Minecraft 26.3, Loader 0.20.1), le mettre dans un dossier vide, le lancer une fois.

**2. Les mods dans `mods/`** : seulement One Health Bar - Ultra Hardcore, Fabric API, GeckoLib, Simple Voice Chat, Lithium et FerriteCore. Le plus simple pour avoir les mêmes versions que le modpack : dans l'appli CurseForge, profil du modpack, « ... » puis « Open Folder », dossier `mods/`, et copier ces 6 fichiers dans le `mods/` du serveur. Ne pas copier les autres (shaders, Sodium, Iris...) : ils sont pour le client seulement et peuvent empêcher le serveur de démarrer.

**3. Lancer** : un fichier `start.bat` (Windows) avec `java -Xms4G -Xmx8G -jar fabric-server-launch.jar nogui` puis `pause`, ou `start.sh` (Linux) avec la même commande. Au premier lancement, mettre `eula=true` dans `eula.txt` et relancer.

**4. Faire entrer les amis** :
- Liste blanche active par défaut en 26.3 : `whitelist add <pseudo>` dans la console pour chacun, ou `whitelist off`.
- `op <ton pseudo>` dans la console pour les commandes de run ([[Commands]]).
- Ouvrir les ports **25565 TCP** (Minecraft) et **24454 UDP** (chat vocal) sur la box ou chez l'hébergeur. Sans le port UDP, le jeu marche mais pas le vocal.
- Chaque joueur lance le modpack, Multijoueur, Ajouter un serveur, et tape l'adresse du serveur.

**5. Jouer** : la run commence dans le couloir de la classe (`/run tuto passer` pour sauter le tutoriel, `/run depart` pour démarrer sans attendre la cloche). La run est sauvegardée dans le dossier `sharedhearts` du monde : à garder avec le monde. À plus de 3 joueurs ça marche, mais le mod a surtout été testé à 3 : à 5 ou plus, certains éléments à l'écran peuvent être plus serrés.

**Sans serveur** : un joueur ouvre son monde, Échap, « Ouvrir au réseau local ». Ça ne marche que sur le même réseau, sauf avec un mod qui ouvre le monde sur internet.
