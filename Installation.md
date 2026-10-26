# Installation

## La lib

LimuleLib est gratuite. Deux façons de l'installer :

- **Workshop (conseillé)** : ajoute l'addon LimuleLib à la collection Workshop de ton serveur. Les joueurs reçoivent
  ainsi les polices et les sons du menu.
- **À la main** : copie le dossier `limule` dans `garrysmod/addons/`. Ajoute quand même l'addon Workshop à la
  collection, sinon les joueurs n'ont pas les polices (le texte s'affiche dans une police de repli).

Change de map (ou redémarre). Dans la console du serveur, `limule_doctor` affiche le diagnostic de la lib.

## Un addon Limule

1. Copie le dossier de l'addon dans `garrysmod/addons/`, à côté de la lib.
2. Pour un addon payant, installe aussi **Limule License** (gratuit), puis suis
   [Activer une licence](Activer-une-licence).
3. Change de map. `limule_addons` dans la console du serveur liste les addons et leur état : `loaded` veut dire que
   tout va bien.

L'ordre de chargement n'a pas d'importance : un addon qui arrive avant la lib l'attend.

| État | Ce que ça veut dire |
|---|---|
| `loaded` | chargé |
| `loading` | en cours de chargement |
| `failed` | un fichier a planté : l'onglet Santé montre l'erreur et sa ligne |
| `incompatible` | la lib est trop ancienne pour cet addon : mets-la à jour |

## Modules conseillés

Ce sont des modules binaires (`.dll`) à poser dans `garrysmod/lua/bin/`. L'onglet Santé dit lesquels manquent pour
les addons installés.

| Module | Pourquoi |
|---|---|
| [gmsv_reqwest](https://github.com/WilliamVenner/gmsv_reqwest) | Requêtes web fiables. Sans lui, la lib se rabat sur CHTTP ou sur le `HTTP()` de GMod, qui laisse passer moins de choses (par exemple certains en-têtes vers Discord). Conseillé pour la licence et les addons qui parlent à Discord. |
| [gmsv_mysqloo](https://github.com/FredyH/MySQLOO) | Seulement si tu veux une base MySQL au lieu de SQLite. |

## Base de données

Par défaut, tout est dans la base SQLite du serveur (`sv.db`) : rien à faire.

Pour MySQL, installe `gmsv_mysqloo`, puis modifie `garrysmod/data/limule/db.json` (créé au premier démarrage) et
redémarre le serveur :

```json
{
  "backend": "mysql",
  "mysql": { "host": "127.0.0.1", "port": 3306, "user": "gmod", "password": "...", "database": "gmod" }
}
```

Si MySQL tombe en panne, la lib ne repasse pas sur SQLite (les données seraient coupées en deux) : les requêtes
attendent que la connexion revienne.

## Admin mod

ULX, SAM, sAdmin et les autres admin mods compatibles CAMI sont reconnus tout seuls : les permissions des addons
Limule y apparaissent, avec leur rang minimum, et se règlent là-bas. Sans admin mod, un superadmin les règle dans le
menu de la lib (voir [Le menu en jeu](Le-menu-en-jeu#permissions)).

## Langue

Chaque joueur voit le menu dans la langue de son jeu, ou celle qu'il choisit dans le menu. Les messages de la console
du serveur suivent `limule_sv_lang` (`en` par défaut ; `fr`, `ru`…).
