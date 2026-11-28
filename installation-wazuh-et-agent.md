# Installation et configuration — compte rendu

## Serveur Wazuh

Le serveur Ubuntu Server 22.04 a reçu une installation Wazuh All-in-One. La commande d'installation utilisée était :

```bash
sudo bash ./wazuh-install.sh -a
```

Le Dashboard a ensuite été consulté à `https://192.168.199.4`. Le service `wazuh-manager` a été observé en état `active (running)`.

## Agent Kali

L'agent Wazuh est installé sur Kali et apparaît dans le Dashboard :

- ID : `001`
- Nom : `kali-agent`
- IP : `192.168.199.5`
- Version : `4.14.11`
- Statut : `active`

La commande d'installation exacte du paquet n'est pas reproduite ici car elle n'a pas été conservée de façon certaine. Pour une nouvelle installation, générer la commande depuis le déploiement d'agent Wazuh en sélectionnant la version appropriée, l'architecture du système et l'adresse du Wazuh Manager (`192.168.199.4`).

Vérifier l'état de l'agent avec :

```bash
sudo systemctl status wazuh-agent
```

## Limite documentaire

Cette documentation décrit les résultats effectivement observés. Elle ne suppose pas que des commandes non conservées ont été exécutées.
