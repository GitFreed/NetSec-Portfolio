# 🏠 LAB : Dashboard Centralisé avec Homarr

```txt
 _   _                                
| | | | ___  _ __ ___   __ _ _ __ _ __ 
| |_| |/ _ \| '_ ` _ \ / _` | '__| '__|
|  _  | (_) | | | | | | (_| | |  | |   
|_| |_|\___/|_| |_| |_|\__,_|_|  |_|   
```

![Type](https://img.shields.io/badge/Environnement-Docker%20%26%20LXC-2496ED?style=flat-square&logo=docker&logoColor=white)
![OS](https://img.shields.io/badge/OS-Debian%2013%20Trixie-A81D33?style=flat-square&logo=debian&logoColor=white)
![Service](https://img.shields.io/badge/Service-Homarr%20v2-F5A97F?style=flat-square)
![Role](https://img.shields.io/badge/Rôle-Dashboard%20%26%20Monitoring-005085?style=flat-square)
![Network](https://img.shields.io/badge/Réseau-LAN-purple?style=flat-square&logo=web&logoColor=white)

**Rôle :** Administrateur d'Infrastructures Sécurisées / DevOps

**Mission :** Déployer Homarr, un dashboard centralisé permettant de piloter l'ensemble de l'infrastructure depuis une interface web unique. Homarr agrège les données des services critiques via leurs API (Proxmox, Plex, AdGuard Home, Docker) et fournit une vue temps réel de l'état de santé du lab : charge CPU/RAM de l'hyperviseur, conteneurs actifs, requêtes DNS bloquées, flux multimédia en cours. L'objectif est de remplacer la navigation entre de multiples interfaces d'administration par un point d'entrée unique et personnalisé.

> - [GitHub Homarr](https://github.com/homarr-labs/homarr)
> - [Documentation Officielle](https://homarr.dev/docs/getting-started/introduction)

---

## L'intérêt technique 🎯

1. **Centralisation (Single Pane of Glass) :** Agréger la supervision de services hétérogènes (hyperviseur, pare-feu, DNS, multimédia, conteneurs) dans une seule interface, éliminant la navigation entre 6+ interfaces d'administration différentes.
2. **Intégrations API (REST) :** Configurer des connexions authentifiées vers les API de chaque service (API Tokens Proxmox, Plex Token, clés AdGuard) — compétence directement transposable en environnement professionnel (ITSM, NOC).
3. **DevOps (Docker Compose) :** Déploiement déclaratif avec persistance des données dans un dossier dédié, mise à jour sans perte de configuration, et gestion du cycle de vie des conteneurs.
4. **Personnalisation :** Thème Catppuccin Macchiato cohérent avec l'ensemble de l'écosystème, DNS rewrites AdGuard pour un accès via URL propre (`homarr.home`).

---

## 🛠️ Architecture du Lab

- **Environnement :** Conteneur LXC Debian 13 (Trixie) sur Proxmox VE — Non privilégié (Unprivileged), CT ID 103
- **IP :** `192.168.1.243/24` (Zone LAN, sur `vmbr0`), route statique vers la DMZ via pfSense
- **Ressources :** 2 vCPU, 1 Go RAM, 8 Go disque
- **Hébergement :** Docker Compose (Homarr + proxy du socket Docker)
- **Port d'écoute :** `7575` TCP, réservé au reverse proxy
- **Accès :** `http://homarr.home` (réécriture DNS AdGuard → [Nginx](./Homelab_Nginx.md) → Homarr)
- **Intégrations configurées :**

| Service | Protocole | Authentification |
| --- | --- | --- |
| Proxmox VE | API REST (HTTPS) | API Token (`homarr@pve!homarr`) |
| Plex | API REST (HTTPS) | Plex Token (PlexOnlineToken) |
| AdGuard Home | API REST (HTTP) | Identifiants AdGuard |
| Docker | API Docker (HTTP, réseau interne) | Aucune, filtrée par `docker-socket-proxy` (lecture seule) |

> 💡 **Choix d'architecture :** Homarr tournait à l'origine sur la VM Docker, en DMZ. Or un dashboard interroge les interfaces d'administration du LAN (Proxmox, AdGuard) : le garder en DMZ obligeait à laisser celle-ci joindre le réseau de confiance. Il a donc été déplacé dans le LAN, ce qui permet à pfSense de refuser tout flux initié depuis la DMZ vers le LAN.

---

## 1️⃣ Déploiement (LXC + Docker Compose)

### Création du conteneur

Depuis l'interface Proxmox :

```sh
CT ID : 103
Nom : homarr-srv
Template : debian-13-standard
Unprivileged : ✅ (impératif)
Features : nesting ✅ | keyctl ✅ (requis par Docker)
CPU : 2 vCPU | RAM : 1 Go | Swap : 512 Mo | Disque : 8 Go
Réseau : vmbr0 | IP : 192.168.1.243/24 | Gateway : 192.168.1.254 | DNS : 192.168.1.250
```

Ajouter la route vers la DMZ dans `/etc/network/interfaces`, pour joindre Plex :

```text
auto eth0
iface eth0 inet static
        address 192.168.1.243/24
        gateway 192.168.1.254
        up ip route add 10.0.0.0/24 via 192.168.1.251
```

> ⚠️ Côté pfSense, une règle doit autoriser `192.168.1.243` vers les seuls services interrogés (Plex : TCP 32400).

Installer Docker en suivant la [documentation officielle](https://docs.docker.com/engine/install/debian/).

### Fichier d'orchestration

```bash
mkdir -p /opt/homarr && cd /opt/homarr

# Clé de chiffrement des identifiants d'intégration, isolée dans un fichier protégé
(umask 077; echo "SECRET_ENCRYPTION_KEY=$(openssl rand -hex 32)" > .env)

nano docker-compose.yml
```

```yaml
services:
  homarr:
    image: ghcr.io/homarr-labs/homarr:v2.16.0   # version figée, jamais "latest"
    container_name: homarr
    restart: unless-stopped
    env_file: .env
    environment:
      - TZ=Europe/Paris
      - DOCKER_HOSTNAMES=socket-proxy
      - DOCKER_PORTS=2375
    volumes:
      - ./appdata:/appdata
    ports:
      - "192.168.1.243:7575:7575"
    security_opt: ["no-new-privileges:true"]
    networks: [front, docker-api]
    depends_on: [socket-proxy]

  socket-proxy:
    image: ghcr.io/tecnativa/docker-socket-proxy:v0.5.0
    container_name: socket-proxy
    restart: unless-stopped
    environment:
      - CONTAINERS=1   # lecture de la liste des conteneurs
      - POST=0         # aucune action possible
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    read_only: true
    tmpfs: [/run, /tmp]
    security_opt: ["no-new-privileges:true"]
    networks: [docker-api]

networks:
  front: {}
  docker-api:
    internal: true
```

> ⚠️ **Sécurité :** monter `docker.sock` en `ro` ne suffit pas. Le `ro` protège le fichier, pas l'API : un conteneur qui y accède peut toujours créer ou supprimer des conteneurs, donc devenir `root` sur la machine. Le proxy ne laisse passer que la **lecture**, sur un réseau interne sans accès extérieur.

```bash
docker compose up -d
docker compose ps
```

### Réserver le port au reverse proxy

Un port publié par Docker contourne les règles `INPUT` du pare-feu. Le filtrage se fait dans la chaîne `DOCKER-USER`, pour que seul Nginx (`192.168.1.244`) atteigne Homarr :

```ini
# /etc/systemd/system/homarr-fw.service
[Unit]
Description=Homarr : port 7575 réservé à Nginx
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdst 192.168.1.243 --ctorigdstport 7575 ! -s 192.168.1.244 -j DROP
ExecStop=/usr/sbin/iptables -D DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdst 192.168.1.243 --ctorigdstport 7575 ! -s 192.168.1.244 -j DROP

[Install]
WantedBy=multi-user.target docker.service
```

```bash
systemctl daemon-reload && systemctl enable --now homarr-fw.service
```

L'interface est accessible sur `http://homarr.home` 🎉

---

## 2️⃣ Configuration Initiale

Lors de la première connexion :

1. **Créer un compte administrateur** avec un mot de passe fort
2. **Paramètres > Apparence** → sélectionner le thème sombre (Catppuccin Macchiato)
3. Commencer à ajouter les applications et intégrations sur le tableau de bord

---

## 3️⃣ Intégrations API

### Proxmox VE

**Côté Proxmox** (prérequis) :

1. Créer un utilisateur `homarr@pve` avec le rôle `PVEAuditor` (lecture seule) sur le chemin `/`
2. Créer un API Token : **Datacenter > Permissions > API Tokens > Add** → Token ID `homarr`, **décocher** "Privilege Separation"
3. Copier le Token Secret (affiché une seule fois)

**Côté Homarr** → Intégrations > Proxmox :

| Champ | Valeur |
| --- | --- |
| URL | `https://192.168.1.240:8006` |
| Nom d'utilisateur | `homarr@pve` |
| ID du jeton | `homarr` |
| Clé API | `<TOKEN_SECRET>` |
| Domaine | `pve` |

> ⚠️ Proxmox utilise un certificat auto-signé. Homarr peut demander de télécharger le certificat CA. Le récupérer depuis Proxmox (`/etc/pve/pve-root-ca.pem`) et l'importer dans Homarr. Si l'erreur persiste, ajouter `NODE_TLS_REJECT_UNAUTHORIZED=0` dans les variables d'environnement du conteneur.

**Données remontées :** nœuds (CPU, RAM), VMs (état, ressources), LXCs (état, ressources), stockage (utilisation).

### Plex

**Récupérer le Plex Token** depuis le LXC Plex (`10.0.0.10`) :

```bash
grep -oP 'PlexOnlineToken="\K[^"]+' '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml'
```

**Côté Homarr** → Intégrations > Plex :

| Champ | Valeur |
| --- | --- |
| URL | `https://10-0-0-10.<ID_SERVEUR>.plex.direct:32400` |
| Clé API | `<PLEX_TOKEN>` |

> 💡 Quand les connexions sécurisées de Plex sont sur « Obligatoire », le nom en `plex.direct` est celui qui correspond au certificat. Un résolveur avec protection *anti-rebinding* (Unbound) refuse de le résoudre vers une IP privée : le fixer dans le compose, sous le service `homarr` :
>
> ```yaml
> extra_hosts:
>   - "10-0-0-10.<ID_SERVEUR>.plex.direct:10.0.0.10"
> ```

> ⚠️ Le token visible dans l'URL du navigateur Plex (`X-Plex-Token=...`) n'est pas toujours le bon. Utiliser la méthode `grep` sur le fichier `Preferences.xml` pour le token définitif.

**Données remontées :** sessions en cours, derniers médias ajoutés, utilisateurs actifs.

### AdGuard Home

**Côté Homarr** → Intégrations > AdGuard Home :

| Champ | Valeur |
| --- | --- |
| URL | `http://192.168.1.250` |
| Nom d'utilisateur | `<ADMIN_ADGUARD>` |
| Mot de passe | `<MOT_DE_PASSE>` |

**Données remontées :** requêtes DNS (total, bloquées), pourcentage de blocage, domaines sur liste noire.

### Docker

L'intégration Docker passe par `docker-socket-proxy`, déclaré par les variables `DOCKER_HOSTNAMES` et `DOCKER_PORTS`. Homarr liste les conteneurs de sa propre machine.

**Données remontées :** conteneurs (nom, état). Les actions (démarrer, arrêter, redémarrer) sont refusées par le proxy.

---

## 4️⃣ DNS Rewrite (Accès par URL propre)

L'accès passe par le reverse proxy [Nginx](./Homelab_Nginx.md), qui route `homarr.home:80` vers `192.168.1.243:7575`.

Dans l'interface **AdGuard Home** → **Filtres > Réécriture DNS** → Ajouter :

| Domaine | Réponse |
| --- | --- |
| `homarr.home` | `192.168.1.244` (Nginx) |

> 💡 Homarr utilise des **WebSockets** : sans les en-têtes `Upgrade` et `Connection` dans le vhost Nginx, la page s'affiche mais les widgets ne se mettent pas à jour.

---

## 🔄 Maintenance

### Mise à jour

Faire une sauvegarde du conteneur (`vzdump`), puis modifier le numéro de version dans `docker-compose.yml` :

```bash
cd /opt/homarr

# Télécharger la nouvelle version
docker compose pull

# Recréer le conteneur (les données sont dans ./appdata)
docker compose up -d

# Nettoyer les anciennes images
docker image prune -f
```

### Sauvegarde

Les données (configuration, tableau de bord, intégrations) sont dans `/opt/homarr/appdata`, à l'intérieur du conteneur LXC : elles sont couvertes par la [sauvegarde hebdomadaire de Proxmox](./Homelab_Proxmox.md).

> ⚠️ `appdata` et la clé du fichier `.env` sont indissociables. Sans la même `SECRET_ENCRYPTION_KEY`, les identifiants des intégrations sont illisibles après une restauration ou une migration.

---

## 📋 Résumé

- **Service :** Homarr — dashboard centralisé d'infrastructure
- **Hébergement :** Docker Compose sur LXC `103` Debian 13 (Unprivileged), `192.168.1.243` (LAN)
- **Intégrations :** Proxmox (API Token), Plex (PlexOnlineToken), AdGuard Home (credentials), Docker (socket proxy en lecture seule)
- **Accès :** `http://homarr.home` via Nginx, port 7575 fermé au reste du LAN
- **Thème :** Catppuccin Macchiato
- **Sécurité :** API Docker filtrée, API tokens avec moindre privilège (PVEAuditor), clé de chiffrement hors du compose, version figée
- **Maintenance :** sauvegarde, changement de version, puis `docker compose pull && docker compose up -d`

---

## 📚 Références

- GitHub Homarr : <https://github.com/homarr-labs/homarr>
- Documentation : <https://homarr.dev/docs/getting-started/introduction>
- docker-socket-proxy : <https://github.com/Tecnativa/docker-socket-proxy>
- Docker et pare-feu (`DOCKER-USER`) : <https://docs.docker.com/engine/network/packet-filtering-firewalls/>
- Catppuccin Theme : <https://catppuccin.com/palette/>
- Proxmox API : <https://pve.proxmox.com/pve-docs/api-viewer/>

---

![dashboardhomarr](/images/2026-06-08-00-45-11.png)
