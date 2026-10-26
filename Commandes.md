# Commandes (serveur)

Une commande se déclare une fois et existe au chat et en console, avec ses arguments lus et vérifiés.

```lua
A.Cmd("give", {
    help = "monaddon.cmd.give",               -- texte ou clé : affiché par !help
    args = {
        { name = "cible", type = "player" },
        { name = "montant", type = "int", default = 100 },   -- un défaut rend l'argument facultatif
    },
    perm = "monaddon.give",                   -- nil = tout le monde
    cooldown = 3,                             -- secondes, par joueur
    aliases = { "donner" },
    chat = { "mongive" },                     -- noms au chat ; absent = le nom et les alias, false = aucun
    console = true,                           -- true (défaut), "only" (console seulement) ou false (chat seulement)
    run = function(ctx, cible, montant)
        ctx.Reply({ "monaddon.given", { n = montant } })
    end,
})
```

- **Console** : `limule_<addon>_<nom>`, et un nom par alias. **Chat** : `!<nom>`, ou les noms de `chat` s'il est donné
  (préfixes réglés dans la config LimuleLib, « ! » par défaut). Guillemets pour un argument avec des espaces.
- **Types** : `string`, `number`, `int`, `bool`, `player` (SteamID, SteamID64, nom exact, sinon un morceau de nom s'il
  n'y en a qu'un), `steamid`, `rest` (tout le reste de la ligne).
- **`ctx`** : `ctx.ply` (nil en console serveur), `ctx.via` (`"chat"` ou `"console"`), `ctx.Reply(texte, type)`
  (notification au joueur, ou la console ; texte, clé ou `{ clé, vars }`).
- Un argument manquant ou invalide : la commande ne part pas, le joueur reçoit l'erreur et l'usage
  (`!give <cible> [montant]`).
- `!help` et `limule_help` listent ce que le joueur a le droit de lancer.

**Noms du chat.** `!code` ou `!link` sont des noms qu'un autre addon voudra aussi. Donne des noms propres à l'addon
(`chat = { "discordcode" }`) : un nom déjà pris reste au premier addon qui l'a déclaré, l'autre garde sa commande
console, et Santé signale le conflit.

---

← [Config et préférences](Config-et-preferences) · [Sommaire](Home) · [Notifications](Notifications) →
