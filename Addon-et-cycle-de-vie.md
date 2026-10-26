# L'addon et son cycle de vie

## Déclarer un addon

```lua
Limule.Addon({
    id = "monaddon",          -- obligatoire : minuscules, chiffres, _
    name = "Mon Addon",       -- texte ou clé de traduction
    version = "1.0.0",        -- semver
    requires = "3.0",         -- version minimale de la lib ; plus ancienne : l'addon ne démarre pas, Santé le dit
    root = "monaddon",        -- dossier lua/<root>/{shared,server,client} (défaut : l'id)
    desc = "Une phrase.",     -- carte de l'addon dans le menu (texte ou clé)
    author = "Moi",
    icon = "flask",           -- icône Phosphor (phosphoricons.com) ; pièce de puzzle sinon
    recommends = { "reqwest" },                     -- conseils d'installation (Santé), voir page 11
    checks = function(d) d.Ok("Clé API définie") end, -- diagnostic (Santé), serveur
    product = "monaddon",     -- nom suivi pour les mises à jour (défaut : l'id)
})
```

Le fichier de déclaration va dans `lua/autorun/` avec le filet montré dans le [premier addon](Premier-addon#2-déclarer-laddon).

## Ordre de chargement

1. `shared/` (envoyé aux joueurs), puis `server/` sur le serveur ou `client/` chez le joueur.
2. Dans un dossier : fichiers triés par nom, puis les sous-dossiers. Préfixes `00_`, `10_`… pour fixer l'ordre.
3. Un fichier qui plante arrête l'addon (et lui seul) : son état passe à `failed`, Santé montre l'erreur et sa ligne.

La lib exécute elle-même les fichiers (et non `include`, qui avale les erreurs d'exécution) : c'est ce qui permet
d'arrêter proprement un addon cassé.

<a id="mode-dev"></a>

### Mode dev

`limule_dev 1` puis un changement de map : les fichiers passent par `include`, et GMod recharge un fichier dès
qu'il est sauvegardé. En échange, seule une erreur de syntaxe arrête un addon. Un admin peut aussi le basculer dans
Préférences > Développeur. `Limule.DevActive` dit s'il est en vigueur depuis le chargement. Santé et l'accueil le
signalent : à couper avant d'ouvrir le serveur aux joueurs.

## L'objet `A`

```lua
local A = Limule.GetAddon("monaddon")
```

Tout ce qui est sur `A` travaille **au nom de l'addon** : le préfixe `monaddon.` est ajouté tout seul.

| Partout | |
|---|---|
| `A.id`, `A.version`, `A.state` | `loading`, `loaded`, `failed`, `incompatible` |
| `A.log.info(...)` | journal au nom de l'addon (`info`, `warn`, `error`, `debug`) |
| `A.L("hello", vars)` | traduit `monaddon.hello` ([page 10](Traductions)) |
| `A.Error("expired", vars, opts)` | erreur `monaddon.expired` (voir plus bas) |
| `A.Name("ouvrir")` | `"monaddon.ouvrir"` (un nom déjà préfixé reste tel quel) |
| `A.Config({...})` | config de l'addon ([page 6](Config-et-preferences)) |
| `A.Net`, `A.Perm`, `A.Vars` | réseau, permissions, variables ([pages 3](Reseau-et-variables) et [4](Permissions)) |

| Serveur | |
|---|---|
| `A.DB`, `A.PlayerData`, `A.Secrets` | données ([page 5](Donnees)) |
| `A.Cmd(nom, spec)` | commande ([page 7](Commandes)) |
| `A.Doctor(fn)`, `A.Probe(id, spec)` | Santé ([page 11](Sante)) |

| Client | |
|---|---|
| `A.Settings` | préférences du joueur ([page 6](Config-et-preferences)) |

**Noms courts et noms complets.** Dans `A.Net`, `A.Perm`, `A.Vars`, un nom à soi reçoit le préfixe (`"ouvrir"` →
`monaddon.ouvrir`). Une permission *citée* (`perm = ...`, `to = "perm:..."`, `A.Perm.Has`) : un nom sans point est une
perm de l'addon, un nom avec un point est un nom complet gardé tel quel, pour citer celle d'un autre
(`"limule.admin"`).

## Cycle de vie

| Hook | Quand |
|---|---|
| `Limule.Loaded` | la lib est chargée |
| `Limule.Ready` | premier tick passé, base de données et config prêtes |
| `Limule.GameReady` | `InitPostEntity`, toujours après `Ready` |

```lua
Limule.OnReady(function() end)      -- tout de suite si c'est déjà passé
Limule.OnGameReady(function() end)
```

Un handler qui plante n'empêche pas les autres. Autres hooks : `Limule.AddonLoaded(addon)`, `Limule.AddonFailed(addon)`,
`Limule.LanguageChanged(lang)` (client), `Limule.PlayerReady(ply)` (le client a fini de charger),
`Limule.PlayerDataLoaded(ply)`, `Limule.PermsChanged(ply)`.

## Erreurs

Les callbacks de la lib reçoivent `(ok, ...)` ; en cas d'échec, `(false, err)` avec une `Limule.Error`.

```lua
Limule.Lang("monaddon", "fr", { error = { expired = "Lien expiré il y a {n} min." } })

local err = A.Error("expired", { n = 5 }, { retryable = false, data = { status = 410 } })
err.code          -- "monaddon.expired"
err:Message()     -- traduit via monaddon.error.expired
err:Message(ply)  -- dans la langue du joueur (serveur)
Limule.IsError(err)
Limule.Errors.From(texte)  -- un texte ou une trace devient une Limule.Error "limule.internal"
```

`Limule.Try(label, fn, ...)` appelle `fn` en protégé : une erreur est affichée avec sa trace et remonte dans Santé.

---

← [Premier addon](Premier-addon) · [Sommaire](Home) · [Réseau et variables](Reseau-et-variables) →
