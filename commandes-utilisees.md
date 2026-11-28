# Commandes utilisées dans le Home SOC Lab

Ce fichier rassemble les commandes de configuration et de vérification utilisées ou consignées pendant le laboratoire. Les commandes marquées « vérification » servent à observer l'état ; elles ne réalisent pas l'installation.

## 1. Ubuntu Server — installation Wazuh

Depuis le répertoire contenant l'assistant d'installation :

```bash
sudo bash ./wazuh-install.sh -a
```

Vérification des services :

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

Vérification groupée :

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```

Dashboard :

```text
https://192.168.199.4
```

## 2. Kali — configuration Host-only

Profil `Wired connection 1` associé à `eth1` et adresse statique :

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

## 3. Kali — création du profil NAT

```bash
sudo nmcli connection add type ethernet \
con-name NAT-Kali \
ifname eth0 \
802-3-ethernet.mac-address 08:00:27:4a:f3:6e \
ipv4.method auto \
ipv4.never-default no \
connection.autoconnect yes
```

Activation :

```bash
sudo nmcli connection up "Wired connection 1"
sudo nmcli connection up NAT-Kali
```

## 4. Kali — vérifications réseau

```bash
nmcli -f NAME,TYPE,DEVICE connection show
ip -br -4 addr
ip route
```

Tests :

```bash
ping -c 4 8.8.8.8
ping -c 4 packages.wazuh.com
ping -c 4 192.168.199.4
```

## 5. Kali — état de l'agent

Commande de vérification :

```bash
sudo systemctl status wazuh-agent
```

L'agent est visible dans Wazuh Dashboard avec le nom `kali-agent`, l'ID `001`, l'adresse `192.168.199.5` et le statut `active`.

> La commande exacte d'installation du paquet agent n'est pas incluse ici, car elle n'a pas été conservée de manière certaine dans les notes du projet. Utiliser la commande générée par l'assistant officiel Wazuh pour reproduire l'installation, en vérifiant la version et l'adresse du manager.

## 6. Windows — test SSH vers Kali

Dans PowerShell :

```powershell
ssh nom_utilisateur@192.168.199.5
```

Remplacer `nom_utilisateur` par le nom réel du compte Kali.

Pour vérifier l'adresse IPv4 de l'interface Host-only de Windows :

```powershell
ipconfig
```
