# HTTP, adapters, tools

## HTTP (server)

```lua
Limule.HTTP.Get("https://api.example/x", function(ok, res, failed)
    if not ok then print(res:Message()) return end   -- res = Limule.Error, failed = the response if any
    PrintTable(res.data)                              -- res = { code, body, data (decoded JSON), headers }
end)

Limule.HTTP.Request({
    method = "POST", url = "...",
    json = { a = 1 },                                 -- or form = { ... } (x-www-form-urlencoded), or body
    headers = { Authorization = "Bearer x" },
}, cb)
```

- Goes through gmsv_reqwest if installed, otherwise CHTTP, otherwise GMod's `HTTP()` (warning in Health: some headers,
  such as `Authorization` to Discord, do not go through).
- 429: retried after the requested delay. 5xx and network errors: retried if `idempotent` (true by default for GET).
  4 requests at a time. `Limule.HTTP.URLEncode(s)`.
- Error messages and logs show the URL only without credentials, query or fragment, with long path segments
  (Discord webhook token, Telegram bot token) replaced by `***`: `Limule.HTTP.SafeURL(url)`.

## Adapters (server)

One way to talk to admin mods and currencies, whatever the server runs.

```lua
local Ad = Limule.Adapters
Ad.SetGroup(ply, "vip")              -- SAM, ULX; otherwise until disconnect (hook Limule.SetGroup to take over)
Ad.GetGroup(ply)
Ad.Give(ply, "money", 500)           -- "money" (DarkRP), "ps1", "ps2", "ps2premium"; returns true, or false and the error
Ad.Balance(ply, "money")
Ad.Currencies()                      -- currencies present on this server
Ad.JobName(ply)
```

Add more: `Ad.RegisterAdmin(id, { detect, set, get })`, `Ad.RegisterCurrency(id, { detect, give, balance })`.

## Tools

| | |
|---|---|
| `Limule.Log(tag)` | `info`, `warn`, `error`, `debug` (`limule_debug 1`, or a list of tags) |
| `Limule.Try(label, fn, ...)` | protected call, error printed with its traceback and reported in Health |
| `Limule.String` | `Template`, `Len`, `Truncate`, `Sanitize`, `Upper`, `Lower`, `Fold`, `FindPlain` |
| `Limule.Table` | `SortedKeys`, `Flatten`, `DeepEqual` |
| `Limule.Async` | `Next`, `Debounce`, `Throttle`, `SingleFlight`, `Retry` (callbacks `(ok, ...)`) |
| `Limule.Semver` | `Parse`, `Compare`, `AtLeast` |
| `Limule.Files` | `ReadJSON`, `WriteJSON` (atomic) |

`Limule.Async.Retry` stops right away on an error that is not `retryable`.

## Updates and news

Read from the public repository [limule-versions](https://github.com/Littlelimule/limule-versions) at startup, then
every 6 h. An addon is tracked under its id (or `product = "..."` in `Limule.Addon`). Admins see new versions in the
menu (Updates page) and get a notification when they arrive.

## Library commands

| | |
|---|---|
| `limule_menu` | opens the menu (client) |
| `limule_addons` / `limule_addons_cl` | addons and their state (server / client) |
| `limule_doctor` | diagnostics in the console (server) |
| `limule_help` | the addon commands the player can run |
| `limule_dev` | dev mode (server, takes effect on map change) |
| `limule_config`, `limule_config_set`, `limule_config_history` | config from the console (server) |

---

← [Health (server)](EN-Health) · [Contents](EN-Home)
