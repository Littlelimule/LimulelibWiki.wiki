# Le menu en jeu

## L'ouvrir

- `limule_menu` dans la console ;
- l'icône **LimuleLib** du menu C ;
- Q > Options > Utilities > LimuleLib (préférences seulement).

## Qui voit quoi

Les pages d'administration demandent la permission `limule.admin`, donnée aux **superadmins** par défaut. Avec un
admin mod, on peut la donner à un autre rang depuis l'admin mod.

| Page | Pour | Contenu |
|---|---|---|
| Accueil | tout le monde | La vitrine (état du serveur, nouveautés, boutique) et les cartes des addons. Un joueur voit un accueil réduit. |
| Santé | `limule.admin` | Ce qui va et ce qui coince, avec quoi faire : diagnostic de la lib et de chaque addon, erreurs Lua regroupées avec leur trace, modules conseillés qui manquent. |
| Activité | `limule.admin` | Changements de config, addons en échec, migrations, kicks pour abus réseau, permissions changées. |
| Mises à jour | `limule.admin` | Les nouvelles versions de la lib et des addons. Les admins reçoivent aussi une notification en se connectant. |
| Préférences | tout le monde | Langue, taille de l'interface, sons, notifications ; une section par addon. |

**Recherche** : la loupe du rail, ou Ctrl+F, cherche partout (pages, addons, préférences, réglages de config).

**Langue** : la pastille sur l'avatar, en haut du menu, ou Préférences.

## La page d'un addon

Un clic sur la carte d'un addon ouvre sa page, en cinq onglets :

| Onglet | |
|---|---|
| Aperçu | Version, état, auteur, permissions de l'addon et où elles se règlent |
| Configuration | Les réglages de l'addon, pour tout le serveur |
| Préférences | Les réglages de chaque joueur pour cet addon |
| Diagnostic | Les vérifications de Santé de cet addon |
| Historique | Qui a changé quoi dans la config, et quand |

### Modifier la config

Les changements s'accumulent dans une barre en bas ; **Enregistrer** les envoie ensemble au serveur. Chaque valeur
est vérifiée par le serveur : une valeur refusée affiche son erreur sous le réglage. Si un autre admin a modifié le
même réglage entre-temps, le menu le signale au lieu d'écraser son changement.

Chaque réglage a son aide et un bouton pour revenir à la valeur par défaut. Les champs secrets (clés d'API, tokens)
ne sont jamais montrés : on peut seulement les remplacer.

Par défaut, seule la config d'un addon demande d'être superadmin (permission `<addon>.config`).

<a id="permissions"></a>

### Permissions

L'onglet Aperçu liste les permissions de l'addon.

- **Avec un admin mod** : elles se règlent dans l'admin mod, le menu dit lequel.
- **Sans admin mod** : un superadmin choisit pour chacune « tout le monde », « admins » ou « superadmins ». Les
  permissions de la lib elle-même (`limule.*`) ne se changent pas ici. Les réglages sont gardés dans
  `data/limule/perms.json` ; si tu installes un admin mod plus tard, il reprend la main.

## Mode dev

Préférences > Développeur > Mode dev du serveur (ou `limule_dev 1` dans la console du serveur). Il prend effet au
prochain changement de map et sert aux développeurs : les fichiers Lua se rechargent dès qu'on les sauvegarde. Santé et l'accueil le signalent tant qu'il est allumé. **À couper
sur un serveur ouvert aux joueurs.**
