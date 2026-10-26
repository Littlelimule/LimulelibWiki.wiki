# Commands (server)

A command is declared once and exists in chat and in the console, with its arguments parsed and checked.

```lua
A.Cmd("give", {
    help = "myaddon.cmd.give",                -- text or key: shown by !help
    args = {
        { name = "target", type = "player" },
        { name = "amount", type = "int", default = 100 },    -- a default makes the argument optional
    },
    perm = "myaddon.give",                    -- nil = everyone
    cooldown = 3,                             -- seconds, per player
    aliases = { "donate" },
    chat = { "mygive" },                      -- chat names; missing = the name and aliases, false = none
    console = true,                           -- true (default), "only" (console only) or false (chat only)
    run = function(ctx, target, amount)
        ctx.Reply({ "myaddon.given", { n = amount } })
    end,
})
```

- **Console**: `limule_<addon>_<name>`, plus one name per alias. **Chat**: `!<name>`, or the `chat` names if given
  (prefixes set in the LimuleLib config, "!" by default). Quote an argument that has spaces.
- **Types**: `string`, `number`, `int`, `bool`, `player` (SteamID, SteamID64, exact name, otherwise a piece of a name if
  only one player matches), `steamid`, `rest` (the rest of the line).
- **`ctx`**: `ctx.ply` (nil from the server console), `ctx.via` (`"chat"` or `"console"`), `ctx.Reply(text, kind)`
  (notification to the player, or the console; text, key or `{ key, vars }`).
- A missing or invalid argument: the command does not run, the player gets the error and the usage
  (`!give <target> [amount]`).
- `!help` and `limule_help` list what the player is allowed to run.

**Chat names.** `!code` or `!link` are names another addon will want too. Give names specific to your addon
(`chat = { "discordcode" }`): a name already taken stays with the first addon that declared it, the other keeps its
console command, and Health reports the clash.

---

← [Config and settings](EN-Config-and-settings) · [Contents](EN-Home) · [Notifications](EN-Notifications) →
