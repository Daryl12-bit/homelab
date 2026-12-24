# SSH refuse un compte, alors que son mot de passe est bon

| | |
|---|---|
| Date | 22 décembre 2026 |
| Machine | `rout1-lab`, Debian 13 |
| Origine | Panne d'entraînement, tirée au hasard par un script |
| Temps | 43 minutes |
| Autonomie | Avec deux indices et de l'aide |

## Symptôme

> « Je suis vboxuser. SSH refuse mon mot de passe sur ce serveur, alors qu'il marche sur la console. Je ne l'ai pas changé. »

## Recherche

1. J'ai refait une connexion, puis j'ai lu le journal de SSH juste après :

   ```
   sudo journalctl -xeu ssh
   ```

2. Le journal donnait la cause :

   ```
   User vboxuser from 10.0.2.15 not allowed because not listed in AllowUsers
   ```

3. J'ai cherché `AllowUsers` dans `/etc/ssh/sshd_config`. La ligne n'y était pas. Ce fichier charge aussi ceux du dossier `/etc/ssh/sshd_config.d/`, et c'est là qu'elle se trouvait.

**Le piège :** le journal affiche aussi « password check failed ». Ce message apparaît même quand le mot de passe est bon, parce que le compte est déjà refusé.

## Cause

`AllowUsers` est la liste des comptes autorisés à se connecter en SSH. Dès qu'elle existe, tous les autres comptes sont refusés. vboxuser n'y était pas.

## Réparation

J'ai ajouté vboxuser à la ligne, dans `/etc/ssh/sshd_config.d/20-acces.conf` :

```
AllowUsers sauvegarde vboxuser
```

Puis j'ai relancé le service :

```
sudo systemctl restart ssh
```

J'ai gardé la ligne au lieu de la supprimer : c'est une protection.

## Vérification

Le contrôle du script a confirmé la réparation.

## Prévention

Après chaque changement de SSH, se connecter avec un compte qui doit pouvoir entrer, sans fermer sa propre session.

## Ce que je ferai mieux

- Chercher le réglage dans tout le dossier : `sudo grep -rin allowusers /etc/ssh/`.
- Tester le fichier avec `sudo sshd -t` avant de relancer le service.
- Refaire moi-même la connexion qui échouait.
