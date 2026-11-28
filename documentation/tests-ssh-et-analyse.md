# Tests SSH et observations Wazuh

## Objectif

Générer des événements d'authentification sur Kali Linux et les consulter depuis Wazuh Threat Hunting.

## Connexion depuis Windows

Depuis PowerShell :

```powershell
ssh nom_utilisateur@192.168.199.5
```

Remplacer `nom_utilisateur` par le compte Kali utilisé.

## Résultats observés

Sur la capture Threat Hunting (période « Last 1 hour »), les indicateurs étaient :

| Indicateur | Valeur |
|---|---:|
| Total | 212 |
| Authentication success | 7 |
| Authentication failure | 5 |
| Alertes de niveau 12 ou supérieur | 0 |

Exemples de règles visibles :

| Rule ID | Description | Niveau |
|---|---|---:|
| 5715 | sshd: authentication success | 3 |
| 5760 | sshd: authentication failed | 5 |
| 5762 | sshd: connection reset | 4 |
| 5503 | PAM: User login failed | 5 |
| 2502 | User missed the password more than one time | 10 |
| 5501 | PAM: Login session opened | 3 |
| 5502 | PAM: Login session closed | 3 |

## Interprétation prudente

Les événements confirment que des événements liés à SSH et PAM sont visibles dans Wazuh pour l'agent Kali. La règle 2502 signale plusieurs erreurs de mot de passe et mérite une analyse.

Les seuls compteurs ou noms de règles ne suffisent pas à prouver une attaque par force brute ni à identifier l'adresse IP source. Pour établir l'origine d'un événement, ouvrir son détail dans Threat Hunting et examiner notamment `srcip`, le compte ciblé, l'horodatage et `full_log` lorsqu'ils sont disponibles.
