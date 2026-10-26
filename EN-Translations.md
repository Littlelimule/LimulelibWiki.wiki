# Translations

```lua
-- shared/: the addon's texts, stored under its id
Limule.Lang("myaddon", "en", { hello = "Hi {name}!", cmd = { give = "Give money" } })
Limule.Lang("myaddon", "fr", { hello = "Salut {name} !", cmd = { give = "Donner de l'argent" } })

Limule.L("myaddon.hello", { name = "Gael" })   -- "Hi Gael!"
A.L("hello", { name = "Gael" })                -- same thing, prefix added
Limule.L("myaddon.hello", vars, ply)           -- server: in that player's language
```

- Nested tables become dotted keys: `cmd.give` → `myaddon.cmd.give`.
- `{variable}` is replaced; a missing variable is left as is.
- A key missing in the requested language falls back to its base language (`fr-ca` → `fr`), then English, then the
  key itself (a debug message with `limule_debug 1`).

## Plurals

```lua
Limule.Lang("myaddon", "en", { errors_one = "{n} error", errors_many = "{n} errors" })
Limule.Lang("myaddon", "ru", { errors_one = "{n} ошибка", errors_few = "{n} ошибки", errors_many = "{n} ошибок" })

Limule.Plural("myaddon.errors", n)              -- picks the form for the language, {n} filled in
Limule.Plural("myaddon.errors", n, vars, ply)   -- server: in that player's language
UI.Plural("home.issues", n)                     -- library texts (limule.ui.*)
```

| Form | When |
|---|---|
| `_one` | singular: 1 (in French also 0: "0 erreur") |
| `_few` | "few", only in some languages: in Russian 2 to 4, 22 to 24… (but not 12 to 14) |
| `_many` | everything else |

A language without `_few` (English, French…) only needs `_one` and `_many`. Known rules: French, Russian,
Ukrainian, Belarusian; other languages use "1 = singular, everything else = plural".

## Which language

- **Player**: `limule_lang` if they chose one (the badge on their avatar in the menu, or Preferences), otherwise their
  game's language. Client hook `Limule.LanguageChanged(lang)`.
- **Server**: `limule_sv_lang` (`en` by default), for logs and the console.

## Declared labels

Wherever an addon **declares** a text shown later (addon name and description, config fields, settings, permissions,
Health titles, command help), you can give:

- a text: `"My Addon"`;
- a translation key: `"myaddon.cfg.points"`;
- a key and its variables: `{ "myaddon.cfg.url_desc", { url = URL } }`;
- a text per language: `{ fr = "Nouveau", en = "New" }` (its base language, then English as fallback).

A variable can itself need translating: `{ "myaddon.failed", { name = { "myaddon.name" } } }` (a table used as a
variable is translated first, like a label).

They are translated **when displayed**, in each person's language (`Limule.Text(v, target)`). Do not call `L()` at
load time for these fields: a player switching language would keep the old one.

The menu (`limule_menu`) translates everything **on the player's side**, server data included: the server sends keys,
and a language change redraws the page at once. Language files therefore belong in `shared/`: texts declared in a
server file would never reach players (the library says so in the console).

Notifications and command replies also take a key or `{ key, vars }`, translated for each player.

---

← [Interface (client)](EN-Interface) · [Contents](EN-Home) · [Health (server)](EN-Health) →
