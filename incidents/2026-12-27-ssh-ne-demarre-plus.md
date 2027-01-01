# SSH ne démarre plus, à cause d'une faute de frappe

| | |
|---|---|
| Date | 27 décembre 2026 |
| Machine | `rout1-lab`, Debian 13 |
| Origine | Panne d'entraînement, tirée au hasard par un script |
| Temps | 7 minutes |
| Autonomie | Seul, sans indice |

## Symptôme

Plus personne n'arrive à se connecter en SSH.

## Recherche

1. J'ai regardé l'état du service. Il était en erreur, pas seulement arrêté :

   ```
   systemctl status ssh
   ```

2. J'ai lu son journal. Il montrait un réglage que SSH ne connaît pas, `MaxAuthTry` :

   ```
   sudo journalctl -xeu ssh
   ```

3. J'ai cherché ce mot dans le dossier de SSH :

   ```
   grep -rn "MaxAuthTry" /etc/ssh/
   ```

   Réponse : la ligne 3 d'un fichier du dossier `/etc/ssh/sshd_config.d/`.

## Cause

Une faute de frappe : `MaxAuthTry` au lieu de `MaxAuthTries`. Avec un réglage inconnu, SSH refuse de démarrer.

## Réparation

J'ai corrigé la ligne au lieu de la supprimer, car ce réglage limite les essais de connexion :

```
MaxAuthTries 3
```

Puis j'ai relancé le service :

```
sudo systemctl restart ssh
```

## Vérification

Je me suis connecté depuis mon PC, et le contrôle du script a confirmé la réparation.

## Prévention

Tester les fichiers avant chaque relance :

```
sudo sshd -t
```

Si tout est bon, la commande n'affiche rien. Sinon, elle donne le fichier et la ligne à corriger.

## Ce que j'ai retenu

- **Le journal donne le mot à chercher**, et `grep -rn` donne le fichier et la ligne.
- **Avec `sudo`, `grep` lit tout le dossier.** Sans lui, il affiche « Permission non accordée » pour certains fichiers.
- **`sshd -t` signalait aussi que `/run/sshd` manquait.** C'est normal : ce dossier est créé quand SSH démarre, et SSH était arrêté.
