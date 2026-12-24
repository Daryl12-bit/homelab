# SSH écoute sur le mauvais port

| | |
|---|---|
| Date | 24 décembre 2026 |
| Machine | `rout1-lab`, Debian 13 |
| Origine | Panne d'entraînement, tirée au hasard par un script |
| Temps | 31 minutes |
| Autonomie | Seul, sans indice |

## Symptôme

> « Connection refused quand j'essaie de me connecter en SSH. Pourtant la supervision affiche le service en vert. Tous nos outils utilisent le port 22 et ça ne doit pas changer. »

Depuis mon PC, la connexion était coupée : `Connection reset by peer`.

## Recherche

1. Le service tournait bien : `systemctl status ssh` l'affichait en vert.
2. J'ai regardé sur quel port SSH écoutait vraiment :

   ```
   sudo ss -tlnp | grep :22
   ```

   Réponse : le port 2222, pas le 22.

3. Le réglage appliqué par SSH le confirmait :

   ```
   sudo sshd -T | grep "^port "
   ```

4. J'ai cherché le fichier responsable :

   ```
   grep -rn "2222" /etc/ssh/
   ```

## Ma fausse piste

J'ai commencé par vérifier les comptes et les mots de passe. J'ai vu `passwordauthentication no` et j'ai cru que c'était la panne, parce que je pensais que ce réglage concernait les clés. Je l'ai passé à `yes`, ce qui a rouvert les connexions par mot de passe.

Ce réglage concerne seulement les mots de passe. Pour les clés, c'est `PubkeyAuthentication`. J'ai tout remis à `no` à la fin.

## Cause

Un fichier du dossier `/etc/ssh/sshd_config.d/` réglait le port de SSH sur 2222.

## Réparation

J'ai corrigé le port dans ce fichier, puis :

```
sudo sshd -t
sudo systemctl restart ssh
```

## Vérification

Je me suis reconnecté depuis mon PC avec ma clé. Le journal de SSH affichait `Accepted publickey`.

## Prévention

Avant de changer le port de SSH, vérifier quels outils utilisent le port 22 et prévenir. Après, tester une connexion depuis un autre poste.

## Le chemin le plus court

1. `systemctl status ssh` : le service tourne-t-il ?
2. `sudo ss -tlnp | grep sshd` : sur quel port écoute-t-il ?
3. `sudo grep -rn 2222 /etc/ssh/` : quel fichier donne ce port ?
4. Corriger le fichier.
5. `sudo sshd -t`, puis `sudo systemctl restart ssh`.
6. Se reconnecter depuis un autre poste.

## Ce que j'ai retenu

- **Le message dit où chercher.** « refused » ou « reset » : le port ou le service. « Permission denied » : le compte ou la clé.
- **`grep :22` a marché par chance**, parce que `:2222` commence par `:22`. Avec le port 8022, je n'aurais rien vu. `grep sshd` trouve SSH sur n'importe quel port.
- **Une seule modification à la fois**, et on annule celle qui n'a rien donné.
