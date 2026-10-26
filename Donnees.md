# Données (serveur)

## La base

Le moteur se choisit dans `data/limule/db.json` (créé au premier démarrage) : `"backend": "sqlite"` (défaut) ou
`"mysql"` (il faut le module gmsv_mysqloo). Les deux se comportent pareil : **toujours asynchrone**, valeurs renvoyées
en chaînes, `NULL` = absent.

```lua
local A = Limule.GetAddon("monaddon")

A.DB.Migrate({
    [1] = "CREATE TABLE IF NOT EXISTS monaddon_x (sid TEXT PRIMARY KEY, n INTEGER)",
    [2] = "ALTER TABLE monaddon_x ADD COLUMN note TEXT",
})

A.DB.Query("SELECT * FROM monaddon_x WHERE sid = ?", { sid }, function(ok, rows, info)
    if not ok then return A.log.error(rows:Message()) end  -- en cas d'échec, rows est l'erreur
    for _, r in ipairs(rows) do print(r.sid, tonumber(r.n)) end
end)

A.DB.Upsert("monaddon_x", { sid = sid, n = 4 }, { "sid" }, cb)                   -- insère ou met à jour
A.DB.Transaction({ { "INSERT ...", { ... } }, { "UPDATE ...", { ... } } }, cb)   -- tout ou rien
```

- **Paramètres `?`** : toujours passer les valeurs par `?`, jamais en les collant dans le SQL. La lib les échappe ;
  un nombre de `?` qui ne correspond pas est refusé.
- **`info`** : `info.lastInsertId`, `info.affected` (après une lecture `SELECT`, `affected` vaut 0).
- **Texte `"NULL"`** : en SQLite, GMod rend un `NULL` sous la forme de la chaîne `"NULL"` ; une valeur texte qui vaut
  exactement `"NULL"` (un pseudo, par exemple) revient donc absente. Encoder ce genre de texte (JSON) si ça compte.
- **Migrations** : appliquées au démarrage, une étape à la fois, version gardée dans `limule_schema`. Une étape qui
  échoue bloque les requêtes de **cet** addon (`limule.db.blocked`), les autres continuent. En MySQL, un `CREATE` ou
  un `ALTER` ne s'annule pas : écrire des étapes rejouables (`IF NOT EXISTS`).
- **Préfixe** : nomme tes tables `<addon>_...` pour ne pas croiser celles d'un autre addon.
- **À l'arrêt du serveur** : la file SQLite est vidée, les requêtes MySQL en cours sont attendues.

GMod embarque **SQLite 3.26** : pas de `RETURNING` (utiliser `info.lastInsertId`), pas de
`ALTER TABLE ... DROP COLUMN` (recréer la table), pas de colonnes générées. `ON CONFLICT ... DO UPDATE` (Upsert) et
les fonctions de fenêtre marchent.

## Données joueur

Un petit stockage clé / valeur par joueur et par addon, sans écrire de SQL : chargé à l'arrivée du joueur, lu en
mémoire, écrit en base par lots.

```lua
A.PlayerData.Get(ply, "coins", 0)       -- 0 si rien n'est enregistré
A.PlayerData.Set(ply, "coins", 42)      -- nombres, textes, booléens, tables
A.PlayerData.IsLoaded(ply)
```

Avant le chargement, `Get` renvoie la valeur par défaut : pour une décision importante, attendre le hook
`Limule.PlayerDataLoaded(ply)` (voir le [premier addon](Premier-addon#5-le-code-serveur)).

## Secrets

Clés d'API, tokens : rangés dans `data/limule/secrets/<addon>.json`, **jamais envoyés** aux joueurs.

```lua
A.Secrets.Get("api_key")
A.Secrets.Set("api_key", "...")
```

Un champ de config `secret = true` ([page 6](Config-et-preferences)) passe par là et s'édite dans le menu sans
jamais être montré.

## Fichiers

```lua
Limule.Files.ReadJSON("monaddon/x.json", {})       -- data/monaddon/x.json, ou le défaut si absent / illisible
Limule.Files.WriteJSON("monaddon/x.json", tbl)     -- true / false
```

Écriture atomique : un fichier temporaire, puis remplacement. Un crash en plein milieu laisse l'ancien fichier, jamais
un JSON coupé en deux. Chemins relatifs à `data/`, sans `..`.

---

← [Permissions](Permissions) · [Sommaire](Home) · [Config et préférences](Config-et-preferences) →
