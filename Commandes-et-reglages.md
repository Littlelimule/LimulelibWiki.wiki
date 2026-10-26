# Commandes et réglages

## Commandes de la console

| Commande | Où | |
|---|---|---|
| `limule_menu` | client | ouvre le menu |
| `limule_addons` | serveur | les addons Limule et leur état |
| `limule_addons_cl` | client | la même chose, côté joueur |
| `limule_doctor` | serveur | le diagnostic de Santé dans la console |
| `limule_help` | partout | les commandes que tu as le droit de lancer (au chat : `!help`) |
| `limule_config <id>` | serveur | la config d'un addon |
| `limule_config_set <id> <clé> <valeur>` | serveur | change un réglage |
| `limule_config_history <id>` | serveur | les derniers changements de config |
| `limule_perf [secondes \| stop]` | serveur ou `limule.admin` | mesure le temps passé dans la lib et chaque addon (60 s par défaut) |
| `limule_online [check]` | serveur ou `limule.admin` | état de la lecture des mises à jour et nouveautés ; `check` relit tout de suite |
| `limule_secrets_reload` | serveur | relit les secrets après une modification à la main |
| `limule_dev 0/1` | serveur | mode dev, au prochain changement de map |

« serveur » = la console du serveur (ou l'hôte d'une partie locale).

## Convars du serveur

| Convar | Défaut | |
|---|---|---|
| `limule_sv_lang` | `en` | langue des messages de la console |
| `limule_debug` | `0` | journaux détaillés : `1`, ou une liste de tags séparés par des virgules |
| `limule_dev` | `0` | mode dev |
| `limule_net_abuse` | `50` | messages réseau refusés en 10 s avant de sévir |
| `limule_net_kick` | `1` | expulser un joueur qui inonde le serveur de messages invalides |

## Convars du joueur

Toutes se règlent aussi dans Préférences.

| Convar | Défaut | |
|---|---|---|
| `limule_lang` | vide | langue du menu (vide = celle du jeu) |
| `limule_ui_scale` | `1` | taille de l'interface, de `0.75` à `1.5` |
| `limule_ui_sounds` | `1` | sons de l'interface |
| `limule_ui_sounds_volume` | `0.6` | volume des sons |
| `limule_ui_sounds_hover` | `0` | son au survol des boutons |
| `limule_notify_legacy` | `0` | les notifications de GMod en style LimuleLib |
| `limule_ui_theme` | `dark` | thème (`light` : expérimental) |

## Config de la lib

Menu > carte LimuleLib > Configuration (permission `limule.admin`) :

| Réglage | Défaut | |
|---|---|---|
| Préfixes des commandes du chat | `!` | jusqu'à 4 préfixes |
| Chercher les mises à jour | oui | au démarrage puis toutes les 6 h |
| Prévenir les admins à la connexion | oui | une notification par nouvelle version |
| Montrer les nouveautés | oui | les annonces de la vitrine de l'accueil |

## Fichiers dans `garrysmod/data/limule/`

| Fichier | |
|---|---|
| `db.json` | moteur de base de données (voir [Installation](Installation#base-de-données)) |
| `config/` | la config de chaque addon |
| `perms.json` | les permissions réglées dans le menu, sans admin mod |
| `secrets/<addon>.json` | clés d'API et tokens, jamais envoyés aux joueurs |

Après une modification à la main d'un secret : `limule_secrets_reload`. Pour la config, passe plutôt par le menu ou
`limule_config_set` : la valeur est vérifiée et le changement entre dans l'historique.
