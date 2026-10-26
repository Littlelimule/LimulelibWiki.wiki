# HTTP, adaptateurs, outils

## HTTP (serveur)

```lua
Limule.HTTP.Get("https://api.exemple/x", function(ok, res, failed)
    if not ok then print(res:Message()) return end   -- res = Limule.Error, failed = la réponse s'il y en a une
    PrintTable(res.data)                              -- res = { code, body, data (JSON décodé), headers }
end)

Limule.HTTP.Request({
    method = "POST", url = "...",
    json = { a = 1 },                                 -- ou form = { ... } (x-www-form-urlencoded), ou body
    headers = { Authorization = "Bearer x" },
}, cb)
```

- Passe par gmsv_reqwest s'il est installé, sinon CHTTP, sinon le `HTTP()` de GMod (avertissement dans Santé :
  certains en-têtes, comme `Authorization` vers Discord, ne passent pas).
- 429 : réessayée après le délai demandé. 5xx et erreurs réseau : réessayées si `idempotent` (vrai par défaut pour
  GET). 4 requêtes à la fois. `Limule.HTTP.URLEncode(s)`.
- Les messages d'erreur et les journaux ne montrent l'URL que sans identifiants, requête ni fragment, avec les longs
  segments du chemin (jeton de webhook Discord, de bot Telegram) remplacés par `***` : `Limule.HTTP.SafeURL(url)`.

## Adaptateurs (serveur)

Une seule façon de parler aux admin mods et aux monnaies, quel que soit le serveur.

```lua
local Ad = Limule.Adapters
Ad.SetGroup(ply, "vip")              -- SAM, ULX ; sinon jusqu'à la déconnexion (hook Limule.SetGroup pour prendre la main)
Ad.GetGroup(ply)
Ad.Give(ply, "money", 500)           -- "money" (DarkRP), "ps1", "ps2", "ps2premium" ; renvoie true, ou false et l'erreur
Ad.Balance(ply, "money")
Ad.Currencies()                      -- les monnaies présentes sur ce serveur
Ad.JobName(ply)
```

En ajouter : `Ad.RegisterAdmin(id, { detect, set, get })`, `Ad.RegisterCurrency(id, { detect, give, balance })`.

## Outils

| | |
|---|---|
| `Limule.Log(tag)` | `info`, `warn`, `error`, `debug` (`limule_debug 1`, ou une liste de tags) |
| `Limule.Try(label, fn, ...)` | appel protégé, erreur affichée avec sa trace et remontée dans Santé |
| `Limule.String` | `Template`, `Len`, `Truncate`, `Sanitize`, `Upper`, `Lower`, `Fold`, `FindPlain` |
| `Limule.Table` | `SortedKeys`, `Flatten`, `DeepEqual` |
| `Limule.Async` | `Next`, `Debounce`, `Throttle`, `SingleFlight`, `Retry` (callbacks `(ok, ...)`) |
| `Limule.Semver` | `Parse`, `Compare`, `AtLeast` |
| `Limule.Files` | `ReadJSON`, `WriteJSON` (atomique) |

`Limule.Async.Retry` s'arrête tout de suite sur une erreur non `retryable`.

## Mises à jour et nouveautés

Lues dans le dépôt public [limule-versions](https://github.com/Littlelimule/limule-versions) au démarrage puis toutes
les 6 h. Un addon est suivi sous son id (ou `product = "..."` dans `Limule.Addon`). Les admins voient les nouvelles
versions dans le menu (page Mises à jour) et une notification à leur arrivée.

## Commandes de la lib

| | |
|---|---|
| `limule_menu` | ouvre le menu (client) |
| `limule_addons` / `limule_addons_cl` | addons et leur état (serveur / client) |
| `limule_doctor` | le diagnostic dans la console (serveur) |
| `limule_help` | les commandes des addons que le joueur peut lancer |
| `limule_dev` | mode dev (serveur, effet au changement de map) |
| `limule_config`, `limule_config_set`, `limule_config_history` | config en console (serveur) |

---

← [Santé (serveur)](Sante) · [Sommaire](Home)
