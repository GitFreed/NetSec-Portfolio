# 🗄️ LAB : Déploiement Proxmox VE (PVE)

```txt
█████▄ ▄▄▄▄   ▄▄▄  ▄▄ ▄▄ ▄▄   ▄▄  ▄▄▄  ▄▄ ▄▄ 
██▄▄█▀ ██▄█▄ ██▀██ ▀█▄█▀ ██▀▄▀██ ██▀██ ▀█▄█▀ 
██     ██ ██ ▀███▀ ██ ██ ██   ██ ▀███▀ ██ ██
```

![Hardware](https://img.shields.io/badge/Matériel-HP%20ProDesk%20600%20G4-0096D6?style=flat-square&logo=hp&logoColor=white)
![OS](https://img.shields.io/badge/OS-Proxmox%20VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Role](https://img.shields.io/badge/Rôle-Hyperviseur-68bc71?style=flat-square)
![Network](https://img.shields.io/badge/Réseau-LAN-purple?style=flat-square)

**Rôle :** Hyperviseur Bare-Metal (Type 1) & Plateforme d'Infrastructure

**Mission :** Déployer un environnement de virtualisation polyvalent (Homelab). L'objectif est double : fournir un véritable "bac à sable" pour concevoir des topologies réseau sur-mesure (segmentation, routage, pare-feu), tout en hébergeant efficacement des machines virtuelles et des conteneurs légers pour des services internes (supervision, multimédia, automatisation).

> 📚 Documentation : <https://pve.proxmox.com/pve-docs/>

---

## L'intérêt technique 🎯

1. **Performance Bare-Metal :** Installation directe sur le matériel (Type 1) pour une allocation brute et optimisée des ressources (CPU, RAM, I/O disques), sans la contrainte d'un système d'exploitation hôte.
2. **Flexibilité de Déploiement (VMs & LXC) :** Capacité à instancier à la volée des appliances réseau (pfSense), des machines clientes complètes, ou des conteneurs Linux ultra-légers dédiés à un service unique (microservices).
3. **Maîtrise des Flux (SDN) :** Exploitation native des commutateurs virtuels (Linux Bridges) pour dessiner des architectures L2/L3 complexes et isoler les domaines de diffusion.
4. **Sécurité et Maquettage :** Tester, casser et reconstruire des architectures en toute sécurité grâce aux sauvegardes et aux instantanés (*Snapshots*).

---

## 🛠️ Caractéristiques du Serveur

L'infrastructure repose sur un micro-serveur optimisé et mis à niveau (*upgrade processeur i3 → i7, RAM 8 Go → 32 Go, HDD 256 Go → SSD 512 Go + HDD 2 To, puis HDD USB 6 To*) :

- **Châssis :** HP ProDesk 600 G4 (Format Mini-PC, silencieux et basse consommation)
- **Processeur :** Intel Core i7-8700T (6 cœurs / 12 threads)
- **Mémoire :** 32 Go (2x16 Go SK-Hynix SODIMM DDR4)
- **Stockage Système :** SSD Toshiba 512 Go (OS + VMs)
- **Stockage Data :** HDD Toshiba 2 To interne (ISOs, sauvegardes)
- **Stockage Médias :** HDD WD Red Plus 6 To en boîtier USB (bibliothèque Plex)

💰 *Budget : 300€ (hors disque 6 To)*

![prodesk](/images/2026-03-05-01-10-17.png)

---

## Pré-requis 📋

- Une clé USB (minimum 8 Go) vierge
- L'image ISO officielle de Proxmox VE
- Un utilitaire de flashage bootable (BalenaEtcher ou Rufus)
- Une connexion réseau filaire (câble RJ45)

---

## 1️⃣ Installation (Bare-Metal)

1. **Flashage** de l'ISO sur la clé USB
2. **Boot** sur la clé (touche F9 ou F10 dans le BIOS)
3. Sélection **"Install Proxmox VE (Graphical)"**
4. **Disque cible :** sélectionner le SSD 512 Go (⚠️ pas le HDD 2 To)
5. **Configuration Réseau initiale :**
   - Interface réseau physique : `nic0` (`eno1` avant Proxmox VE 9)
   - FQDN : `pve-server.lan`
   - IP statique : `192.168.1.240/24`
   - Passerelle : `192.168.1.254`
   - *Cette étape crée automatiquement le premier pont virtuel `vmbr0`*
6. **Mot de passe root** et email de contact
7. **Redémarrage** → interface web accessible sur `https://192.168.1.240:8006`

---

## 2️⃣ Configuration Post-Installation

### Fiabilisation des dépôts (Repositories)

Par défaut, Proxmox interroge les dépôts "Enterprise" (payants). Bascule vers les dépôts "No-Subscription" pour le Lab :

```bash
# Script communautaire de post-installation
bash -c "$(wget -qLO - https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```

Ce script désactive le dépôt Enterprise, active le dépôt No-Subscription, supprime le pop-up de souscription, et lance les mises à jour.

**PVE Post-install** : <https://community-scripts.github.io/ProxmoxVE/scripts?id=post-pve-install>

Corriger le dernier dépôt : **pve-server > Updates > Repositories** → Disable `ceph.sources` et `pve-enterprise.sources`.

![disable](/images/2026-03-02-09-16-46.png)

---

## 3️⃣ Architecture Réseau Virtuelle (SDN)

Configuration via **PVE-Server > System > Network**.

### Les Commutateurs Virtuels (Bridges)

| Bridge | Rôle | Adressage | Lien physique |
| --- | --- | --- | --- |
| `vmbr0` | LAN physique (Uplink WAN) | `192.168.1.240/24` | `nic0` (carte réseau) |
| `vmbr2` | DMZ isolée (Switch virtuel pur) | Aucune IP côté hyperviseur | Aucun |

- **`vmbr0` :** pont physique lié à `nic0`, porte l'IP de management et la passerelle par défaut. L'interface WAN de pfSense (`192.168.1.251`) y est directement rattachée.
- **`vmbr2` :** commutateur virtuel isolé, aucune connectivité physique. Porte le domaine de diffusion DMZ (`10.0.0.0/24`). L'interface LAN de pfSense (`10.0.0.1`) y est rattachée.

### Le Trunking (802.1Q)

L'activation de `VLAN aware` sur un bridge permet de gérer les sous-interfaces et les VLANs directement depuis les instances réseau (Cisco, pfSense, VyOS, etc.). L'option est active sur `vmbr0`.

![vlanaware](/images/2026-03-01-23-52-19.png)

### Activation du routage IP (IP Forward)

Pour que l'hyperviseur puisse relayer des paquets entre ses interfaces. Ce réglage servait aux anciennes redirections de ports gérées par Proxmox, il n'est plus nécessaire depuis que pfSense assure le routage :

```bash
# Fichier de routage prioritaire
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/99-routing.conf

# Appliquer immédiatement
sysctl --system
```

### Configuration réseau actuelle (`/etc/network/interfaces`)

```sh
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.1.240/24
        gateway 192.168.1.254
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

auto vmbr2
iface vmbr2 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

> 💡 Depuis la simplification de l'architecture, Proxmox ne gère plus de règles NAT/iptables. Toutes les redirections de ports (VPN 1194, Plex 32400) sont assurées par la Box FAI directement vers pfSense (`192.168.1.251`). Voir la [fiche pfSense](./Homelab_pfSense.md).

---

## 4️⃣ Partitionnement du Stockage 💾

Cloisonnement SSD (performances) / HDD (capacité), avec un disque physique distinct pour les sauvegardes et pour les médias :

### Initialiser le HDD

**Disks > Directory > Create Directory :**

- Disque : HDD 2 To
- Système de fichier : **ext4**
- Nom : `HDD-data`

![disks](/images/2026-03-02-00-14-45.png)

### Ajouter le HDD USB (médias)

Un disque USB peut changer de nom (`/dev/sdX`) ou être débranché. Il est donc monté par **UUID**, avec `nofail` pour que le serveur démarre même en son absence :

```bash
# Relever l'UUID de la partition (déjà formatée en ext4)
blkid /dev/sdX1

# Point de montage permanent
mkdir -p /mnt/pve/HDD-plex
echo 'UUID=<UUID> /mnt/pve/HDD-plex ext4 defaults,noatime,nofail,x-systemd.device-timeout=30s 0 2' >> /etc/fstab
systemctl daemon-reload && mount -a

# Déclarer le stockage dans Proxmox
pvesm add dir HDD-plex --path /mnt/pve/HDD-plex --content iso --is_mountpoint yes
```

> ⚠️ `is_mountpoint` évite un piège : si le disque est absent, Proxmox marque le stockage hors ligne au lieu d'écrire dans le dossier vide, donc sur le SSD système.

### Attribuer les rôles

| Stockage | Contenu autorisé |
| --- | --- |
| **local-lvm** (SSD) | Disques VM, Containers |
| **local** (SSD racine) | Import uniquement |
| **HDD-Data** (HDD interne) | ISO Images, Backups, Container Templates |
| **HDD-plex** (HDD USB) | Médiathèque uniquement, partagée aux conteneurs par *bind mount* (voir la [fiche Plex](./Homelab_Plex.md)) |

> 💡 **Pourquoi séparer :** la panne d'un disque n'emporte pas à la fois les médias et les sauvegardes, et une médiathèque qui grossit ne peut pas remplir l'espace réservé aux archives.

---

## 5️⃣ VMs & Containers 🖧

Activer **Start at boot** dans les options de chaque machine pour le redémarrage automatique.

**Réglages VM :**

- SSD **Emulation** ✅
- **Discard** ✅
- **VirtIO** pour Linux, **Intel E1000** pour Windows

**Réglages LXC :**

- Laisser **Unprivileged container** coché (sécurité par conception — impossible d'obtenir root sur l'hôte même en s'échappant du conteneur)
- Autorisation SSH temporaire en lab (⚠️ pas en production) :

```bash
sed -i 's/^#\?PermitRootLogin .*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart ssh
```

> ⚠️ **Sécurité :** même en lab, préférer une clé SSH et `PermitRootLogin prohibit-password`. Pour un conteneur, `pct enter <ID>` depuis l'hôte évite d'ouvrir SSH.

💡 Pour supprimer une ancienne clef SSH d'une IP de VM :

```bash
ssh-keygen -R 192.168.1.x
```

---

## 6️⃣ Correction du NTP (Network Time Protocol)

Checkmk remontait un WARN sur le NTP du PVE-Server : "Stratum 4" avec un décalage (Offset).

![NTP error](/images/2026-03-05-00-07-48.png)

### Modifier les sources de temps

```bash
nano /etc/chrony/chrony.conf
```

Commenter le pool par défaut et ajouter les serveurs français :

```text
#pool 2.debian.pool.ntp.org iburst
pool 0.fr.pool.ntp.org iburst
pool 1.fr.pool.ntp.org iburst
pool 2.fr.pool.ntp.org iburst
```

```bash
# Relancer le service
systemctl restart chrony

# Vérifier la synchronisation
chronyc sources -v
```

![NTP](/images/2026-03-05-00-12-49.png)

---

## 7️⃣ Incident : Mise à jour BIOS et reboots intempestifs 💥

### Description de l'incident

- **Symptômes :** Déconnexions aléatoires et redémarrages intempestifs des VMs
- **Déclencheur :** Mise à jour du firmware BIOS (HP ProDesk 600 G4)
- **Impact (DIC) :** Perte critique du pilier **Disponibilité**

### Investigation et Analyse des Logs

```bash
# État de l'hôte
uptime

# Journaux depuis le dernier boot
journalctl --since today

# Erreurs critiques du boot précédent
journalctl -p 3 -xb -1

# Erreurs critiques aujourd'hui
journalctl --since today -p err

# Recherche OOM Killer (RAM)
journalctl --since today | grep -i "oom-killer"

# Recherche erreurs disques
journalctl --since today | grep -iE "I/O error|ext4|xfs"
```

**Résultat :** `uptime` affichait `up 37 min` → c'est le serveur physique complet qui redémarrait. Multiples marqueurs de boot dans les logs. Aucune erreur logicielle (OOM, I/O) avant les crashs → **Hard Lock** matériel.

### Cause Racine

Le flash BIOS a réinitialisé les paramètres d'usine, réactivant les profils d'économie d'énergie bureautiques incompatibles avec un serveur Bare-Metal :

- **C-States (CPU) :** veille profonde du processeur → désynchronisation KVM → panique système
- **ASPM (PCIe) :** mise en veille de la carte réseau → perte de paquets → chute des Linux Bridges

### Remédiation (BIOS — Advanced Power Management)

| Paramètre | Action | Raison |
| --- | --- | --- |
| C-States (CPU) | **Désactivé** | Processeur toujours éveillé |
| ASPM (PCIe) | **Désactivé** | Carte réseau toujours alimentée |
| SATA Power Management | **Désactivé** | Disques toujours actifs (anti-corruption) |
| Runtime Power Management | **Désactivé** | Puissance CPU maximale |

Sauvegarder via `F10` et redémarrer.

> **Leçon :** La stabilité électrique et matérielle est la condition *sine qua non* pour maintenir l'intégrité de la segmentation réseau et du filtrage pfSense. Sans une couche physique robuste, aucune politique de cybersécurité logicielle ne peut tenir.

---

## 8️⃣ Sauvegardes Automatiques (3-2-1) 🔐

Un *snapshot* n'est pas une sauvegarde : il vit sur le même disque que la machine et disparaît avec lui. L'objectif est d'appliquer la règle **3-2-1** (3 copies, 2 supports différents, 1 hors site), sans coupure de service et sans jamais sortir une archive en clair du serveur.

```txt
[SSD : VMs & Containers]
        │  vzdump, dimanche 04:00
        ▼
[HDD-data : archives]  ──►  Chiffrement GPG, dimanche 05:00
                                    │  SFTP en lecture seule, dimanche 12:00
                                    ▼
                          [Poste d'administration]
                                    │  Sauvegarde cloud du poste
                                    ▼
                               [Hors site]
```

### Créer la tâche de sauvegarde

**Datacenter > Backup > Add :**

| Paramètre | Valeur | Raison |
| --- | --- | --- |
| Storage | `HDD-data` | Disque physique distinct de celui des VMs |
| Schedule | `sun 04:00` | Heure creuse |
| Selection mode | Exclude selected VMs | Toute nouvelle machine est sauvegardée par défaut, seules les machines de test sont exclues |
| Mode | Snapshot | Aucune coupure de service |
| Compression | ZSTD | Rapide, bon taux de compression |
| Retention | Keep Weekly `8`, Keep Monthly `6` | Deux mois d'historique fin, six mois d'historique long |
| Repeat missed | ✅ | Rattrapage au démarrage si le serveur était éteint |

> 💡 Les *bind mounts* (bibliothèque multimédia) sont exclus automatiquement des archives. Seul le système du conteneur est sauvegardé.

Avant une intervention risquée, créer un point de retour **protégé**, que la rétention ne supprimera pas :

```bash
vzdump <ID> --storage HDD-data --mode snapshot --compress zstd --protected 1
```

### Chiffrer avant de sortir du serveur

Une archive contient tout le système de la machine, secrets compris (clés privées, mots de passe applicatifs). Le chiffrement est **asymétrique** : le serveur ne possède que la clé publique, il peut chiffrer mais pas relire. La clé privée est conservée hors du serveur, dans un gestionnaire de mots de passe.

```bash
# L'archive est déjà compressée en zstd : pas de recompression par GPG
gpg --batch --compress-algo none \
    --recipient-file /etc/sauvegarde/cle-publique.asc \
    --output <archive>.tar.zst.gpg --encrypt <archive>.tar.zst
```

Un script lancé par un **timer systemd** applique ce traitement à la dernière archive de chaque machine, une heure après la sauvegarde :

```ini
# /etc/systemd/system/export-chiffre.timer
[Unit]
Description=Export chiffré hebdomadaire

[Timer]
OnCalendar=Sun 05:00
Persistent=true

[Install]
WantedBy=timers.target
```

Points clés du script :

- **Contrôle d'intégrité** de chaque archive (`zstd -t`) avant chiffrement
- **Tout ou rien :** si une seule machine manque, la série n'est pas publiée et le service passe en échec
- **Configuration de l'hôte incluse :** `/etc` et `/etc/pve` ne sont pas dans les archives `vzdump`
- **Empreintes SHA-256** générées pour vérifier la copie à l'arrivée

### Rapatrier sur le poste d'administration

C'est le poste qui vient chercher les archives, le serveur n'a aucun accès au poste. Un compte dédié, sans shell, est enfermé dans le dossier d'export :

```sh
# /etc/ssh/sshd_config.d/export.conf
Match User <compte-export>
    AuthenticationMethods publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    ChrootDirectory /mnt/pve/HDD-data/export
    ForceCommand internal-sftp -R
    PermitTTY no
    DisableForwarding yes
```

L'option `-R` impose la **lecture seule**. Une tâche planifiée Windows lance le script PowerShell de récupération, qui contrôle les empreintes SHA-256 avant de valider la copie.

> ⚠️ `ChrootDirectory` exige que le dossier et tous ses parents appartiennent à `root` et ne soient pas modifiables par un autre compte.

### Tester la restauration

Une sauvegarde jamais restaurée n'est qu'une hypothèse. Test sur un ID temporaire, sans toucher à la production :

```bash
# Conteneur : restaurer sous un autre ID, puis couper le réseau AVANT de démarrer
pct restore <ID_TEST> /mnt/pve/HDD-data/dump/vzdump-lxc-<ID>-<date>.tar.zst --storage local-lvm --unique 1 --onboot 0
pct set <ID_TEST> --net0 name=eth0,bridge=vmbr0,link_down=1,ip=manual
pct start <ID_TEST>

# VM : vérifier l'intégrité de l'archive sans la restaurer
zstd -dc /mnt/pve/HDD-data/dump/vzdump-qemu-<ID>-<date>.vma.zst | vma verify /dev/stdin -v
```

Le déchiffrement d'une archive depuis le poste d'administration est également testé, puis rejoué chaque trimestre.

---

## 9️⃣ Alertes par Mail 📧

[Checkmk](./Homelab_Checkmk.md) offre une vue détaillée de l'infrastructure, mais il tourne dans un conteneur : s'il tombe, il n'alerte plus. Les alertes critiques partent donc **directement de l'hyperviseur**, et Checkmk reste le tableau de bord.

### Déclarer la cible SMTP

**Datacenter > Notifications > Add > SMTP :**

| Paramètre | Valeur |
| --- | --- |
| Endpoint Name | `mail-alertes` |
| Server | `<serveur-smtp>` |
| Encryption / Port | TLS / 465 |
| Username / From Address | `<adresse-d-envoi>` |
| Recipient(s) | `root@pam` (adresse renseignée dans **Permissions > Users**) |

> ⚠️ **Sécurité :** utiliser une boîte dédiée aux alertes. Son mot de passe est stocké sur le serveur, il ne doit pas donner accès à une messagerie personnelle.

### Filtrer les notifications

Un *matcher* ne laisse passer que les problèmes. Une sauvegarde réussie ne génère aucun mail :

```bash
pvesh create /cluster/notifications/matchers --name alertes --mode all \
    --match-severity warning,error,unknown --target mail-alertes
```

La gravité `unknown` correspond au courrier système adressé à `root`, dont les alertes **SMART** des disques.

### Surveiller ce que Proxmox ne signale pas

Proxmox prévient quand une sauvegarde échoue, pas quand elle n'a jamais été lancée. Un script, exécuté toutes les 10 minutes par un timer systemd, couvre les angles morts : service en échec, disque démonté ou plein, machine arrêtée, sauvegarde trop ancienne. Version simplifiée :

```bash
#!/bin/bash
# Envoie un mail quand la liste des problèmes change
ETAT=/var/lib/controle-hote/etat
DATA=/mnt/pve/HDD-data
mkdir -p "$(dirname "$ETAT")" && touch "$ETAT"

problemes() {
    systemctl list-units --failed --type=service --plain --no-legend \
        | awk '{print "Service en échec : " $1}'

    mountpoint -q "$DATA" || echo "Disque non monté : $DATA"
    df --output=pcent,target / "$DATA" \
        | awk 'NR > 1 && int($1) >= 90 {print "Disque presque plein : " $2}'

    # Conteneurs prévus au démarrage mais arrêtés
    for id in $(pct list | awk '$2 == "stopped" {print $1}'); do
        pct config "$id" | grep -q '^onboot: 1' && echo "Conteneur arrêté : $id"
    done

    [ -n "$(find "$DATA/dump" -name 'vzdump-*.zst' -mtime -8 -print -quit)" ] \
        || echo "Aucune sauvegarde depuis 8 jours"
}

actuels=$(problemes | sort)
[ "$actuels" = "$(cat "$ETAT")" ] && exit 0

{
    echo "Subject: Serveur $(hostname) : changement d'état"
    echo "Content-Type: text/plain; charset=UTF-8"
    echo
    echo "Problèmes en cours :"
    echo "${actuels:-aucun, tout est revenu à la normale}"
} | sendmail -i root && echo "$actuels" > "$ETAT"
```

La version déployée ajoute :

- **Confirmation sur deux passages**, pour qu'un simple redémarrage ne déclenche pas d'alerte
- **Rappel quotidien** tant qu'un problème persiste, puis un mail de retour à la normale
- **Bilan hebdomadaire**, envoyé même si tout va bien : son absence révèle une panne du système d'alerte

> 💡 Un serveur éteint ou privé d'Internet ne peut pas envoyer de mail. Ce cas demande une surveillance depuis une autre machine.

### Valider la chaîne complète

```bash
# Test de la cible
pvesh create /cluster/notifications/targets/mail-alertes/test

# Courrier système de root
printf 'Subject: test root\n\nessai\n' | sendmail -i root

# Sauvegarde en échec (ID inexistant)
vzdump 9999 --storage HDD-data

# Service en échec, puis retour à la normale
systemd-run --unit=essai-alerte /bin/false
systemctl reset-failed essai-alerte.service
```

---

## ⚠️ Problèmes Rencontrés

| Symptôme | Cause | Résolution |
| --- | --- | --- |
| `pct snapshot` : *snapshot feature is not available* | Proxmox refuse les snapshots d'un conteneur avec *bind mount* | Point de retour par `vzdump --mode snapshot --protected 1` |
| Conteneur restauré avec l'IP de la production | `pct restore --unique 1` régénère l'adresse MAC mais ignore l'option `--net0` et reprend l'IP de l'archive | `pct set` avec `link_down=1` avant le premier démarrage |
| Envoi de mail refusé, mais `sendmail` ne renvoie aucune erreur | Proxmox place le message en file d'attente et ne réessaie pas après un refus | Rechercher `could not notify via` dans `journalctl` après l'envoi |
| Alertes classées en indésirables malgré SPF, DKIM et DMARC valides | Cause exacte inconnue : adresse d'envoi récente et messages très courts suspectés | Expéditeur approuvé dans la messagerie, messages rédigés en phrases complètes |

---

## 📚 Références

- Proxmox VE Documentation : <https://pve.proxmox.com/pve-docs/>
- PVE Post-install Scripts : <https://community-scripts.github.io/ProxmoxVE/>
- Linux Bridges : <https://pve.proxmox.com/wiki/Network_Configuration>
- Sauvegarde et restauration (vzdump) : <https://pve.proxmox.com/wiki/Backup_and_Restore>
- Notifications Proxmox : <https://pve.proxmox.com/pve-docs/chapter-notifications.html>
- GnuPG : <https://www.gnupg.org/documentation/>
- ANSSI : *Sauvegarde des systèmes d'information* (les fondamentaux) : <https://cyber.gouv.fr/publications/fondamentaux-sauvegarde-systemes-dinformation>
