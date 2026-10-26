# Permissions

## Déclarer et vérifier

```lua
-- shared/ (le client doit connaître la perm pour adapter son interface)
A.Perm.Register("admin", { min = "superadmin", desc = "Gérer Mon Addon" })   -- monaddon.admin
A.Perm.Register("vip", { min = "user", desc = "monaddon.perm.vip" })         -- desc : texte ou clé

if A.Perm.Has(ply, "admin") then ... end
```

- `min` : `user`, `admin` ou `superadmin` (défaut). C'est le rang minimum proposé à l'admin mod.
- Côté client, `Has` ne répond que pour `LocalPlayer()` : le serveur envoie à chaque joueur la liste de ses perms,
  et la renvoie quand son rang change (hook `Limule.PermsChanged(ply)`). Une vérification côté client sert à adapter
  l'interface ; **la vraie vérification se fait toujours sur le serveur** (par exemple `perm =` d'un message réseau).
- `Limule.Perm.Register("monaddon.admin", ...)` et `Limule.Perm.Has(ply, "monaddon.admin")` marchent aussi, avec le
  nom complet. Une perm non déclarée est réservée aux superadmins (avec un avertissement dans la console).

Les perms servent aussi à : `perm =` d'un message réseau ([page 3](Reseau-et-variables)), `to = "perm:..."` d'une
variable, `perm =` d'une commande ([page 7](Commandes)), la perm d'une config ([page 6](Config-et-preferences),
`<addon>.config` par défaut).

## Où elles se règlent

**Avec un admin mod** (ULX, SAM, sAdmin…) : chaque perm est déclarée à l'admin mod par CAMI, avec son rang minimum.
On la donne ou on la retire à un rang **dans l'admin mod** ; LimuleLib ne fait que l'afficher. La page de chaque
addon, dans le menu, liste ses perms et dit dans quel admin mod elles se règlent.

**Sans admin mod** : par défaut, superadmins seulement (sauf `min = "user"`). Un superadmin peut les changer sur la
page de l'addon : tout le monde, admins ou superadmins. Enregistré dans `data/limule/perms.json`.

Garde-fous de cet éditeur :

- seulement s'il n'y a pas d'admin mod : aucun connu, et CAMI ne connaît pas d'autre rang que user / admin /
  superadmin (un admin mod inconnu ajoute toujours des rangs) ;
- seulement par un vrai superadmin (`IsSuperAdmin`), jamais par une perm : sinon on pourrait s'en servir pour se
  donner le droit de s'en servir ;
- jamais les perms de la lib (`limule.*`) ; rangs fermés ; donner une perm à tout le monde demande une confirmation ;
- chaque changement et chaque refus est journalisé (console, Activité).

Un admin mod installé ensuite reprend la main : les réglages faits dans LimuleLib sont ignorés, mais gardés (ils
reviennent si on l'enlève), et la page de l'addon dit combien. Ils ne sont pas recopiés dans l'admin mod.

Pour un addon : `Limule.Perm.SetLevel(ply, nom, rang)` est le seul chemin d'écriture (`""` = revenir au rang de
l'addon) ; il fait toutes les vérifications ci-dessus et renvoie `true`, ou `false` et la raison.

---

← [Réseau et variables](Reseau-et-variables) · [Sommaire](Home) · [Données (serveur)](Donnees) →
