# Écran noir : le PC n'avait plus de mémoire

| | |
|---|---|
| Date | 23 décembre 2026 |
| Machine | Mon PC portable, Linux Mint 22.3, 8 Go de mémoire |
| Origine | Vraie panne |
| Autonomie | Avec de l'aide pour lire le journal |

## Symptôme

Vers 4 h 55, à la sortie de veille, l'écran est resté noir. Le PC n'était pas bloqué : ce que je tapais arrivait encore dans le navigateur.

## Recherche

1. J'ai essayé la luminosité, puis le changement de console avec Ctrl + Alt + F1 et F7. Aucun effet.
2. J'ai fermé et rouvert le PC. L'image n'est revenue qu'à la troisième mise en veille, à 15 h 44.
3. J'ai lu les messages du noyau depuis la nuit :

   ```
   sudo journalctl -k --since "2026-12-23 01:00" | grep -iE "suspend|drm|gpu"
   ```

   Juste après le réveil, à 04:55, le noyau a écrit trois rapports de mémoire.

4. J'ai cherché ce que Linux avait fait à ce moment-là :

   ```
   sudo journalctl -k --since "2026-12-23 04:54" --until "2026-12-23 04:57" | grep -iE "invoked oom-killer|killed process"
   ```

   - `Xorg invoked oom-killer` : Xorg, le programme qui dessine l'écran, a demandé de la mémoire et il n'y en avait plus.
   - `Killed process` : pour survivre, Linux a tué trois programmes, dont un onglet de Firefox qui prenait environ 560 Mo.

5. J'ai regardé ce qu'il restait avec `free -h` : 1 Gi disponible sur 7,6, et un espace d'échange plein.
6. J'ai additionné la mémoire de chaque programme. Firefox en prenait environ 7,5 Go, et ma machine virtuelle 1 Go.

## Cause

Les onglets de Firefox avaient rempli la mémoire et l'espace d'échange. Au réveil, Xorg n'a pas obtenu la mémoire qu'il demandait.

C'est la cause la plus probable : je n'ai pas reproduit la panne pour le prouver.

## Réparation

Décharger les onglets de Firefox avec la page `about:unloads`, sans les fermer.

> Après avoir déchargé des onglets : 1,8 Gi disponible au lieu de 1,0, et 1,1 Gi d'échange libre au lieu de 26 Mi.

## Prévention

> Avant de mettre le PC en veille, éteindre la machine virtuelle et quitter Firefox. Vérifier avec free -h qu'il reste au moins 2 Gi disponibles
## Ce que j'ai retenu

- Le symptôme était l'écran, mais la cause était ailleurs.
- On regarde le journal avant de redémarrer, parce qu'un redémarrage fait disparaître les preuves encore en mémoire.
- Quand la mémoire est pleine, Linux tue des programmes. La trace est dans les messages du noyau : `journalctl -k`.
