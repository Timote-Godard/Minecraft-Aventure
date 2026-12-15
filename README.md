# ⚔️ Aventure Cosmetics - The Infrastructure Bible

This document explains the complete workings of the cosmetics system synchronized between the website and the Minecraft server.

## 🏗️ 1. The Architecture (Who Does What?)

The system relies on 5 pillars communicating in real time:

1. **Frontend (React)**: The website ([https://minecraft.timote.ovh](https://minecraft.timote.ovh)). Displays the shop and inventory. Communicates only with the Node.js Backend.
2. **Backend (Node.js - Docker)**: The API on port `5000`. It is the brain. It validates JWT tokens, manages currency, writes to MySQL, and sends commands to Crafty.
3. **Database (MySQL - Docker)**: The memory on port `3306`. Database: `minecraft_db`. User: `timote`.
4. **Controller (Crafty)**: The administration interface on port `8443`. Receives HTTP requests from the Backend to execute Minecraft commands in the live console.
5. **Minecraft Server (Fabric 1.20+)**: The game. Runs the `AventureCosmetics` mod. It listens to Crafty and reads MySQL to display illusions (Packet Spoofing).

---

## 🔄 2. The Path of an Action: "Equip a Sword" Example

In case I forget how the magic happens, here is the exact journey of a click:

1. **The Player clicks** "Equip" on the website.
2. **Node.js receives the request** on `/api/inventory/equip`.
3. **Node.js updates MySQL**: it sets `is_equipped = TRUE` for that item.
4. **Node.js contacts Crafty** via the API (using the HTTPS token). It sends plain text: `skin-update TimTeam minecraft:wooden_sword 1`.
5. **Crafty types the command** into the Minecraft console.
6. **The Java Mod intercepts the command**:
* It updates the game-side MySQL database (`aventure_cosmetics`).
* It updates the server's active memory (RAM).
* It forces a network resend of the inventory to the player.


7. **The Java Mixin (EquipmentSpoofMixin)**: Right before the inventory reaches the client, it intercepts the packet, sees a wooden sword, and attaches the `CustomModelData: 1` tag to it.
8. **The Player sees the sword catch fire** instantaneously in-game.

---

## 🔑 3. Addresses, Ports, and Credentials

* **MySQL**: `serverlocalip` (from Java). Port `3306`.
* **Node.js API**: `http://localhost:5000`
* **Crafty API**: `https://serverlocalip:8443/api/v2/servers/<SERVER_UUID>/stdin`
* **Mod MySQL User**: `timote` (Restricted access to `minecraft_db.*`)

*(Note: The exact passwords are stored locally in the `.env` file.)*

---

## 💻 4. Emergency Commands (Cheat Sheet)

### Restart the Backend (Node.js) after editing the .env:

```bash
docker compose up -d --force-recreate minecraft-aventure-backend
# or (depending on config)
docker restart minecraft-aventure-backend-1

```

### Check if the Node.js Backend is crashing (Logs):

```bash
docker logs minecraft-aventure-backend-1

```

### Manually connect to MySQL:

```bash
docker exec -it mc-mysql mysql -u root -p
# To test the mod user's permissions:
docker exec -it mc-mysql mysql -u timote -p minecraft_db

```

### Restart the GitHub Runner (if it crashes on reboot):

```bash
cd ~/actions-runner
sudo ./svc.sh start
# To check its status:
sudo ./svc.sh status

```

## 🚨 5. What to Do If It Breaks? (Troubleshooting)

* **"The sword doesn't equip, but the money is deducted"**: Crafty is not receiving the command. Check the `CRAFTY_API_URL` IP in the `.env` file and restart Docker.
* **"Access denied for user 'timote'@'172.17.0.1'"**: The Node.js backend is using an old cached password. Force-recreate the container or check the `.env` file.
* **"The sword stays on fire when I drop it"**: Normal if you are in Creative mode! In Creative, the client dictates reality to the server. Always test in Survival mode.

---
