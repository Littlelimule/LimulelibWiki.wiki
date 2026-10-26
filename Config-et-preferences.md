# Config et préférences

Deux choses différentes :

- la **config** de l'addon, réglée par les admins pour tout le serveur, éditée dans le menu ;
- les **préférences** de chaque joueur, gardées sur son PC.

## Config

À déclarer dans un **fichier partagé** (le menu du joueur doit connaître les champs).

```lua
A.Config({
    name = "Mon Addon",
    perm = "monaddon.config",                 -- défaut "<addon>.config" (superadmin), déclarée toute seule
    bind = MonAddon.Config,                   -- facultatif : valeurs recopiées ici à chaque changement
    fields = {
        { key = "Titre", type = "string", max = 32, client = true },          -- envoyé à tous les joueurs
        { key = "Points", type = "int", default = 450, min = 0, max = 1000,  -- reste sur le serveur
          validate = function(v) if v % 10 ~= 0 then return "multiple de 10" end end },
        { key = "ApiKey", type = "string", secret = true },                    -- secret, jamais envoyé
    },
    onApply = function(values, changed) end,
})

Limule.Config.Get("monaddon", "Points")
```

### Types de champ

| Type | Valeur |
|---|---|
| `int`, `float` | nombre (`min`, `max`, `step`, `decimals` ; un `float` avec `min` et `max` devient un curseur) |
| `bool` | interrupteur |
| `string`, `text` | texte d'une ligne (`max`) / de plusieurs lignes (`lines`) |
| `choice` | un choix parmi `choices` (`labels` pour les libellés, `options = function()` pour une liste calculée) |
| `list`, `strlist` | liste de tables / de textes |
| `map`, `levelmap`, `pickmap` | tableaux clé → valeur |
| `custom` | `panel = function(parent) return pnl end` |

### Pour l'éditeur du menu

`name` (libellé), `desc` (aide sous le nom), `category` (section repliable), `placeholder`, `format(v)` (texte du
curseur). Libellés : un texte, une clé de traduction ou `{ "clé", vars }`, traduits à l'affichage
([page 10](Traductions)).

### Ce que fait la lib

- **Où vivent les valeurs** : par défaut sur le serveur seulement ; `client = true` les envoie aux joueurs ;
  `secret = true` les range avec les secrets ([page 5](Donnees#secrets)), affichées masquées dans l'éditeur.
- **Validation** côté serveur (`min`, `max`, `validate`), message d'erreur montré sur le réglage.
- **Sauvegarde** : l'éditeur accumule les changements et les enregistre ensemble ; fusion champ par champ, et conflit
  signalé si quelqu'un a changé le même champ entre-temps.
- **Historique** : console et table `limule_config_log` (100 dernières entrées par config), onglet Historique.
- **Console serveur** : `limule_config <id>`, `limule_config_set <id> <clé> <valeur>`, `limule_config_history <id>`.

## Préférences du joueur (client)

```lua
-- client/ (ou shared/ : seul le client en a)
A.Settings.Define("son", { type = "bool", default = true, name = "Sons", desc = "...",
    onChange = function(new, old) end })          -- convar limule_monaddon_son

A.Settings.Get("son")
A.Settings.Set("son", false)
```

Types : `bool`, `int`, `float` (`min`, `max`), `string` (`max`), `choice` (`choices`, `labels`). Sauvegardées par
GMod. Affichées dans le menu (Préférences, une section par addon) et dans Q > Options > LimuleLib.

---

← [Données (serveur)](Donnees) · [Sommaire](Home) · [Commandes (serveur)](Commandes) →
