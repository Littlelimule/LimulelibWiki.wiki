# First addon

Let's build a real small addon end to end: **Welcome bonus**. On their first join, a player gets money (DarkRP or a
Pointshop). The amount is set in the menu, the `!bonus` command tells whether they already got it, and the Health tab
warns if the server has no currency at all.

What we use: `Limule.Addon`, translations, a config, player data, a command, a notification, a Health check.

## 1. Folders

```
garrysmod/addons/welcome/
└── lua/
    ├── autorun/
    │   └── welcome_loader.lua        -- the only file outside the addon folder
    └── welcome/
        ├── shared/
        │   ├── 00_lang.lua           -- loaded on both sides, first
        │   └── 10_config.lua
        └── server/
            └── 10_bonus.lua          -- server only
```

The library loads `shared/`, then `server/` (or `client/`), files sorted by name: `00_`, `10_` prefixes set the
order. No `include` or `AddCSLuaFile` to write, the library does it.

## 2. Declare the addon

```lua
-- lua/autorun/welcome_loader.lua

-- Safety net if the library is not loaded yet: the addon waits for it.
Limule = Limule or {}
if not Limule.Addon then
    Limule.Pending = Limule.Pending or {}
    function Limule.Addon(def) Limule.Pending[#Limule.Pending + 1] = def end
    hook.Add("Initialize", "Limule.Missing", function()
        if not Limule.Version then ErrorNoHalt("This addon requires Limule.\n") end
    end)
end

Limule.Addon({
    id = "welcome",                    -- lowercase, digits, _: prefix of everything the addon owns
    name = "Welcome bonus",
    version = "1.0.0",
    requires = "3.0",                  -- minimum library version
    desc = "A bonus on the first join.",
    author = "Me",
    icon = "gift",                     -- Phosphor icon of the addon card in the menu
})
```

Copy the safety net as is: it lets the addon load before or after the library.

## 3. Texts

```lua
-- lua/welcome/shared/00_lang.lua
Limule.Lang("welcome", "en", {
    given = "Welcome! You get {n} $.",
    already = "You already got your welcome bonus.",
    not_yet = "Your bonus comes as soon as your data is loaded.",
    cmd = { bonus = "Check whether you got your bonus" },
    cfg = { amount = "Amount", amount_desc = "Given once, on the first join." },
    doctor = { no_money = "No currency found", no_money_fix = "Install DarkRP or a Pointshop." },
})
Limule.Lang("welcome", "fr", {
    given = "Bienvenue ! Tu reçois {n} $.",
    already = "Tu as déjà reçu ta prime de bienvenue.",
    not_yet = "Ta prime arrive dès que tes données sont chargées.",
    cmd = { bonus = "Savoir si tu as reçu ta prime" },
    cfg = { amount = "Montant", amount_desc = "Donné une seule fois, à la première connexion." },
    doctor = { no_money = "Aucune monnaie trouvée", no_money_fix = "Installe DarkRP ou un Pointshop." },
})
```

Keys live under the addon id: `given` becomes `welcome.given`. Each player sees their own language.

## 4. The config

```lua
-- lua/welcome/shared/10_config.lua (shared: the menu must know the fields)
local A = Limule.GetAddon("welcome")

A.Config({
    name = "Welcome bonus",
    fields = {
        { key = "Amount", type = "int", default = 500, min = 0, max = 100000,
          name = "welcome.cfg.amount", desc = "welcome.cfg.amount_desc" },
    },
})
```

That's all: the field shows up in the menu (addon page, Configuration tab) for superadmins, with validation, change
history and saving on the server. `name` and `desc` are translation keys, translated when displayed.

## 5. Server code

```lua
-- lua/welcome/server/10_bonus.lua
local A = Limule.GetAddon("welcome")

-- A player's data is read from the database when they join: wait until it is there.
hook.Add("Limule.PlayerDataLoaded", "welcome", function(ply)
    if A.PlayerData.Get(ply, "got", false) then return end
    local amount = Limule.Config.Get("welcome", "Amount")
    local ok, err = Limule.Adapters.Give(ply, "money", amount)
    if not ok then
        A.log.warn("bonus not given to %s: %s", ply:Nick(), err:Message())
        return
    end
    A.PlayerData.Set(ply, "got", true)                     -- stored in the database, written in batches
    Limule.Notify(ply, { "welcome.given", { n = amount } }, Limule.NOTIFY.SUCCESS)
end)

-- !bonus in chat. console = false: no console command, it would have no player to answer.
A.Cmd("bonus", {
    help = "welcome.cmd.bonus",
    cooldown = 5,
    console = false,
    run = function(ctx)
        local got = A.PlayerData.Get(ctx.ply, "got", false)
        ctx.Reply(got and "welcome.already" or "welcome.not_yet")
    end,
})

-- Health: warn the admin if there is no currency.
A.Doctor(function(d)
    if #Limule.Adapters.Currencies() == 0 then
        d.Warn("welcome.doctor.no_money", nil, d.L("welcome.doctor.no_money_fix"))
    end
end)
```

Notes:

- `A` is the addon object: `A.PlayerData`, `A.Cmd`, `A.Doctor`, `A.log` already act "on behalf of" `welcome`.
- Notifications and command replies take a translation key, or `{ key, variables }`: each player reads it in their
  language.
- `Limule.Adapters.Give` finds the server's currency (DarkRP, Pointshop 1 or 2); it returns `false, error` if there
  is none.

## 6. Try it

1. Copy the folder into `garrysmod/addons/` and change map.
2. Server console: `limule_addons` lists addons and their state; `welcome` must be `loaded`.
3. Open the menu (`limule_menu`): the "Welcome bonus" card is on the home page; its page shows the config.
4. In chat: `!bonus`. `!help` (or `limule_help` in the console) lists the commands you can run.

While developing, `limule_dev 1` (then change map) reloads a file as soon as it is saved. Turn it off on a server
with players (see [page 2](EN-Addon-and-lifecycle#dev-mode)).

## Going further

- A network message between client and server: [Networking and variables](EN-Networking-and-variables).
- A permission for an admin command: [Permissions](EN-Permissions).
- Your own database table: [Data](EN-Data).

---

[Contents](EN-Home) · [The addon and its lifecycle](EN-Addon-and-lifecycle) →
