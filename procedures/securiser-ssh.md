# Sécuriser l'accès SSH d'un serveur Debian 13

Faite le 24 décembre 2026 sur `rout1-lab`, avec un guide.

## Le but

- Personne n'entre directement en root.
- Seuls les comptes du groupe `admins` peuvent entrer.
- On entre avec une clé, jamais avec un mot de passe.

## Avant de commencer

Garder une session ouverte sur le serveur pendant tous les changements. En cas d'erreur, c'est la porte de sortie.

Regarder les réglages appliqués aujourd'hui, une fois tous les fichiers lus :

```
sudo sshd -T | grep -E "root|allow|tries|x11|password|kbd"
```

## Étapes

### 1. Créer le groupe autorisé, et s'y mettre

```
sudo addgroup admins
sudo adduser vboxuser admins
```

À faire **avant** l'étape 2. Sinon, on se bloque soi-même, et `sshd -t` ne prévient pas, car la syntaxe est bonne.

### 2. Écrire les réglages dans un fichier à part

`/etc/ssh/sshd_config.d/10-durcissement.conf` :

```
PermitRootLogin no
AllowGroups admins
MaxAuthTries 3
X11Forwarding no
```

| Réglage | Pourquoi |
|---|---|
| `PermitRootLogin no` | Chacun entre avec son compte, puis utilise `sudo`. On sait ainsi qui a fait quoi. |
| `AllowGroups admins` | Pour une arrivée ou un départ, on change le groupe, sans toucher à SSH. |
| `MaxAuthTries 3` | Moins d'essais par connexion. |
| `X11Forwarding no` | L'affichage à distance ne sert pas sur un serveur sans écran. |

SSH lit les fichiers du dossier dans l'ordre de leur nom et garde en général la première valeur lue. Le `10` fait passer ce fichier avant les autres.

### 3. Tester, puis appliquer

```
sudo sshd -t
sudo systemctl restart ssh
```

S'il y a une faute dans le fichier, SSH s'arrête et ne redémarre pas. On teste donc toujours avant.

### 4. Créer la clé, sur le poste de l'administrateur

```
ssh-keygen -t ed25519 -f ~/.ssh/id_rout1 -C "poste vers rout1-lab"
```

La clé privée, `id_rout1`, reste sur le poste. Elle est protégée par une phrase secrète. Seule la clé publique, `id_rout1.pub`, part sur le serveur.

### 5. Déposer la clé publique et l'essayer

```
ssh-copy-id -i ~/.ssh/id_rout1.pub -p 2222 vboxuser@127.0.0.1
ssh -i ~/.ssh/id_rout1 -p 2222 vboxuser@127.0.0.1
```

Le port 2222 et l'adresse 127.0.0.1 viennent de VirtualBox, qui renvoie ce port vers le port 22 de la machine virtuelle.

### 6. Couper les mots de passe

Seulement quand la clé marche. Ajouter au même fichier :

```
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Puis refaire l'étape 3.

## Vérification

| Test | Résultat attendu |
|---|---|
| Connexion avec la clé | Acceptée. Le journal affiche `Accepted publickey` |
| Connexion sans la clé, avec `-o PubkeyAuthentication=no` | `Permission denied (publickey)`, sans demande de mot de passe |
| Connexion d'un compte hors du groupe | Refusée. Le journal affiche `none of user's groups are listed in AllowGroups` |
| Connexion après un redémarrage du serveur | Acceptée avec la clé |

Le journal se lit avec `sudo journalctl -xeu ssh`.

## Retour en arrière

Depuis la session restée ouverte :

```
sudo rm /etc/ssh/sshd_config.d/10-durcissement.conf
sudo sshd -t
sudo systemctl restart ssh
```

Pour retirer l'accès d'une seule personne, enlever sa ligne dans `~/.ssh/authorized_keys`, sur le serveur.

## Source

ANSSI, [Recommandations pour un usage sécurisé d'(Open)SSH](https://messervices.cyber.gouv.fr/guides/usage-securise-dopenssh).
