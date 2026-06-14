# The Aydan Game

Un jeu de mot de passe impossible : tu dois créer un mot de passe qui satisfait
des règles de plus en plus absurdes et contradictoires. Chaque règle validée en
débloque une nouvelle, et corriger l'une casse souvent les autres.

Inspiré du concept du *Password Game*, réécrit de zéro en HTML/CSS/JavaScript
vanilla — **un seul fichier, zéro dépendance, fonctionne hors-ligne**.

## Aperçu

- 🔴 Thème rouge, typographie sobre
- 🕸️ Fond à grille animée qui se déforme et s'illumine autour du curseur
- 🌙 Phase de la Lune et heure calculées en local (aucune API externe)
- ✅ 20 règles qui se débloquent une par une

## Les règles

| # | Règle |
|---|-------|
| 1–4 | longueur ≥ 5, un chiffre, une majuscule, un caractère spécial |
| 5 | la somme des chiffres fait 25 |
| 6 | inclure un mois de l'année |
| 7 | inclure un chiffre romain |
| 8 | citer un sponsor (Pepsi / Starbucks / Shell) |
| 9 | les chiffres romains multipliés font 35 |
| 10 | inclure la phase actuelle de la Lune (emoji) |
| 11 | inclure un symbole d'élément du tableau périodique |
| 12 | inclure le CAPTCHA |
| 13 | la longueur doit être un nombre premier |
| 14 | inclure l'heure actuelle (mise à jour en direct) |
| 15 | inclure une année bissextile |
| 16 | 🥚 garder Paul l'œuf en vie |
| 17 | inclure une affirmation positive |
| 18 | 💪 |
| 19 | le sacrifice : choisir 2 lettres interdites |
| 20 | 🔥 éteindre le feu |

## Lancer en local

Ouvre simplement `index.html` dans ton navigateur (double-clic), ou sers le
dossier :

```bash
npx serve .
```

## Déploiement

Site 100 % statique : déployable tel quel sur Vercel (aucune configuration
nécessaire, `index.html` est servi à la racine).

## Stack

HTML · CSS · JavaScript vanilla · `<canvas>` pour la grille animée.
