# Homelab : administration systèmes et réseaux

Je suis Daryl Ganfle, élève ingénieur en première année à l'ESIGELEC, à Rouen. Je cherche une alternance de 24 mois en administration systèmes et réseaux, à partir de septembre 2027. [Me contacter sur LinkedIn](https://www.linkedin.com/in/daryl-ganfle-029b12383)

Ce dépôt montre mon labo : le pare-feu que j'ai écrit, les pannes que j'ai réparées et les procédures que j'ai testées. Chaque page dit si je l'ai fait seul ou avec de l'aide.

## À lire en premier

- **[Le pare-feu d'un serveur DNS](procedures/pare-feu-nftables.md)** : écrit seul, puis testé depuis deux postes.
- **[SSH ne démarre plus](incidents/2026-12-27-ssh-ne-demarre-plus.md)** : panne trouvée et réparée seul, en 7 minutes.

## Le labo

Des machines virtuelles Debian sous VirtualBox, sur un PC portable Linux Mint avec 8 Go de mémoire.

```mermaid
flowchart TB
    internet(["Internet"]) --- routeur["routeur<br>192.168.100.1<br>routage et NAT"]
    routeur --- reseau{{"réseau interne<br>192.168.100.0/24"}}
    reseau --- serveur["serveur<br>192.168.100.50<br>DNS et pare-feu"]
    reseau --- pc1["pc-linux-1<br>192.168.100.10"]
    reseau --- pc2["pc-linux-2<br>192.168.100.20<br>seul poste autorisé en SSH"]
```

Pour m'entraîner aux pannes, j'utilise une autre machine, `rout1-lab`, sous Debian 13. C'est la copie d'un routeur à trois cartes réseau : une vers Internet et deux vers des réseaux internes.

## Pannes

| Date | Panne | Origine | Autonomie |
|---|---|---|---|
| 27 décembre 2026 | [SSH ne démarre plus](incidents/2026-12-27-ssh-ne-demarre-plus.md) | Entraînement | Seul, 7 minutes |
| 24 décembre 2026 | [SSH écoute sur le mauvais port](incidents/2026-12-24-ssh-mauvais-port.md) | Entraînement | Seul, 31 minutes |
| 23 décembre 2026 | [Écran noir : mémoire pleine](incidents/2026-12-23-ecran-noir-memoire-pleine.md) | Vraie panne | Avec de l'aide |
| 22 décembre 2026 | [SSH refuse un compte](incidents/2026-12-22-ssh-compte-refuse.md) | Entraînement | Avec de l'aide, 43 minutes |

- **Entraînement** : un script tire une panne au hasard et ne donne que le message de l'utilisateur.
- **Vraie panne** : elle est arrivée sur mon propre PC.

## Procédures

| Procédure | Autonomie |
|---|---|
| [Pare-feu d'un serveur DNS, avec nftables](procedures/pare-feu-nftables.md) | Seul, après une première version guidée |
| [Sécuriser l'accès SSH d'un serveur](procedures/securiser-ssh.md) | Faite une fois, avec un guide |
| [Créer un dossier partagé pour une équipe](procedures/dossier-partage-equipe.md) | Faite une fois, avec un guide |

## Prochaines étapes

- Un réseau à trois VLAN, avec DHCP, dans Cisco Packet Tracer
- Le DNS avec BIND9, puis le même sur Windows Server
- Active Directory, puis la supervision avec Zabbix

## Comment ces pages sont écrites

J'ai fait les configurations, les tests et les réparations. Une IA m'a aidé à rédiger les pages, à partir de mes notes et de mes captures.
