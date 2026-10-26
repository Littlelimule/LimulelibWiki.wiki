# Réseau et variables

## Messages

Un message se **déclare** une fois, dans un fichier partagé (les deux côtés doivent le connaître), avec un schéma :
la lib écrit, lit et vérifie les données toute seule.

```lua
-- shared/
local A = Limule.GetAddon("monaddon")

A.Net.Message("ouvrir", {                       -- devient monaddon.ouvrir
    dir = "toClient",                           -- "toClient" (défaut), "toServer", "both"
    schema = { id = "u32", nom = "str(64)", tags = { "list", "str(16)", 8 } },
    receive = function(data, ply) end,          -- data.id, data.nom, data.tags
})

A.Net.Message("acheter", {
    dir = "toServer",
    perm = "admin",                             -- monaddon.admin, vérifiée avant de lire
    rate = 2,                                   -- messages par seconde et par joueur (défaut 10)
    schema = { item = "str(32)", n = "u8" },
    receive = function(data, ply) end,
})
```

```lua
A.Net.Send("ouvrir", ply, { id = 1, nom = "x", tags = {} })    -- serveur -> un joueur (ou une liste)
A.Net.Broadcast("ouvrir", { id = 1, nom = "x", tags = {} })     -- serveur -> tout le monde
A.Net.SendToServer("acheter", { item = "pomme", n = 2 })       -- client -> serveur
A.Net.Receive("ouvrir", function(data, ply) end)               -- si receive n'est pas dans la déclaration
```

`Limule.Net.Message("monaddon.ouvrir", ...)`, `Limule.Net.Send(...)` etc. marchent aussi, avec le nom complet.

### Types

| Type | |
|---|---|
| `bool` | |
| `u8 u16 u32`, `i8 i16 i32` | entiers sans / avec signe |
| `f32 f64` | décimaux (refusés s'ils ne sont pas finis) |
| `str(max)` | texte, `max` octets au plus |
| `ent`, `player` | entité, joueur (refusé si ce n'est pas un joueur valide) |
| `vec`, `ang`, `color` | |
| `{ "list", type, max }` | liste de `max` éléments au plus |
| `{ champ = type, ... }` | table imbriquée |
| suffixe `?` | valeur facultative : `"u8?"` |

Sans schéma, `data` est une fonction qui écrit (`net.Write...`) et `receive` lit à la main ; `net.ReadTable` et
`net.ReadType` sont refusés pour ce qui vient d'un client.

### Sécurité

Pour un message reçu d'un client, avant même de lire : taille (`maxBytes`, 4096 par défaut), débit (`rate`),
permission (`perm`). Puis le schéma : type, longueur, valeurs finies. Un message refusé est jeté. Au-delà de 50 refus
en 10 secondes : hook `Limule.NetAbuse(ply, nom, raison)` (renvoyer `true` empêche le kick), puis kick
(convars `limule_net_abuse`, `limule_net_kick`).

Un message `toServer` sans `perm` est ouvert à tous les joueurs : c'est voulu pour certains, mais vérifie ce que tu
fais de ses données. Règle : dans un message sans schéma venant d'un client, **vérifier la permission avant de
décompresser, de décoder du JSON ou de boucler** (`util.Decompress` toujours avec sa taille max). Un refus décidé dans
le handler passe par `Limule.Net.Reject(ply, nom, raison)` pour compter dans l'anti-abus comme les autres.

## Variables synchronisées

Une valeur gardée par le serveur et copiée chez les joueurs qui ont le droit de la voir. Remplace NW2 (interdit sur
GModStore).

```lua
-- shared/
A.Vars.Define("lie", { type = "bool", to = "owner", default = false })   -- monaddon.lie
A.Vars.Define("stock", { type = "u16", to = "perm:admin" })              -- visible avec monaddon.admin
```

| `to` | Qui reçoit |
|---|---|
| `"all"` (défaut) | tout le monde |
| `"owner"` | le joueur lui-même (ou le propriétaire de l'entité) |
| `"perm:<perm>"` | ceux qui ont la permission ; reçu ou effacé quand leur rang change |

```lua
A.Vars.Set(ply, "lie", true)             -- serveur ; ent = nil pour une variable globale
A.Vars.Get(ply, "lie")                   -- partout (le défaut si rien n'est arrivé)
A.Vars.OnChange("lie", "monaddon", function(ent, old, new) end)
```

Une table passée à `Set` est copiée, et `Get` rend une copie côté serveur : pour changer une variable table, la lire,
la modifier puis la redonner à `Set` (modifier la table après coup ne change rien). Côté client, `Get` rend la valeur
reçue elle-même : ne pas la modifier.

Les changements faits pendant un même tick partent ensemble, au tick suivant. Pour une valeur qui change à chaque tick sur beaucoup
d'entités, `ENT:NetworkVar` reste plus adapté.

Hook `Limule.PlayerReady(ply)` : le joueur a fini de charger, on peut lui envoyer des messages.

---

← [L'addon et son cycle de vie](Addon-et-cycle-de-vie) · [Sommaire](Home) · [Permissions](Permissions) →
