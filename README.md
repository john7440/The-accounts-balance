# Le compte est bon

Jeu de calcul mental en console. Combinez les nombres disponibles pour atteindre une cible tirée au hasard entre 101 et 999.

## Lancer le jeu

Avec Python 3, depuis la racine du dépôt :

```bash
python the_accounts_balance.py
```

Aucun paquet externe n’est nécessaire.

## Jouer

- Le jeu propose six nombres : deux valeurs aléatoires de 1 à 10 et les valeurs fixes 25, 50, 75 et 100.
- À chaque tour, choisissez deux nombres et un opérateur (`+`, `-`, `*` ou `/`). Le résultat remplace les deux valeurs utilisées.
- La partie se termine si la cible est atteinte, si moins de deux nombres restent disponibles ou si vous choisissez d’arrêter.
- En fin de partie, vous pouvez demander une proposition du bot. Il cherche récursivement une solution proche de la cible. Sa recherche ne garantit pas de trouver toutes les solutions ni la meilleure possible.
