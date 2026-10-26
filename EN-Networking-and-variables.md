# Networking and variables

## Messages

A message is **declared** once, in a shared file (both sides must know it), with a schema: the library writes,
reads and checks the data by itself.

```lua
-- shared/
local A = Limule.GetAddon("myaddon")

A.Net.Message("open", {                         -- becomes myaddon.open
    dir = "toClient",                           -- "toClient" (default), "toServer", "both"
    schema = { id = "u32", name = "str(64)", tags = { "list", "str(16)", 8 } },
    receive = function(data, ply) end,          -- data.id, data.name, data.tags
})

A.Net.Message("buy", {
    dir = "toServer",
    perm = "admin",                             -- myaddon.admin, checked before reading
    rate = 2,                                   -- messages per second and per player (default 10)
    schema = { item = "str(32)", n = "u8" },
    receive = function(data, ply) end,
})
```

```lua
A.Net.Send("open", ply, { id = 1, name = "x", tags = {} })   -- server -> a player (or a table of players)
A.Net.Broadcast("open", { id = 1, name = "x", tags = {} })    -- server -> everyone
A.Net.SendToServer("buy", { item = "apple", n = 2 })         -- client -> server
A.Net.Receive("open", function(data, ply) end)               -- if receive is not in the declaration
```

`Limule.Net.Message("myaddon.open", ...)`, `Limule.Net.Send(...)` etc. work too, with the full name.

### Types

| Type | |
|---|---|
| `bool` | |
| `u8 u16 u32`, `i8 i16 i32` | unsigned / signed integers |
| `f32 f64` | decimals (rejected if not finite) |
| `str(max)` | text, at most `max` bytes |
| `ent`, `player` | entity, player (rejected if not a valid player) |
| `vec`, `ang`, `color` | |
| `{ "list", type, max }` | list of at most `max` items |
| `{ field = type, ... }` | nested table |
| `?` suffix | optional value: `"u8?"` |

Without a schema, `data` is a function that writes (`net.Write...`) and `receive` reads by hand; `net.ReadTable` and
`net.ReadType` are refused for anything coming from a client.

### Security

For a message received from a client, before reading anything: size (`maxBytes`, 4096 by default), rate (`rate`),
permission (`perm`). Then the schema: type, length, finite values. A refused message is dropped. Past 50 refusals in
10 seconds: hook `Limule.NetAbuse(ply, name, reason)` (return `true` to prevent the kick), then kick
(convars `limule_net_abuse`, `limule_net_kick`).

A `toServer` message without `perm` is open to every player: sometimes on purpose, but check what you do with its
data. Rule: in a schema-less message coming from a client, **check the permission before decompressing, decoding JSON
or looping** (always give `util.Decompress` its max size). A refusal decided in the handler goes through
`Limule.Net.Reject(ply, name, reason)` so it counts towards the abuse limit like the others.

## Synced variables

A value kept by the server and copied to the players allowed to see it. Replaces NW2 (forbidden on GModStore).

```lua
-- shared/
A.Vars.Define("linked", { type = "bool", to = "owner", default = false })   -- myaddon.linked
A.Vars.Define("stock", { type = "u16", to = "perm:admin" })                 -- visible with myaddon.admin
```

| `to` | Who receives it |
|---|---|
| `"all"` (default) | everyone |
| `"owner"` | the player themselves (or the entity owner) |
| `"perm:<perm>"` | those with the permission; sent or cleared when their rank changes |

```lua
A.Vars.Set(ply, "linked", true)           -- server; ent = nil for a global variable
A.Vars.Get(ply, "linked")                 -- everywhere (the default if nothing arrived)
A.Vars.OnChange("linked", "myaddon", function(ent, old, new) end)
```

A table passed to `Set` is copied, and `Get` returns a copy on the server: to change a table variable, read it,
modify it and give it back to `Set` (modifying the table afterwards changes nothing). On the client, `Get` returns
the received value itself: do not modify it.

Changes made during the same tick are sent together, on the next tick. For a value changing every tick on many
entities, `ENT:NetworkVar` remains a better fit.

Hook `Limule.PlayerReady(ply)`: the player finished loading, you can send them messages.

---

← [The addon and its lifecycle](EN-Addon-and-lifecycle) · [Contents](EN-Home) · [Permissions](EN-Permissions) →
