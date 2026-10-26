# Installation

## The lib

LimuleLib is free. Two ways to install it:

- **Workshop (recommended)**: add the LimuleLib addon to your server's Workshop collection. Players then get the
  menu's fonts and sounds.
- **By hand**: copy the `limule` folder into `garrysmod/addons/`. Still add the Workshop addon to the collection,
  otherwise players don't get the fonts (text falls back to another font).

Change map (or restart). In the server console, `limule_doctor` prints the lib's diagnostics.

## A Limule addon

1. Copy the addon's folder into `garrysmod/addons/`, next to the lib.
2. For a paid addon, also install **Limule License** (free), then follow
   [Activating a licence](EN-Activating-a-licence).
3. Change map. `limule_addons` in the server console lists the addons and their state: `loaded` means all is well.

Load order doesn't matter: an addon that arrives before the lib waits for it.

| State | Meaning |
|---|---|
| `loaded` | loaded |
| `loading` | loading |
| `failed` | a file crashed: the Health tab shows the error and its line |
| `incompatible` | the lib is too old for this addon: update it |

## Recommended modules

These are binary modules (`.dll`) that go in `garrysmod/lua/bin/`. The Health tab tells you which ones the installed
addons are missing.

| Module | Why |
|---|---|
| [gmsv_reqwest](https://github.com/WilliamVenner/gmsv_reqwest) | Reliable web requests. Without it, the lib falls back to CHTTP or GMod's `HTTP()`, which lets less through (some headers to Discord, for instance). Recommended for the licence and for addons that talk to Discord. |
| [gmsv_mysqloo](https://github.com/FredyH/MySQLOO) | Only if you want a MySQL database instead of SQLite. |

## Database

By default everything lives in the server's SQLite database (`sv.db`): nothing to do.

For MySQL, install `gmsv_mysqloo`, then edit `garrysmod/data/limule/db.json` (created on first start) and restart the
server:

```json
{
  "backend": "mysql",
  "mysql": { "host": "127.0.0.1", "port": 3306, "user": "gmod", "password": "...", "database": "gmod" }
}
```

If MySQL goes down, the lib doesn't switch back to SQLite (the data would be split in two): queries wait for the
connection to come back.

## Admin mod

ULX, SAM, sAdmin and other CAMI-compatible admin mods are detected on their own: Limule addons' permissions show up
there with their minimum rank, and are set there. Without an admin mod, a superadmin sets them in the lib's menu (see
[The in-game menu](EN-In-game-menu#permissions)).

## Language

Each player sees the menu in their game's language, or the one they pick in the menu. Server console messages follow
`limule_sv_lang` (`en` by default; `fr`, `ru`…).
