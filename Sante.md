# Santé (serveur)

L'onglet Santé du menu (perm `limule.admin`) dit à l'admin ce qui va et ce qui coince, avec quoi faire.

## Vérifications

```lua
A.Doctor(function(d)
    if cle == "" then
        d.Bad("monaddon.doctor.no_key", d.L("monaddon.doctor.no_key_detail"), d.L("monaddon.doctor.no_key_fix"))
    else
        d.Ok("monaddon.doctor.key_ok")
    end
end)
```

- `d.Ok`, `d.Info`, `d.Warn`, `d.Bad(titre, détail, à faire)`.
- Titre, détail et correction : texte, clé ou `{ clé, vars }`, traduits chez l'admin qui regarde, dans sa langue.
  `d.L(clé, vars)` est un raccourci pour `{ clé, vars }` : il ne traduit pas tout de suite, ne colle donc pas son
  résultat à un autre texte.
- Les vérifications tournent à chaque ouverture de Santé : elles doivent être rapides. Ce qui passe par le réseau va
  dans une sonde.

On peut aussi passer la fonction dans `Limule.Addon({ checks = function(d) ... end })`.

## Sondes

Une vérification en ligne lancée en fond ; Santé affiche son dernier résultat et son heure, « Relancer » la refait.

```lua
local webhook = A.Probe("webhook", {
    run = function(done)
        Limule.HTTP.Get(URL, function(ok, res) done(ok, not ok and res:Message() or nil) end)
    end,
    every = 300,                              -- secondes ; sans every : au démarrage et à la demande
    config = { "WebhookURL" },                -- repasse quand ce champ de la config de l'addon change
    when = function() return C.WebhookURL ~= "" end,   -- faux : sans objet, rien dans Santé
    onChange = function(ok) end,              -- l'état a basculé
})

A.Doctor(function(d)
    d.Probe(webhook, { ok = "Webhook joignable", bad = "Webhook injoignable", fix = "Vérifie l'URL.",
                      level = "warn", note = "Les messages partent quand même en file." })
end)
-- webhook.ok (nil tant qu'elle n'a pas répondu), webhook.detail, webhook.at, webhook:Run()
```

## Le reste de Santé

- **Diagnostic de la lib** : base, migrations, addons en échec, admin mod, polices, mode dev. Console :
  `limule_doctor`.
- **Erreurs Lua** des addons Limule (serveur, clients, et celles attrapées par `Limule.Try`), regroupées, avec leur
  trace. Hook `Limule.LuaError(groupe)`.
- **Conseils d'installation** : `recommends` de `Limule.Addon`, avec un module connu (`reqwest`, `chttp`, `mysqloo`,
  `adminmod`, `darkrp`) ou une table `{ id, name, desc, url, detect }`. Affichés seulement s'ils manquent.
- **Activité** : changements de config et événements (addon en échec, migration, kick pour abus réseau, perm changée).
  `Limule.Activity.Add({ text = "clé", vars = {}, level = "warn" })`.

## Mesurer ce que coûte la lib

`limule_perf` (console du serveur, ou un admin `limule.admin`) mesure pendant 60 s (`limule_perf 30` : 30 s,
`limule_perf stop` : arrête tout de suite), puis affiche en console le temps passé dans la lib et chaque addon : total,
moyenne par tick, pire tick, et les 15 points les plus lourds. Hors mesure, rien n'est chronométré.

Sont mesurés les hooks (ceux de la lib et des addons, reconnus à leur fichier), les messages `Limule.Net`, les
requêtes SQLite et les réponses MySQL, les réponses HTTP, les minuteries de la lib et de `Limule.Async`. Pour une
minuterie à soi :

```lua
timer.Create("MonAddon.Poll", 30, 0, Limule.Perf.Wrap("timer", "MonAddon.Poll", function() ... end))
```

---

← [Traductions](Traductions) · [Sommaire](Home) · [HTTP, adaptateurs, outils](HTTP-adaptateurs-outils) →
