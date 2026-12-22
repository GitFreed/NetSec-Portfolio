# 📺 LAB : Streaming Multimédia avec Plex en Conteneur LXC

```txt
 _______  _        _______          
(  ____ )( \      (  ____ \|\     /|
| (    )|| (      | (    \/( \   / )
| (____)|| |      | (__     \ (_) / 
|  _____)| |      |  __)     ) _ (  
| (      | |      | (       / ( ) \ 
| )      | (____/\| (____/\( /   \ )
|/       (_______/(_______/|/     \|
```

![Type](https://img.shields.io/badge/Environnement-Conteneur%20LXC-FFA500?style=flat-square&logo=linux&logoColor=white)
![OS](https://img.shields.io/badge/OS-Debian%2013%20Trixie-A81D33?style=flat-square&logo=debian&logoColor=white)
![Service](https://img.shields.io/badge/Service-Plex%20Media%20Server-E5A00D?style=flat-square&logo=plex&logoColor=white)
![Role](https://img.shields.io/badge/Rôle-Streaming%20Multimédia-005085?style=flat-square)
![Network](https://img.shields.io/badge/Réseau-DMZ-purple?style=flat-square&logo=web&logoColor=white)

**Rôle :** Administrateur d'Infrastructures Sécurisées

**Mission :** Concevoir et déployer un service de streaming multimédia performant et isolé en DMZ, en exploitant le stockage de masse de l'hyperviseur via un montage direct (Bind Mount) et en sécurisant l'accès par une micro-segmentation réseau via pfSense. Le déploiement inclut l'accélération matérielle (Intel QSV) pour le transcodage vidéo, un serveur de fichiers Samba dédié pour l'alimentation en contenu, et un dimensionnement mesuré pour le partage à distance.

---

## L'intérêt technique 🎯

1. **Performance (Bind Mount) :** Le conteneur accède directement au système de fichiers de l'hôte, sans disque virtuel intermédiaire (`.qcow2`). Les performances d'écriture/lecture sont natives et l'espace disque n'est pas partitionné rigidement.
2. **Sécurité (Isolation et Moindre Privilège) :** Conteneur LXC **non privilégié** (Unprivileged) — en cas de compromission de Plex, l'attaquant ne peut pas obtenir les droits `root` sur l'hyperviseur. Le Bind Mount est configuré en **lecture seule** (`ro=1`).
3. **Ingénierie Réseau :** Le service est placé en DMZ (`10.0.0.0/24`). L'accès aux flux vidéo nécessite la traversée du routeur pfSense, imposant une maîtrise du routage inter-VLANs et du NAT (port TCP 32400).
4. **Accélération Matérielle :** Passage du GPU intégré (Intel QSV) au conteneur via device mapping, en respectant le moindre privilège (mapping GID granulaire, pas de mode privilégié).
5. **Capacity Planning :** Dimensionnement basé sur des mesures réelles (`intel_gpu_top`, tableau de bord Plex) plutôt que sur des estimations — limites de flux, choix du codec de sortie, bande passante.

---

## 🛠️ Architecture du Lab

- **Hôte :** Proxmox VE 9.3 — noyau 7.0 (`192.168.1.240`)
  - CPU : Intel Core i7-8700T — iGPU **UHD 630** (Coffee Lake, Gen9) pour QSV
- **Stockage :** WD Red Plus 6 To en boîtier USB, monté sur l'hôte (`/mnt/pve/HDD-plex`)
  - Le HDD interne 2 To (`/mnt/pve/HDD-data`) est réservé aux [sauvegardes](./Homelab_Proxmox.md) : la panne d'un disque n'emporte pas à la fois les médias et les archives
- **Nœud Applicatif :** LXC `1010` (`plex-srv`) — Debian 13 — Unprivileged
  - IP : `10.0.0.10` (Zone DMZ, sur `vmbr2`)
  - CPU : 4 vCPU | RAM : 4 Go | Swap : 2 Go | Disque : 16 Go
- **Port Applicatif :** TCP 32400
- **Passerelle :** pfSense `10.0.0.1`
- **Accès Internet :** fibre ~950 Mbps en upload

---

> 📚 Documentation : <https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions/>

---

## 1️⃣ Préparation de l'Hôte (Proxmox)

Avant de déployer le conteneur, préparer le stockage et les permissions sur l'hyperviseur.

```bash
# Mise à jour de sécurité
# ⚠️ Sur Proxmox : toujours full-upgrade, jamais "apt upgrade" (paquets PVE incohérents)
apt update && apt full-upgrade

# Création de l'arborescence de stockage (scraping TMDB/TheTVDB)
mkdir -p /mnt/pve/HDD-plex/Medias/Films
mkdir -p /mnt/pve/HDD-plex/Medias/Series

# Permissions pour le conteneur non privilégié
# UID 0 du LXC = UID 100000 sur l'hôte
chown -R 100000:100000 /mnt/pve/HDD-plex/Medias
```

---

## 2️⃣ Création du Conteneur et Bind Mount

### Déploiement du LXC

Depuis l'interface Proxmox :

```sh
CT ID : 1010
Nom : plex-srv
Template : debian-13-standard
Unprivileged : ✅ (impératif)
Disque : 16 Go (SSD — OS + cache métadonnées + fichiers temporaires du transcodeur)
CPU : 4 vCPU | RAM : 4 Go | Swap : 2 Go
Réseau : vmbr2 | IP : 10.0.0.10/24 | Gateway : 10.0.0.1
```

> 💡 **Pourquoi 4 vCPU / 4 Go :** même avec QSV, l'audio (EAC3 → AAC) et l'incrustation des sous-titres image (PGS) passent par le CPU. 2 vCPU saturent dès 2-3 sessions de ce type.

**Ne pas démarrer le conteneur.**

Pour redimensionner un conteneur existant (à chaud) :

```bash
pct set 1010 --cores 4 --memory 4096
pct resize 1010 rootfs +8G
```

### Configuration du Bind Mount

Sur le shell de l'hôte Proxmox :

```bash
nano /etc/pve/lxc/1010.conf
```

Ajouter à la fin :

```text
mp0: /mnt/pve/HDD-plex/Medias,mp=/mnt/medias_plex,ro=1
```

> ⚠️ **Moindre Privilège :** le conteneur multimédia n'a aucun droit de modification sur le stockage de l'hyperviseur (`ro=1` = lecture seule).

Démarrer le conteneur.

---

## 3️⃣ Installation de Plex (Debian 13)

L'installation respecte les normes de sécurité Debian interdisant `apt-key` au profit du répertoire `/etc/apt/keyrings`.

```bash
# Pré-requis
apt update && apt install -y curl gnupg2

# Clé GPG Plex V2 isolée dans /etc/apt/keyrings
mkdir -p /etc/apt/keyrings
curl -L https://downloads.plex.tv/plex-keys/PlexSign.v2.key \
  | gpg --yes --dearmor -o /etc/apt/keyrings/plexmediaserver.v2.gpg

# Dépôt avec directive signed-by
echo "deb [signed-by=/etc/apt/keyrings/plexmediaserver.v2.gpg] https://repo.plex.tv/deb/ public main" \
  > /etc/apt/sources.list.d/plex.list

# Installation
apt update && apt install -y plexmediaserver

# Vérification
systemctl status plexmediaserver

# Fuseau horaire aligné sur l'hôte (cohérence des logs)
timedatectl set-timezone Europe/Paris
```

![system](/images/2026-03-08-01-29-50.png)

---

## 4️⃣ Ingénierie Réseau — Accès à la DMZ

Plex est isolé en DMZ (`10.0.0.0/24`), derrière pfSense. Proxmox ne fait plus aucun NAT : chaque accès passe par pfSense, qui filtre et journalise en un seul point.

```txt
[Internet]    ──► Box FAI (TCP 32400) ──► pfSense (192.168.1.251) ──► Plex (10.0.0.10)
[Client LAN]  ──► plex.home ──► Nginx (192.168.1.244) ──► pfSense ──► Plex
[Appli TV/PC] ──► 192.168.1.251:32400 ──► pfSense ──► Plex
```

### Port Forwarding sur pfSense

Firewall > NAT > Port Forward :

| Paramètre | Valeur |
| --- | --- |
| Interface | WAN |
| Protocol | TCP |
| Destination | WAN address |
| Destination Port | 32400 |
| Redirect target IP | 10.0.0.10 |
| Redirect target port | 32400 |

pfSense génère automatiquement la règle de pare-feu associée. Côté box, une redirection TCP 32400 pointe vers `192.168.1.251`.

### Accès depuis le LAN

La box ne permet pas d'ajouter de route statique vers la DMZ. Deux chemins évitent d'en configurer une sur chaque appareil :

- **Navigateur :** `http://plex.home`, servi par le reverse proxy [Nginx](./Homelab_Nginx.md), qui possède la route vers `10.0.0.0/24`
- **Applications (TV, mobile) :** port 32400 de pfSense (`192.168.1.251`), la redirection étant aussi joignable depuis le LAN (voir *URL personnalisée* plus bas)

```bash
# Vérifier chaque chemin (réponse attendue : 200). -k : le certificat ne correspond pas à une IP
curl -sk -o /dev/null -w '%{http_code}\n' https://192.168.1.251:32400/identity
curl -s  -o /dev/null -w '%{http_code}\n' http://plex.home/identity
```

> 💡 **Évolution :** Proxmox relayait à l'origine le port 32400 vers pfSense avec des règles `iptables` (DNAT + MASQUERADE). Ce double NAT masquait l'adresse des clients et plaçait une règle réseau hors du pare-feu. Il a été supprimé au profit de Nginx et de pfSense.

---

## 5️⃣ Initialisation et Sécurité Plex

### Rattachement au compte (Claim)

Plex bloque l'accès si l'administrateur ne provient pas du même sous-réseau (protection anti-usurpation).

1. Démarrer une VM située dans le réseau DMZ (`10.0.0.0/24`)
2. Ouvrir `http://10.0.0.10:32400/web` depuis cette VM
3. Se connecter avec son compte Plex et cliquer **"Réclamer le serveur" (Claim Server)**
4. Configurer les bibliothèques : `/mnt/medias_plex/Films` et `/mnt/medias_plex/Series`

L'accès définitif depuis le LAN : `http://plex.home`.

![plex](/images/2026-03-08-02-08-01.png)

### URL personnalisée (clients du LAN)

Dans Paramètres > Réseau > **URL personnalisée du serveur** :

```sh
https://192-168-1-251.<ID_SERVEUR>.plex.direct:32400
```

Plex publie cette adresse à ses applications, en plus de son adresse en DMZ. Les appareils du LAN sans route vers `10.0.0.0/24` joignent ainsi le serveur en direct, sans passer par le relais Plex Cloud.

> ⚠️ Ne pas saisir l'adresse IP seule : le certificat de Plex est émis pour `*.<ID_SERVEUR>.plex.direct`, une application qui le vérifie refuserait la connexion. L'identifiant se lit dans le certificat présenté sur le port 32400.

> 💡 Ce nom se résout vers une IP privée, ce qu'une protection *anti-rebinding* bloque. Dans [Unbound](./Homelab_Unbound.md), l'autoriser avec `private-domain: "plex.direct"`.

### Réseaux LAN (indispensable derrière un proxy)

Plex est dans un autre sous-réseau que ses clients et ne voit pas toujours leur IP réelle : le trafic arrive depuis Nginx (`192.168.1.244`), ou depuis la Bbox (`192.168.1.254`) en cas de NAT loopback via l'URL publique. Sans déclaration, ces clients sont classés **« Distant »** et subissent les limites de qualité Internet (transcodages inutiles).

Dans Paramètres > Réseau > **Réseaux LAN** :

```sh
192.168.1.0/24,10.0.0.0/24
```

> ⚠️ **Sécurité :** ne jamais ajouter `192.168.1.0/24` dans « Liste des adresses IP autorisées sans authentification ». Tout le trafic réécrit par la Bbox (loopback) serait alors considéré comme fiable sans mot de passe.

---

## 6️⃣ Accélération Matérielle — Intel QSV (GPU Passthrough)

> Prérequis : **Plex Pass** (le transcodage matériel n'est pas disponible sans).

### Identification du périphérique (Proxmox)

```bash
ls -l /dev/dri
# renderD128 doit apparaître — c'est l'interface de rendu matériel (226:128)

stat -c '%g %G' /dev/dri/renderD128
# Noter le GID du groupe render (ici : 993)
```

### Montage dans le conteneur LXC

```bash
nano /etc/pve/lxc/1010.conf
```

Ajouter :

```text
# Accès au GPU de rendu (moindre privilège — pas de mode privilégié)
lxc.cgroup2.devices.allow: c 226:128 rwm
lxc.mount.entry: /dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file
```

### Mapping GID (Conteneur non privilégié)

Le GID du groupe `render` sur l'hôte doit être mappé dans le conteneur :

```bash
# Sur Proxmox : autoriser le mappage du GID render
echo "root:993:1" >> /etc/subgid

# Dans la config LXC : mapper le GID
nano /etc/pve/lxc/1010.conf
```

```text
# Mappage UID standard
lxc.idmap: u 0 100000 65536
# Mappage GID avec "trou" pour le groupe render (993)
lxc.idmap: g 0 100000 992
lxc.idmap: g 992 993 1
lxc.idmap: g 993 100993 64543
```

### Activation dans Plex

```bash
# Dans le conteneur : ajouter plex aux groupes GPU
usermod -aG video,render plex
systemctl restart plexmediaserver
```

Dans l'interface web Plex : **Paramètres > Transcodeur > "Utiliser l'accélération matérielle quand disponible"** ✅

### Vérification

```bash
# Le conteneur voit-il le GPU ?
pct exec 1010 -- ls -l /dev/dri/
# → crw-rw---- 1 nobody render 226, 128 ... renderD128
# "nobody" est normal (root de l'hôte non mappé = isolation) ; l'accès passe par le groupe render

# Charge GPU en temps réel (sur l'hôte)
apt install -y intel-gpu-tools
intel_gpu_top
```

Test fonctionnel : lancer une lecture dans le navigateur en forçant **Qualité > 720p – 2 Mbps**. Le tableau de bord Plex doit afficher **« Transcodage (hw) »** sur la ligne Vidéo, et le processus `Plex Transcoder` doit apparaître dans `intel_gpu_top`.

> 💡 Une lecture en **« Flux en direct »** ou **« Lecture directe »** ne sollicite pas le GPU (0 %) : le client lit le HEVC nativement. Ce n'est pas un échec de QSV.

![intel-gpu-top](/images/2026-12-04-19-30-30.png)

---

## 7️⃣ Serveur de Fichiers Samba (Alimentation en contenu)

Pour alimenter les bibliothèques Plex depuis un poste Windows, un conteneur Samba dédié monte le même stockage en lecture/écriture.

### Création du LXC Samba

```sh
CT ID : 102
Nom : samba-srv | Unprivileged : ✅
Template : debian-13-standard
CPU : 1 vCPU | RAM : 512 Mo | Disque : 8 Go
Réseau : vmbr0 | IP : 192.168.1.242/24 | Gateway : 192.168.1.254
```

### Bind Mount en lecture/écriture

```bash
nano /etc/pve/lxc/102.conf
```

```text
mp0: /mnt/pve/HDD-plex/Medias,mp=/mnt/medias_share
```

> ⚠️ **Pas de `ro=1`** ici — ce conteneur doit pouvoir écrire pour ajouter du contenu. L'accès en écriture est limité au partage SMB authentifié.

### Installation et Configuration

```bash
apt update && apt install -y samba

# Créer un utilisateur dédié au partage
useradd admin
smbpasswd -a admin  # Définir un mot de passe pour l'accès SMB
```

Configuration Samba :

```bash
nano /etc/samba/smb.conf
```

```ini
[Medias]
   path = /mnt/medias_share
   writable = yes
   valid users = admin
   force user = root
```

> ⚠️ **Note sécurité :** `force user = root` permet à Samba d'écrire les fichiers avec les mêmes droits que Plex (UID 0 mappé à 100000 sur l'hôte). En contexte de production, un utilisateur dédié avec des ACL POSIX serait préférable.

```bash
systemctl restart smbd
```

### Connexion depuis Windows

1. Explorateur de fichiers → barre d'adresse : `\\192.168.1.242`
2. Saisir `admin` et le mot de passe SMB
3. Clic droit sur **Medias** → **Connecter un lecteur réseau** (ex: `Z:`)

![lecteur](/images/2026-03-08-15-55-51.png)

---

## 8️⃣ Optimisation du Transcodage et Partage à Distance

### Paramètres du transcodeur

Paramètres > Transcodeur :

| Paramètre | Valeur | Justification |
| --- | --- | --- |
| Accélération matérielle | ✅ | Décodage via QSV |
| Encodage vidéo accéléré par matériel | ✅ | Encodage via QSV |
| Activer l'encodage vidéo HEVC | **Jamais** | Sur UHD 630 (Gen9), l'encodage HEVC sollicite fortement le moteur Render/3D |
| Mappage tonal HDR | ✅ (hable) | Sources HDR uniquement |
| Transcodages simultanés sur GPU | **8** | Évite qu'un flux de trop dégrade toutes les sessions |
| Transcodages simultanés sur processeur | **1** | Un transcodage logiciel HEVC 1080p occupe déjà les 4 vCPU |
| Transcodages en arrière-plan | 1 | Optimiseur et téléchargements ne concurrencent pas la lecture |

### Mesures réelles (source 1080p HEVC → 720p, `intel_gpu_top`)

| Codec de sortie | Render/3D | Video | Conclusion |
| --- | --- | --- | --- |
| HEVC | ~46 % (pic de démarrage) | ~17 % | ~3-5 transcodages max |
| **H.264** | **~2 %** (régime établi) | ~2 % | Large marge — limite fixée à 8 par prudence |

> ⚠️ La mesure en régime établi sous-estime la charge : Plex transcode plus vite que le temps réel au démarrage, puis se bride une fois le tampon rempli. La vraie limite apparaît quand plusieurs sessions démarrent ou avancent dans la vidéo en même temps — d'où la marge.

### Accès à distance (amis)

Paramètres > Accès à distance :

| Paramètre | Valeur | Justification |
| --- | --- | --- |
| Vitesse de téléversement par internet | 600 Mbps | ~950 Mbps disponibles, réserve pour le seed qBittorrent, le VPN et l'usage courant |
| Limiter le débit du flux distant | 20 Mbit/s (1080p) | Le x265 1080p passe en direct ; seuls les remux sont transcodés |

Paramètres > Réseau (avancé) > **Flux distants autorisés par utilisateur** : **2**
(réglage global, s'applique aussi au propriétaire hors du LAN)

### Capacité estimée

| Scénario (bibliothèque 1080p x265 + AC3/EAC3) | Flux simultanés | Goulot |
| --- | --- | --- |
| Direct Play (client compatible HEVC) | 10+ | HDD USB (accès concurrents, seed qBittorrent sur le même disque) |
| Transcodage QSV (sortie H.264) | jusqu'à 8 (limite configurée) | Moteur Video partagé (décodage HEVC) |
| Transcodage logiciel | 1 | CPU |

### Bonnes pratiques constatées

- **Sous-titres :** privilégier les pistes **SRT** (texte, affichées par le client). Les **PGS** (image) forcent souvent une incrustation, donc un transcodage vidéo et de la latence au changement de piste.
- **Latence au changement de piste audio/sous-titres :** 2 à 5 s est normal (Plex relance la session). Le disque a été écarté comme cause : `Start_Stop_Count` et `Load_Cycle_Count` faibles (`smartctl -d sat -A /dev/sdb`, `-d sat` obligatoire derrière le boîtier USB).
- **Comptes :** un compte Plex par ami (partage de bibliothèque, pas de mot de passe partagé), révocable individuellement dans Paramètres > Gestion des utilisateurs.

---

## 📦 Maintenance : Mise à jour du dépôt Plex

Suite à la refonte de l'infrastructure de distribution Plex, migration vers le nouveau dépôt :

```bash
# Script officiel de migration
curl -LsSf https://repo.plex.tv/scripts/setupRepo.sh | sudo bash

# Vérifier la communication avec le nouveau dépôt
apt update
```

### Après une mise à jour du noyau Proxmox

Le pilote `i915` de l'iGPU fait partie du noyau : QSV est à revalider après chaque changement de noyau (validé sous `7.0.14-32-pve`, PVE 9.3.1).

```bash
uname -r                                   # noyau actif
ls -l /dev/dri/                            # renderD128 présent (226:128)
stat -c '%g %G' /dev/dri/renderD128        # GID toujours 993 (sinon adapter /etc/subgid + lxc.idmap)
pct exec 1010 -- ls -l /dev/dri/           # GPU visible dans le conteneur
```

Puis refaire le test fonctionnel 720p (cf. section 6). En cas de régression, revenir à l'ancien noyau :

```bash
proxmox-boot-tool kernel list
proxmox-boot-tool kernel pin <version-précédente>-pve
reboot
```

---

## 📋 Résumé

- **Service :** Plex Media Server sur LXC `1010` Debian 13 (Unprivileged) — 4 vCPU / 4 Go / 16 Go
- **Réseau :** DMZ `10.0.0.10:32400`, NAT et filtrage par pfSense, accès LAN par Nginx, réseaux LAN déclarés
- **Stockage :** Bind Mount lecture seule vers HDD-plex 6 To (USB)
- **GPU :** Intel QSV (UHD 630) via device mapping granulaire, sortie H.264, 8 transcodages GPU max
- **Partage :** 2 flux distants par utilisateur, 20 Mbit/s par flux, 600 Mbps d'upload alloués
- **Accès contenu :** Samba sur LXC dédié `192.168.1.242` (vmbr0)
- **Sécurité :** conteneur non privilégié, Bind Mount ro, isolation DMZ, NAT filtrant, aucune IP exemptée d'authentification

---

## 📚 Références

- Plex Support : <https://support.plex.tv/>
- Dépôt Debian : <https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions/>
- Limites de bande passante et de transcodage : <https://support.plex.tv/articles/227715247-server-settings-bandwidth-and-transcoding-limits/>
- Proxmox LXC Bind Mounts : <https://pve.proxmox.com/wiki/Linux_Container#pct_mount_points>

---

![Dashboardplex](/images/2026-06-08-00-42-41.png)
