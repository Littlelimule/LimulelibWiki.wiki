# Premier addon

On construit un vrai petit addon de bout en bout : **Prime de bienvenue**. À sa première connexion, un joueur reçoit
de l'argent (DarkRP ou un Pointshop). Le montant se règle dans le menu, la commande `!bonus` dit s'il l'a déjà reçue,
et l'onglet Santé prévient s'il n'y a aucune monnaie sur le serveur.

Ce qu'on utilise : `Limule.Addon`, une traduction, une config, des données joueur, une commande, une notification,
une vérification de Santé.

## 1. Les dossiers

```
garrysmod/addons/bienvenue/
└── lua/
    ├── autorun/
    │   └── bienvenue_loader.lua      -- le seul fichier hors du dossier de l'addon
    └── bienvenue/
        ├── shared/
        │   ├── 00_lang.lua           -- chargé des deux côtés, en premier
        │   └── 10_config.lua
        └── server/
            └── 10_bonus.lua          -- serveur seulement
```

La lib charge `shared/` puis `server/` (ou `client/`), fichiers triés par nom : les préfixes `00_`, `10_` fixent
l'ordre. Pas de `include` ni d'`AddCSLuaFile` à écrire, la lib s'en charge.

## 2. Déclarer l'addon

```lua
-- lua/autorun/bienvenue_loader.lua

-- Filet si la lib n'est pas encore chargée : l'addon attend qu'elle arrive.
Limule = Limule or {}
if not Limule.Addon then
    Limule.Pending = Limule.Pending or {}
    function Limule.Addon(def) Limule.Pending[#Limule.Pending + 1] = def end
    hook.Add("Initialize", "Limule.Missing", function()
        if not Limule.Version then ErrorNoHalt("This addon requires Limule.\n") end
    end)
end

Limule.Addon({
    id = "bienvenue",                  -- minuscules, chiffres, _ : préfixe de tout ce qui appartient à l'addon
    name = "Prime de bienvenue",
    version = "1.0.0",
    requires = "3.0",                  -- version minimale de la lib
    desc = "Une prime à la première connexion.",
    author = "Moi",
    icon = "gift",                     -- icône Phosphor de la carte dans le menu
})
```

Le filet du début est à recopier tel quel : il permet à l'addon de se charger avant ou après la lib.

## 3. Les textes

```lua
-- lua/bienvenue/shared/00_lang.lua
Limule.Lang("bienvenue", "fr", {
    given = "Bienvenue ! Tu reçois {n} $.",
    already = "Tu as déjà reçu ta prime de bienvenue.",
    not_yet = "Ta prime arrive dès que tes données sont chargées.",
    cmd = { bonus = "Savoir si tu as reçu ta prime" },
    cfg = { amount = "Montant", amount_desc = "Donné une seule fois, à la première connexion." },
    doctor = { no_money = "Aucune monnaie trouvée", no_money_fix = "Installe DarkRP ou un Pointshop." },
})
Limule.Lang("bienvenue", "en", {
    given = "Welcome! You get {n} $.",
    already = "You already got your welcome bonus.",
    not_yet = "Your bonus comes as soon as your data is loaded.",
    cmd = { bonus = "Check whether you got your bonus" },
    cfg = { amount = "Amount", amount_desc = "Given once, on the first join." },
    doctor = { no_money = "No currency found", no_money_fix = "Install DarkRP or a Pointshop." },
})
```

Les clés sont rangées sous l'id de l'addon : `given` devient `bienvenue.given`. Chaque joueur voit sa langue.

## 4. La config

```lua
-- lua/bienvenue/shared/10_config.lua (partagé : le menu doit connaître les champs)
local A = Limule.GetAddon("bienvenue")

A.Config({
    name = "Prime de bienvenue",
    fields = {
        { key = "Amount", type = "int", default = 500, min = 0, max = 100000,
          name = "bienvenue.cfg.amount", desc = "bienvenue.cfg.amount_desc" },
    },
})
```

C'est tout : le champ apparaît dans le menu (page de l'addon, onglet Configuration) pour les superadmins, avec
validation, historique des changements et enregistrement sur le serveur. `name` et `desc` sont des clés de
traduction, traduites à l'affichage.

## 5. Le code serveur

```lua
-- lua/bienvenue/server/10_bonus.lua
local A = Limule.GetAddon("bienvenue")

-- Les données d'un joueur sont lues en base à son arrivée : on attend qu'elles soient là.
hook.Add("Limule.PlayerDataLoaded", "bienvenue", function(ply)
    if A.PlayerData.Get(ply, "got", false) then return end
    local amount = Limule.Config.Get("bienvenue", "Amount")
    local ok, err = Limule.Adapters.Give(ply, "money", amount)
    if not ok then
        A.log.warn("prime non donnée à %s : %s", ply:Nick(), err:Message())
        return
    end
    A.PlayerData.Set(ply, "got", true)                     -- gardé en base, écrit par lots
    Limule.Notify(ply, { "bienvenue.given", { n = amount } }, Limule.NOTIFY.SUCCESS)
end)

-- !bonus au chat. console = false : pas de commande console, elle n'aurait pas de joueur à qui répondre.
A.Cmd("bonus", {
    help = "bienvenue.cmd.bonus",
    cooldown = 5,
    console = false,
    run = function(ctx)
        local got = A.PlayerData.Get(ctx.ply, "got", false)
        ctx.Reply(got and "bienvenue.already" or "bienvenue.not_yet")
    end,
})

-- Santé : prévenir l'admin s'il n'y a aucune monnaie.
A.Doctor(function(d)
    if #Limule.Adapters.Currencies() == 0 then
        d.Warn("bienvenue.doctor.no_money", nil, d.L("bienvenue.doctor.no_money_fix"))
    end
end)
```

À noter :

- `A` est l'objet de l'addon : `A.PlayerData`, `A.Cmd`, `A.Doctor`, `A.log` sont déjà « au nom de » `bienvenue`.
- Les notifications et les réponses de commande acceptent une clé de traduction, ou `{ clé, variables }` : chaque
  joueur la lit dans sa langue.
- `Limule.Adapters.Give` trouve la monnaie du serveur (DarkRP, Pointshop 1 ou 2) ; il renvoie `false, erreur`
  s'il n'y en a pas.

## 6. Essayer

1. Copie le dossier dans `garrysmod/addons/` et change de map.
2. Console serveur : `limule_addons` liste les addons et leur état ; `bienvenue` doit être `loaded`.
3. Ouvre le menu (`limule_menu`) : la carte « Prime de bienvenue » est sur l'accueil ; sa page montre la config.
4. Au chat : `!bonus`. `!help` (ou `limule_help` en console) liste les commandes que tu peux lancer.

Pendant le développement, `limule_dev 1` (puis changer de map) recharge un fichier dès qu'on le sauvegarde.
À couper sur un serveur de joueurs (voir [page 2](Addon-et-cycle-de-vie#mode-dev)).

## Pour aller plus loin

- Un message réseau entre le client et le serveur : [Réseau et variables](Reseau-et-variables).
- Une permission pour une commande d'admin : [Permissions](Permissions).
- Une table à soi en base : [Données](Donnees).

---

[Sommaire](Home) · [L'addon et son cycle de vie](Addon-et-cycle-de-vie) →
