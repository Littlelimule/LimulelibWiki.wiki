# Data (server)

## The database

The engine is chosen in `data/limule/db.json` (created on first start): `"backend": "sqlite"` (default) or
`"mysql"` (requires the gmsv_mysqloo module). Both behave the same: **always asynchronous**, values returned as
strings, `NULL` = missing.

```lua
local A = Limule.GetAddon("myaddon")

A.DB.Migrate({
    [1] = "CREATE TABLE IF NOT EXISTS myaddon_x (sid TEXT PRIMARY KEY, n INTEGER)",
    [2] = "ALTER TABLE myaddon_x ADD COLUMN note TEXT",
})

A.DB.Query("SELECT * FROM myaddon_x WHERE sid = ?", { sid }, function(ok, rows, info)
    if not ok then return A.log.error(rows:Message()) end  -- on failure, rows is the error
    for _, r in ipairs(rows) do print(r.sid, tonumber(r.n)) end
end)

A.DB.Upsert("myaddon_x", { sid = sid, n = 4 }, { "sid" }, cb)                   -- insert or update
A.DB.Transaction({ { "INSERT ...", { ... } }, { "UPDATE ...", { ... } } }, cb)  -- all or nothing
```

- **`?` parameters**: always pass values through `?`, never by pasting them into the SQL. The library escapes them;
  a mismatching number of `?` is refused.
- **`info`**: `info.lastInsertId`, `info.affected` (after a `SELECT` read, `affected` is 0).
- **`"NULL"` text**: on SQLite, GMod returns a `NULL` as the string `"NULL"`; a text value that is exactly `"NULL"`
  (a nickname, say) therefore comes back missing. Encode such text (JSON) if it matters.
- **Migrations**: applied at startup, one step at a time, version kept in `limule_schema`. A failing step blocks the
  queries of **that** addon (`limule.db.blocked`), the others keep going. On MySQL, a `CREATE` or `ALTER` cannot be
  rolled back: write replayable steps (`IF NOT EXISTS`).
- **Prefix**: name your tables `<addon>_...` so they never clash with another addon's.
- **On server shutdown**: the SQLite queue is flushed, pending MySQL queries are awaited.

GMod ships **SQLite 3.26**: no `RETURNING` (use `info.lastInsertId`), no `ALTER TABLE ... DROP COLUMN` (rebuild the
table), no generated columns. `ON CONFLICT ... DO UPDATE` (Upsert) and window functions work.

## Player data

A small key / value store per player and per addon, without writing SQL: loaded when the player joins, read from
memory, written to the database in batches.

```lua
A.PlayerData.Get(ply, "coins", 0)       -- 0 if nothing is stored
A.PlayerData.Set(ply, "coins", 42)      -- anything JSON can hold: numbers, strings, booleans, tables
A.PlayerData.IsLoaded(ply)
```

Before loading, `Get` returns the default: for an important decision, wait for the hook
`Limule.PlayerDataLoaded(ply)` (see the [first addon](EN-First-addon#5-server-code)).

## Secrets

API keys, tokens: stored in `data/limule/secrets/<addon>.json`, **never sent** to players.

```lua
A.Secrets.Get("api_key")
A.Secrets.Set("api_key", "...")
```

A config field with `secret = true` ([page 6](EN-Config-and-settings)) goes through here and is edited in the menu
without ever being shown.

## Files

```lua
Limule.Files.ReadJSON("myaddon/x.json", {})       -- data/myaddon/x.json, or the default if missing / unreadable
Limule.Files.WriteJSON("myaddon/x.json", tbl)     -- true / false
```

Atomic writes: a temporary file, then a swap. A crash halfway leaves the old file, never a JSON cut in half. Paths are
relative to `data/`, without `..`.

---

← [Permissions](EN-Permissions) · [Contents](EN-Home) · [Config and settings](EN-Config-and-settings) →
