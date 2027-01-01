# Pare-feu d'un serveur DNS, avec nftables

Écrit et testé le 27 décembre 2026 sur `serveur`, Debian 13. Fait seul, après une première version guidée le 25 décembre.

## Le besoin

`serveur` donne le DNS au réseau 192.168.100.0/24. Il laisse entrer trois choses :

- le DNS, pour tout le réseau ;
- le ping, pour tout le réseau ;
- SSH, pour un seul poste : `pc-linux-2` (192.168.100.20).

Tout le reste est bloqué.

## Les règles

Le fichier complet est dans [`configurations/nftables.conf`](../configurations/nftables.conf). Voici le bloc `input`, qui filtre ce qui entre. Les règles se lisent de haut en bas.

| Règle | Pourquoi |
|---|---|
| `policy drop;` | Ce qu'aucune règle n'accepte est jeté, sans réponse. |
| `ct state established, related accept;` | Les réponses aux demandes de `serveur` peuvent revenir. |
| `iif lo accept;` | La machine peut se parler à elle-même. |
| `ip saddr 192.168.100.0/24 ip protocol icmp icmp type echo-request accept;` | Tout le réseau peut faire un ping. |
| `ip saddr 192.168.100.20 tcp dport 22 accept;` | Un seul poste peut demander SSH. |
| `ip saddr 192.168.100.0/24 udp dport 53 accept;` | Le DNS, dans le cas le plus courant. |
| `ip saddr 192.168.100.0/24 tcp dport 53 accept;` | Le DNS, quand la réponse est trop longue pour UDP. |

**Ce que j'ai corrigé :** ma première règle du ping acceptait tout le monde. J'ai ajouté `ip saddr 192.168.100.0/24` pour la limiter au réseau.

## Étapes

### 1. Garder une copie, puis écrire les règles

```
sudo cp /etc/nftables.conf /etc/nftables.conf.bak
sudo nano /etc/nftables.conf
```

J'ai travaillé sur la console de la machine. À distance, il faut garder une session ouverte, car une erreur dans la règle SSH ferme la porte.

### 2. Chercher les fautes, puis activer

```
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
```

La première commande n'active rien. Si elle n'affiche rien, le fichier est bon.

### 3. Le garder après un redémarrage

```
sudo systemctl enable nftables
```

Le service relit alors `/etc/nftables.conf` à chaque démarrage. Je l'ai vérifié en redémarrant `serveur`, avec la version précédente du fichier.

## Vérification

| Depuis | Test | Résultat |
|---|---|---|
| `pc-linux-1` | `ping serveur` | Réponse. Le nom devient `serveur.reseau.local`, donc le DNS répond aussi. |
| `pc-linux-1` | `ssh daryl@192.168.100.50` | Aucune réponse : le pare-feu jette la demande. |
| `pc-linux-2` | `ping serveur` | Réponse, avec le DNS. |
| `pc-linux-2` | `ssh daryl@192.168.100.50` | `Connection refused` : la demande passe le pare-feu, mais SSH n'est pas installé sur `serveur`. |

La différence entre les deux réponses à SSH prouve la règle. Le silence vient du pare-feu, et « refused » vient de la machine elle-même.

Depuis `pc-linux-1`, j'arrête l'attente avec Ctrl + C :

![Sur pc-linux-1, le ping répond et SSH reste sans réponse](../captures/2026-12-27-pc-linux-1.png)

Depuis `pc-linux-2` :

![Sur pc-linux-2, le ping répond et SSH affiche Connection refused](../captures/2026-12-27-pc-linux-2.png)

## Retour en arrière

```
sudo cp /etc/nftables.conf.bak /etc/nftables.conf
sudo nft -f /etc/nftables.conf
```

## Ce que j'ai retenu

- **Modifier le fichier ne suffit pas.** `nft -f` active les règles maintenant, `enable` les garde pour le prochain démarrage.
- **Une seule règle suffit pour les réponses.** Avec `ct state established, related`, je n'écris pas de règle de retour pour chaque service.
- **Le message dit qui a répondu.** Une longue attente fait penser au pare-feu ou à une machine éteinte. « refused » fait penser à un service arrêté.
