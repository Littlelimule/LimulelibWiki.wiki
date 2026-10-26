# Config and settings

Two different things:

- the addon **config**, set by admins for the whole server, edited in the menu;
- each player's **settings**, kept on their PC.

## Config

Declare it in a **shared file** (the player's menu must know the fields).

```lua
A.Config({
    name = "My Addon",
    perm = "myaddon.config",                  -- default "<addon>.config" (superadmin), declared automatically
    bind = MyAddon.Config,                    -- optional: values copied here on every change
    fields = {
        { key = "Title", type = "string", max = 32, client = true },          -- sent to every player
        { key = "Points", type = "int", default = 450, min = 0, max = 1000,  -- stays on the server
          validate = function(v) if v % 10 ~= 0 then return "multiple of 10" end end },
        { key = "ApiKey", type = "string", secret = true },                    -- secret, never sent
    },
    onApply = function(values, changed) end,
})

Limule.Config.Get("myaddon", "Points")
```

### Field types

| Type | Value |
|---|---|
| `int`, `float` | number (`min`, `max`, `step`, `decimals`; a `float` with `min` and `max` becomes a slider) |
| `bool` | toggle |
| `string`, `text` | one-line (`max`) / multi-line (`lines`) text |
| `choice` | one of `choices` (`labels` for the labels, `options = function()` for a computed list) |
| `list`, `strlist` | list of tables / of strings |
| `map`, `levelmap`, `pickmap` | key → value tables |
| `custom` | `panel = function(parent) return pnl end` |

### For the menu editor

`name` (label), `desc` (help under the name), `category` (collapsible section), `placeholder`, `format(v)` (slider
text). Labels: a text, a translation key or `{ "key", vars }`, translated when displayed ([page 10](EN-Translations)).

### What the library does

- **Where values live**: on the server only by default; `client = true` sends them to players; `secret = true`
  stores them with the secrets ([page 5](EN-Data#secrets)), shown masked in the editor.
- **Validation** on the server (`min`, `max`, `validate`), error message shown on the field.
- **Saving**: the editor collects changes and saves them together; merged field by field, with a conflict reported
  if someone changed the same field in the meantime.
- **History**: console and table `limule_config_log` (last 100 entries per config), History tab.
- **Server console**: `limule_config <id>`, `limule_config_set <id> <key> <value>`, `limule_config_history <id>`.

## Player settings (client)

```lua
-- client/ (or shared/: only the client has them)
A.Settings.Define("sound", { type = "bool", default = true, name = "Sounds", desc = "...",
    onChange = function(new, old) end })          -- convar limule_myaddon_sound

A.Settings.Get("sound")
A.Settings.Set("sound", false)
```

Types: `bool`, `int`, `float` (`min`, `max`), `string` (`max`), `choice` (`choices`, `labels`). Saved by GMod. Shown in
the menu (Preferences, one section per addon) and in Q > Options > LimuleLib.

---

← [Data (server)](EN-Data) · [Contents](EN-Home) · [Commands (server)](EN-Commands) →
