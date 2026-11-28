# Architecture du Home SOC Lab

## Vue d'ensemble

Le laboratoire utilise deux machines virtuelles VirtualBox et un poste physique Windows.

- Ubuntu Server 22.04 : serveur Wazuh All-in-One (`192.168.199.4`).
- Kali Linux : machine surveillée avec l'agent Wazuh (`192.168.199.5` sur Host-only).
- Windows 11 : poste physique utilisé pour les tests SSH.

## Réseau Kali

| Interface | Adresse observée | Fonction |
|---|---|---|
| `eth0` | `10.0.2.15/24` | NAT / Internet |
| `eth1` | `192.168.199.5/24` | Host-only / SOC |

Route par défaut observée : `10.0.2.2` via `eth0`.

Le réseau Host-only est `192.168.199.0/24`. L'adresse Host-only de Windows doit être vérifiée localement avec `ipconfig` et n'est pas présumée dans cette documentation.

## Flux

1. Windows initie les tests SSH vers Kali sur le réseau Host-only.
2. L'agent installé sur Kali collecte les événements.
3. L'agent communique avec le serveur Wazuh Ubuntu.
4. Les événements sont consultés dans Wazuh Dashboard / Threat Hunting.

```mermaid
flowchart TD
    W["Windows 11<br/>Poste physique de test"]
    K["Kali Linux<br/>192.168.199.5<br/>Wazuh Agent"]
    U["Ubuntu Server<br/>192.168.199.4<br/>Wazuh All-in-One"]
    W <-->|SSH / Host-only| K
    K -->|Événements agent| U
```
