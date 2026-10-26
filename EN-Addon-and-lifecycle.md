# The addon and its lifecycle

## Declaring an addon

```lua
Limule.Addon({
    id = "myaddon",           -- required: lowercase, digits, _
    name = "My Addon",        -- text or translation key
    version = "1.0.0",        -- semver
    requires = "3.0",         -- minimum library version; older: the addon does not start, Health says so
    root = "myaddon",         -- folder lua/<root>/{shared,server,client} (default: the id)
    desc = "One sentence.",   -- addon card in the menu (text or key)
    author = "Me",
    icon = "flask",           -- Phosphor icon (phosphoricons.com); a puzzle piece otherwise
    recommends = { "reqwest" },                     -- install tips (Health), see page 11
    checks = function(d) d.Ok("API key set") end,   -- diagnostics (Health), server
    product = "myaddon",      -- name tracked for updates (default: the id)
})
```

The declaration file goes in `lua/autorun/` with the safety net shown in the [first addon](EN-First-addon#2-declare-the-addon).

## Load order

1. `shared/` (sent to players), then `server/` on the server or `client/` on the player.
2. Within a folder: files sorted by name, then subfolders. Use `00_`, `10_`… prefixes to set the order.
3. A file that errors stops the addon (and only it): its state becomes `failed`, Health shows the error and its line.

The library runs the files itself (not with `include`, which swallows runtime errors): that is what lets it stop a
broken addon cleanly.

<a id="dev-mode"></a>

### Dev mode

`limule_dev 1` then a map change: files go through `include`, and GMod reloads a file as soon as it is saved. In
exchange, only a syntax error stops an addon. An admin can also toggle it in Preferences > Developer.
`Limule.DevActive` tells whether it has been active since loading. Health and the home page flag it: turn it off
before opening the server to players.

## The `A` object

```lua
local A = Limule.GetAddon("myaddon")
```

Everything on `A` acts **on behalf of the addon**: the `myaddon.` prefix is added for you.

| Everywhere | |
|---|---|
| `A.id`, `A.version`, `A.state` | `loading`, `loaded`, `failed`, `incompatible` |
| `A.log.info(...)` | logger named after the addon (`info`, `warn`, `error`, `debug`) |
| `A.L("hello", vars)` | translates `myaddon.hello` ([page 10](EN-Translations)) |
| `A.Error("expired", vars, opts)` | error `myaddon.expired` (see below) |
| `A.Name("open")` | `"myaddon.open"` (an already prefixed name is kept as is) |
| `A.Config({...})` | addon config ([page 6](EN-Config-and-settings)) |
| `A.Net`, `A.Perm`, `A.Vars` | networking, permissions, variables ([pages 3](EN-Networking-and-variables) and [4](EN-Permissions)) |

| Server | |
|---|---|
| `A.DB`, `A.PlayerData`, `A.Secrets` | data ([page 5](EN-Data)) |
| `A.Cmd(name, spec)` | command ([page 7](EN-Commands)) |
| `A.Doctor(fn)`, `A.Probe(id, spec)` | Health ([page 11](EN-Health)) |

| Client | |
|---|---|
| `A.Settings` | player settings ([page 6](EN-Config-and-settings)) |

**Short and full names.** In `A.Net`, `A.Perm`, `A.Vars`, a name you own gets the prefix (`"open"` → `myaddon.open`).
A *referenced* permission (`perm = ...`, `to = "perm:..."`, `A.Perm.Has`): a name without a dot is one of the
addon's perms, a name with a dot is a full name kept as is, to reference someone else's (`"limule.admin"`).

## Lifecycle

| Hook | When |
|---|---|
| `Limule.Loaded` | the library is loaded |
| `Limule.Ready` | first tick passed, database and config ready |
| `Limule.GameReady` | `InitPostEntity`, always after `Ready` |

```lua
Limule.OnReady(function() end)      -- right away if it already happened
Limule.OnGameReady(function() end)
```

A handler that errors does not stop the others. Other hooks: `Limule.AddonLoaded(addon)`, `Limule.AddonFailed(addon)`,
`Limule.LanguageChanged(lang)` (client), `Limule.PlayerReady(ply)` (the client finished loading),
`Limule.PlayerDataLoaded(ply)`, `Limule.PermsChanged(ply)`.

## Errors

Library callbacks receive `(ok, ...)`; on failure, `(false, err)` with a `Limule.Error`.

```lua
Limule.Lang("myaddon", "en", { error = { expired = "Link expired {n} min ago." } })

local err = A.Error("expired", { n = 5 }, { retryable = false, data = { status = 410 } })
err.code          -- "myaddon.expired"
err:Message()     -- translated through myaddon.error.expired
err:Message(ply)  -- in the player's language (server)
Limule.IsError(err)
Limule.Errors.From(text)   -- a text or a traceback becomes a Limule.Error "limule.internal"
```

`Limule.Try(label, fn, ...)` calls `fn` protected: an error is printed with its traceback and shows up in Health.

---

← [First addon](EN-First-addon) · [Contents](EN-Home) · [Networking and variables](EN-Networking-and-variables) →
