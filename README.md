# Home SOC Lab — Wazuh, Ubuntu Server, Kali Linux et Windows 11

[![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-005571)](https://wazuh.com/)
[![Virtualisation](https://img.shields.io/badge/Virtualisation-VirtualBox-183A61)](https://www.virtualbox.org/)
[![OS](https://img.shields.io/badge/Serveur-Ubuntu%20Server%2022.04-E95420)](https://ubuntu.com/)
[![OS](https://img.shields.io/badge/Cible-Kali%20Linux-557C94)](https://www.kali.org/)

## 1. Présentation

Ce dépôt documente la conception et la mise en place d'un laboratoire personnel de cybersécurité (**Home SOC Lab**) basé sur Wazuh.

L'objectif est de pratiquer les premières activités d'un Security Operations Center (SOC) : centraliser les événements d'une machine Linux, surveiller les authentifications, examiner les alertes et comprendre les informations mises à disposition d'un analyste.

Le laboratoire utilise deux machines virtuelles hébergées dans Oracle VirtualBox et l'ordinateur physique Windows 11 :

- **Ubuntu Server 22.04 LTS** : serveur de supervision Wazuh All-in-One.
- **Kali Linux** : machine surveillée, équipée de l'agent Wazuh.
- **Windows 11** : machine physique utilisée pour les tests de connexion SSH.

> **Périmètre :** les tests sont réalisés dans un environnement personnel contrôlé. Kali est la machine surveillée dans cette architecture, et non la machine d'attaque. Windows est utilisé comme poste de test.

## 2. Objectifs pédagogiques

- Installer une plateforme Wazuh All-in-One.
- Configurer un réseau VirtualBox combinant NAT et Host-only.
- Déployer et enregistrer un agent Wazuh sur Kali Linux.
- Vérifier la communication entre l'agent et le serveur.
- Générer des événements au cours de tests SSH.
- Explorer les événements d'authentification dans Threat Hunting.
- Comprendre les identifiants de règles et les niveaux de sévérité Wazuh.

## 3. Architecture

### Composants

| Système | Rôle | Adresse connue |
|---|---|---|
| Windows 11 physique | Poste utilisé pour les tests SSH | Adresse Host-only à relever sur le poste |
| Ubuntu Server 22.04 | Wazuh Manager, Indexer et Dashboard | `192.168.199.4` |
| Kali Linux | Machine surveillée avec l'agent Wazuh | `192.168.199.5` sur Host-only |
| Kali Linux — NAT | Accès Internet de Kali | `10.0.2.15` observée pendant les vérifications |

### Réseau

Le réseau Host-only utilisé pour le laboratoire est `192.168.199.0/24`.

Kali possède deux interfaces :
- `eth0` : NAT, adresse obtenue par DHCP (`10.0.2.15/24` lors de la vérification).
- `eth1` : Host-only, adresse configurée manuellement (`192.168.199.5/24`).

La route par défaut de Kali passe par le NAT (`10.0.2.2`). Le réseau `192.168.199.0/24` est atteint via `eth1`.

```mermaid
flowchart TD
    W["Windows 11 physique<br/>Poste de tests SSH"]
    K["Kali Linux<br/>192.168.199.5<br/>Agent Wazuh"]
    U["Ubuntu Server 22.04<br/>192.168.199.4<br/>Wazuh All-in-One"]
    D["Wazuh Dashboard<br/>HTTPS"]
    N["VirtualBox NAT<br/>Internet"]

    W <-->|Réseau Host-only| K
    K -->|Événements de sécurité| U
    U --> D
    K <-->|eth0 : NAT| N
```

> L'adresse IPv4 exacte de l'interface Host-only de Windows doit être vérifiée sur le poste avec `ipconfig`. Elle n'est pas reprise ici car elle n'a pas été confirmée dans les éléments du projet.

## 4. Environnement technique

| Élément | Version / configuration observée |
|---|---|
| Système hôte | Windows 11 |
| Hyperviseur | Oracle VirtualBox |
| Serveur | Ubuntu Server 22.04 LTS |
| Machine surveillée | Kali GNU/Linux 2023.3 |
| Wazuh | `4.14.11` |
| Agent Wazuh | `4.14.11` |
| Réseau privé | Host-only `192.168.199.0/24` |

## 5. Mise en place du serveur Wazuh

Wazuh a été installé sur Ubuntu Server en mode All-in-One. Cette architecture regroupe les composants suivants sur le même serveur :

- **Wazuh Manager** : reçoit et analyse les événements transmis par les agents.
- **Wazuh Indexer** : indexe et stocke les données.
- **Wazuh Dashboard** : fournit l'interface de consultation et de supervision.

### Installation

L'assistant d'installation All-in-One a été lancé avec :

```bash
sudo bash ./wazuh-install.sh -a
```

Cette commande est à exécuter depuis le répertoire dans lequel se trouve le script officiel `wazuh-install.sh`.

### Vérification des services

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

Pour afficher un état plus compact :

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```

Le service `wazuh-manager` a été observé en état `active (running)`. Les trois composants ont été installés et le Dashboard a été utilisé pour superviser l'agent.

### Accès au Dashboard

```text
https://192.168.199.4
```

Le navigateur peut afficher un avertissement de certificat lorsque le certificat utilisé est auto-signé ou non reconnu par le navigateur.

## 6. Configuration réseau de Kali Linux

La configuration a été réalisée avec NetworkManager et `nmcli`.

### Interfaces et adresses

| Interface | MAC observée | Adresse | Mode |
|---|---|---|---|
| `eth0` | `08:00:27:4A:F3:6E` | `10.0.2.15/24` | NAT / DHCP |
| `eth1` | `08:00:27:51:5F:6F` | `192.168.199.5/24` | Host-only / statique |

### Configuration du profil Host-only

Le profil `Wired connection 1` a été associé à `eth1` et configuré avec une adresse statique :

```bash
sudo nmcli connection modify "Wired connection 1" \
connection.interface-name eth1 \
802-3-ethernet.mac-address 08:00:27:51:5f:6f \
ipv4.method manual \
ipv4.addresses 192.168.199.5/24 \
ipv4.never-default yes \
ipv4.gateway "" \
ipv4.dns ""
```

`ipv4.never-default yes` évite que l'interface Host-only installe une route par défaut concurrente de celle du NAT.

### Création du profil NAT

```bash
sudo nmcli connection add type ethernet \
con-name NAT-Kali \
ifname eth0 \
802-3-ethernet.mac-address 08:00:27:4a:f3:6e \
ipv4.method auto \
ipv4.never-default no \
connection.autoconnect yes
```

### Activation des profils

```bash
sudo nmcli connection up "Wired connection 1"
sudo nmcli connection up NAT-Kali
```

### Vérification des profils, adresses et routes

```bash
nmcli -f NAME,TYPE,DEVICE connection show
```

```bash
ip -br -4 addr
```

```bash
ip route
```

La table de routage observée comportait notamment :
- une route par défaut via `10.0.2.2` sur `eth0` ;
- une route vers `192.168.199.0/24` via `eth1`.

### Tests de connectivité

Accès IP Internet :

```bash
ping -c 4 8.8.8.8
```

Résolution DNS et accès au nom de domaine :

```bash
ping -c 4 packages.wazuh.com
```

Communication avec le serveur Wazuh :

```bash
ping -c 4 192.168.199.4
```

Les résultats fournis pendant la mise en place ont montré quatre réponses sur quatre pour chacun de ces tests, sans perte de paquets.

## 7. Déploiement de l'agent Wazuh sur Kali

L'agent Wazuh a été installé sur Kali Linux et configuré pour communiquer avec le serveur `192.168.199.4`.

La commande exacte de téléchargement et d'installation utilisée lors du déploiement n'est pas reproduite dans ce dépôt, car elle n'a pas été conservée de façon certaine dans le compte rendu. Il est préférable de ne pas publier une commande reconstituée comme si elle avait été exécutée.

### État confirmé dans le Dashboard

La page Endpoints du Dashboard affichait les informations suivantes :

| Champ | Valeur observée |
|---|---|
| Agent ID | `001` |
| Nom | `kali-agent` |
| Adresse IP | `192.168.199.5` |
| Système | Kali GNU/Linux 2023.3 |
| Version | `v4.14.11` |
| Groupe | `default` |
| Statut | `active` |

La capture correspondante est disponible dans [`screenshots/01-wazuh-agent-active.png`](screenshots/01-wazuh-agent-active.png).

## 8. Tests SSH et supervision

Des tests de connexion SSH ont été réalisés depuis le poste Windows vers Kali Linux. Les événements générés ont ensuite été consultés dans le module **Threat Hunting** de Wazuh, avec un filtre sur l'agent `001`.

Exemple de syntaxe SSH depuis PowerShell :

```powershell
ssh nom_utilisateur@192.168.199.5
```

Remplacer `nom_utilisateur` par le compte Kali réellement utilisé.

### Indicateurs affichés dans Threat Hunting

Sur la capture de la période « Last 1 hour », le tableau de bord affichait :

| Indicateur | Valeur affichée |
|---|---:|
| Total | `212` |
| Authentication success | `7` |
| Authentication failure | `5` |
| Level 12 or above alerts | `0` |

Ces chiffres correspondent à la période et aux filtres visibles au moment de la capture. Ils ne représentent pas nécessairement des compteurs permanents.

### Exemples d'événements visibles

| Description affichée | Rule ID | Niveau |
|---|---:|---:|
| `sshd: authentication success.` | `5715` | 3 |
| `sshd: authentication failed.` | `5760` | 5 |
| `sshd: connection reset` | `5762` | 4 |
| `PAM: User login failed.` | `5503` | 5 |
| `syslog: User missed the password more than one time` | `2502` | 10 |
| `PAM: Login session opened.` | `5501` | 3 |
| `PAM: Login session closed.` | `5502` | 3 |

La règle `2502` de niveau 10 signale plusieurs erreurs de mot de passe. Cet événement mérite une analyse complémentaire. À lui seul, il ne permet pas de conclure à une attaque par force brute.

Les détails des événements (notamment l'adresse IP source et le compte ciblé) doivent être examinés dans le document d'événement Wazuh avant d'attribuer avec certitude leur origine au poste Windows.

## 9. Captures d'écran

Les captures originales réalisées pendant le laboratoire sont disponibles dans le dossier [`screenshots/`](screenshots/).

| Fichier | Description |
|---|---|
| `01-wazuh-agent-active.png` | Agent Kali enregistré et actif dans Wazuh |
| `02-threat-hunting-overview.png` | Vue d'ensemble des événements et des authentifications |
| `03-ssh-events-details.png` | Liste des événements SSH, PAM et identifiants de règles |
| `04-wazuh-manager-status.png` | État du service Wazuh Manager |

## 10. Résultats obtenus

À l'issue de cette première mise en place :

- Le serveur Wazuh All-in-One est installé sur Ubuntu Server.
- Kali dispose simultanément d'une interface NAT et d'une interface Host-only.
- La communication réseau entre Kali et le serveur Wazuh est vérifiée.
- L'agent `kali-agent` est enregistré et affiché comme actif.
- Des événements d'authentification SSH sont visibles dans Threat Hunting.
- Les événements peuvent être consultés avec leur identifiant de règle et leur niveau.

## 11. Compétences travaillées

- Administration Linux : Ubuntu Server et Kali Linux.
- Virtualisation avec Oracle VirtualBox.
- Configuration réseau : NAT, Host-only, adressage IPv4 et routage.
- NetworkManager et `nmcli`.
- Installation et vérification des services Linux avec `systemctl`.
- Déploiement d'un agent Wazuh.
- Supervision des événements et exploration dans Threat Hunting.
- Première analyse des événements SSH et PAM.
- Documentation technique d'un laboratoire SOC.

## 12. Améliorations possibles

- Examiner les champs détaillés des événements SSH (`srcip`, utilisateur, horodatage et journal brut).
- Distinguer les connexions réussies des échecs et identifier leur origine.
- Étudier les règles Wazuh et leurs niveaux de sévérité.
- Configurer des tableaux de bord adaptés à la surveillance des authentifications.
- Documenter des scénarios de détection supplémentaires dans un environnement contrôlé.

## 13. Sécurité et limites

Ce laboratoire est destiné à l'apprentissage et aux tests sur des systèmes contrôlés par son administrateur.

Ne publiez jamais dans ce dépôt :
- les mots de passe Wazuh ou Linux ;
- les clés privées SSH ;
- les jetons d'accès ;
- les fichiers de configuration contenant des secrets ;
- des données personnelles ou des adresses IP publiques sensibles.

Les adresses IP privées et les résultats présentés décrivent l'environnement de laboratoire au moment des tests. Ils peuvent être différents dans une autre installation.

---

**Projet personnel : Home SOC Lab — Wazuh**

*Apprentissage pratique de la supervision, de la détection et de l'analyse des événements de sécurité.*
