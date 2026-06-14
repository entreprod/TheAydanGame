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
- ✅ **7 jeux, 50 règles chacun**, qui se débloquent une par une
- 🕒 Ligne « Mise à jour … » (date et heure réelles) en haut de la page
- 🔢 Un indicateur **« actuel »** sur chaque règle pour voir où on en est
- ❓ Un bouton **d'aide** « ? » par règle, avec un message contextuel

## Les jeux

Chaque jeu pousse **50 règles** de plus en plus absurdes et contradictoires :

| Jeu | Principe |
|-----|----------|
| 🔐 The Aydan Game | le mot de passe impossible (œuf Paul, sacrifice, feu…) |
| 🏷️ The Username Game | le pseudo gamer parfait (xX…Xx) |
| 📝 The Bio Game | la bio de profil idéale |
| 🐦 The Tweet Game | le tweet de 280 caractères pile |
| 🧾 The Form Game | le formulaire d'inscription piégé |
| 📋 The Survey Game | le questionnaire qui se contredit |
| 👆 The Clicker Game | le bouton aux 50 contraintes |

Chaque règle affiche en permanence un indicateur **« actuel »** (où tu en es) et
un bouton **« ? »** qui révèle une aide contextuelle.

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
