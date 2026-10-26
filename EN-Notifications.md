# Notifications

```lua
-- Server: to a player, a list, or Limule.Notify.All
Limule.Notify(ply, { "myaddon.linked", { name = ply:Nick() } }, Limule.NOTIFY.SUCCESS)
Limule.Notify(Limule.Notify.All, "Restart in 5 min", Limule.NOTIFY.WARN, 0, { id = "restart" })

-- Client: for the local player
Limule.Notify.Show("Copied", Limule.NOTIFY.SUCCESS, 3)
```

- **Target** (server): a player, a table of players, a `CRecipientFilter` or `Limule.Notify.All`. At most 10
  notifications per second and per player. On the client, `Limule.Notify(...)` ignores the target and shows locally.
- **Kinds**: `INFO`, `SUCCESS`, `WARN`, `ERROR`, `LOADING` ("in progress", the icon pulses).
- **Duration**: missing = by kind (5, 5, 7, 8 s; `LOADING` stays until `Limule.Notify.Clear(id)`); `0` = stays.
- **`id`**: a notification with the same id replaces the previous one (a progress, a status).
- **Text**: a text, a translation key or `{ key, vars }`, read in each player's language.

## Actions

Up to 4 buttons under the text:

```lua
Limule.Notify(ply, "Link refused", Limule.NOTIFY.ERROR, nil, {
    actions = {
        { label = "Retry", cmd = "limule_limdiscord_link" },       -- a limule_* command (its perms apply)
        { label = "Health", menu = "health" },                     -- opens the menu on that page (or { "addon", "myaddon" })
        { label = "Help", url = "https://..." },
        { label = "Later", reply = "later" },                      -- reply sent back to the server
    },
    onReply = function(p, reply) end,                              -- and the hook Limule.NotifyReply(ply, id, reply)
})
```

On the client, an action can also be `{ label, run = function() end }`.

## On screen

One-line pills in the top right. Mouse over (cursor visible): the pill expands to show the full text, the buttons and
a close cross, and its timer stops. A notification under the mouse is never removed; while the mouse is over the
stack, none expires. More than 3 at once: the others fold into "+N". One sound per kind, following the player's sound
settings.

Player option `limule_notify_legacy 1`: GMod notifications use this style too.

---

← [Commands (server)](EN-Commands) · [Contents](EN-Home) · [Interface (client)](EN-Interface) →
