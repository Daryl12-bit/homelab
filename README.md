# Homelab : administration systèmes et réseaux

Étudiant en première année du cycle ingénieur à l'ESIGELEC, je cherche une alternance de 24 mois à partir de septembre 2027, en administration systèmes, réseaux et sécurité.

Ce dépôt montre ce que je fais dans mon labo : les pannes que j'ai réparées et les procédures que j'ai testées. Je n'y publie que ce que j'ai fait moi-même.

## Le labo

Des machines virtuelles sous VirtualBox, sur un PC portable Linux Mint avec 8 Go de mémoire.

La machine principale, `rout1-lab`, tourne sous Debian 13. Elle a trois cartes réseau :

| Carte | Réseau | Adresse |
|---|---|---|
| `enp0s3` | Accès à Internet, à travers VirtualBox | Donnée par DHCP |
| `enp0s8` | Réseau interne LAN 10 | 192.168.10.1/24 |
| `enp0s9` | Réseau interne LAN 20 | 192.168.20.1/24 |

## Pannes

| Date | Panne | Origine | Autonomie |
|---|---|---|---|
| 24 décembre 2026 | [SSH écoute sur le mauvais port](incidents/2026-12-24-ssh-mauvais-port.md) | Entraînement | Seul, 31 minutes |
| 23 décembre 2026 | [Écran noir : mémoire pleine](incidents/2026-12-23-ecran-noir-memoire-pleine.md) | Vraie panne | Avec de l'aide |
| 22 décembre 2026 | [SSH refuse un compte](incidents/2026-12-22-ssh-compte-refuse.md) | Entraînement | Avec de l'aide, 43 minutes |

- **Entraînement** : un script tire une panne au hasard et ne donne que le message de l'utilisateur.
- **Vraie panne** : elle est arrivée sur mon propre PC.

## Procédures

| Procédure | Autonomie |
|---|---|
| [Sécuriser l'accès SSH d'un serveur](procedures/securiser-ssh.md) | Faite une fois, avec un guide |
| [Créer un dossier partagé pour une équipe](procedures/dossier-partage-equipe.md) | Faite une fois, avec un guide |

## En cours

- Pare-feu avec nftables
- DNS et DHCP sur le routeur
- Active Directory
