# Health (server)

The Health tab of the menu (perm `limule.admin`) tells the admin what works and what does not, and what to do.

## Checks

```lua
A.Doctor(function(d)
    if key == "" then
        d.Bad("myaddon.doctor.no_key", d.L("myaddon.doctor.no_key_detail"), d.L("myaddon.doctor.no_key_fix"))
    else
        d.Ok("myaddon.doctor.key_ok")
    end
end)
```

- `d.Ok`, `d.Info`, `d.Warn`, `d.Bad(title, detail, fix)`.
- Title, detail and fix: text, key or `{ key, vars }`, translated on the side of the admin looking, in their language.
  `d.L(key, vars)` is shorthand for `{ key, vars }`: it does not translate right away, so do not concatenate its
  result with another text.
- Checks run each time Health is opened: keep them fast. Anything going over the network belongs in a probe.

You can also pass the function as `Limule.Addon({ checks = function(d) ... end })`.

## Probes

An online check run in the background; Health shows its last result and when it ran, "Run again" redoes it.

```lua
local webhook = A.Probe("webhook", {
    run = function(done)
        Limule.HTTP.Get(URL, function(ok, res) done(ok, not ok and res:Message() or nil) end)
    end,
    every = 300,                              -- seconds; without every: at startup and on demand
    config = { "WebhookURL" },                -- runs again when this field of the addon config changes
    when = function() return C.WebhookURL ~= "" end,   -- false: not applicable, nothing in Health
    onChange = function(ok) end,              -- the state flipped
})

A.Doctor(function(d)
    d.Probe(webhook, { ok = "Webhook reachable", bad = "Webhook unreachable", fix = "Check the URL.",
                      level = "warn", note = "Messages are still queued." })
end)
-- webhook.ok (nil until it answers), webhook.detail, webhook.at, webhook:Run()
```

## The rest of Health

- **Library diagnostics**: database, migrations, failed addons, admin mod, fonts, dev mode. Console: `limule_doctor`.
- **Lua errors** of Limule addons (server, clients, and those caught by `Limule.Try`), grouped, with their traceback.
  Hook `Limule.LuaError(group)`.
- **Install tips**: `recommends` of `Limule.Addon`, with a known module (`reqwest`, `chttp`, `mysqloo`, `adminmod`,
  `darkrp`) or a table `{ id, name, desc, url, detect }`. Only shown when missing.
- **Activity**: config changes and events (failed addon, migration, kick for network abuse, permission changed).
  `Limule.Activity.Add({ text = "key", vars = {}, level = "warn" })`.

## Measuring what the library costs

`limule_perf` (server console, or an admin with `limule.admin`) measures for 60 s (`limule_perf 30`: 30 s,
`limule_perf stop`: stop now), then prints to the console the time spent in the library and each addon: total,
average per tick, worst tick, and the 15 heaviest points. Outside a measurement, nothing is timed.

Measured: hooks (the library's and addons', recognised by their file), `Limule.Net` messages, SQLite queries and
MySQL replies, HTTP replies, timers of the library and of `Limule.Async`. For a timer of your own:

```lua
timer.Create("MyAddon.Poll", 30, 0, Limule.Perf.Wrap("timer", "MyAddon.Poll", function() ... end))
```

---

← [Translations](EN-Translations) · [Contents](EN-Home) · [HTTP, adapters, tools](EN-HTTP-adapters-tools) →
