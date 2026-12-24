# Créer un dossier partagé pour une équipe, avec un droit `sudo` limité

Faite le 23 décembre 2026 sur `rout1-lab`, Debian 13, avec un guide.

## Le besoin

- Alice et Bob travaillent au support. Ils partagent le dossier `/srv/support`.
- Carole est à la compta. Elle ne doit rien y voir.
- Bob doit pouvoir redémarrer SSH, et rien d'autre.

Chacun reçoit seulement les droits dont il a besoin : c'est le principe du moindre privilège.

## Étapes

### 1. Créer les comptes et le groupe

```
sudo adduser alice
sudo adduser bob
sudo adduser carole
sudo addgroup support
sudo adduser alice support
sudo adduser bob support
```

`id alice` et `id bob` doivent afficher `support`. `id carole` ne doit pas l'afficher.

### 2. Créer le dossier et régler ses droits

```
sudo mkdir /srv/support
sudo chgrp support /srv/support
sudo chmod g+w /srv/support
sudo chmod o-rx /srv/support
sudo chmod g+s /srv/support
```

`ls -ld /srv/support` doit afficher `drwxrws---`, avec `root` et `support`.

**Pourquoi `g+s` ?** Sans lui, un nouveau fichier prend le groupe de celui qui le crée. Le fichier d'Alice appartient au groupe `alice`, et Bob peut le lire mais pas le modifier. Avec `g+s`, chaque nouveau fichier prend le groupe du dossier.

Les fichiers créés avant gardent leur ancien groupe. Il faut les corriger : `sudo chgrp support /srv/support/notes.txt`.

### 3. Donner un seul droit à Bob

```
sudo visudo -f /etc/sudoers.d/support
```

Ligne à écrire :

```
bob ALL=(root) /usr/bin/systemctl restart ssh
```

`visudo` vérifie la syntaxe avant d'enregistrer. Le nom du fichier ne doit pas contenir de point, sinon `sudo` l'ignore.

## Vérification

On prend la place de chacun avec `su - alice`, puis `su - bob`.

| Test | Résultat attendu |
|---|---|
| Alice crée un fichier, Bob y ajoute une ligne | Accepté |
| `sudo -u carole ls /srv/support` | Refusé |
| `sudo -l -U bob` | Une seule commande |
| Bob tape `sudo systemctl restart ssh` | Accepté |
| Bob tape `sudo systemctl stop ssh` | Refusé |

On teste aussi ce qui doit être refusé : une règle trop large laisserait passer la bonne commande elle aussi.

## Retour en arrière

Ces commandes effacent le dossier et les comptes, avec leurs fichiers.

```
sudo rm /etc/sudoers.d/support
sudo rm -r /srv/support
sudo userdel -r alice
sudo userdel -r bob
sudo userdel -r carole
sudo delgroup support
```
