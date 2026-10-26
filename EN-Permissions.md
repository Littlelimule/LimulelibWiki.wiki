# Permissions

## Declare and check

```lua
-- shared/ (the client must know the perm to adapt its interface)
A.Perm.Register("admin", { min = "superadmin", desc = "Manage My Addon" })   -- myaddon.admin
A.Perm.Register("vip", { min = "user", desc = "myaddon.perm.vip" })         -- desc: text or key

if A.Perm.Has(ply, "admin") then ... end
```

- `min`: `user`, `admin` or `superadmin` (default). It is the minimum rank suggested to the admin mod.
- On the client, `Has` only answers for `LocalPlayer()`: the server sends each player the list of their perms, and
  sends it again when their rank changes (hook `Limule.PermsChanged(ply)`). A client-side check is for adapting the
  interface; **the real check always happens on the server** (for example the `perm =` of a network message).
- `Limule.Perm.Register("myaddon.admin", ...)` and `Limule.Perm.Has(ply, "myaddon.admin")` work too, with the full
  name. An undeclared perm is reserved to superadmins (with a console warning).

Perms are also used by: the `perm =` of a network message ([page 3](EN-Networking-and-variables)), the `to = "perm:..."` of a
variable, the `perm =` of a command ([page 7](EN-Commands)), the perm of a config ([page 6](EN-Config-and-settings),
`<addon>.config` by default).

## Where they are set

**With an admin mod** (ULX, SAM, sAdmin…): each perm is declared to the admin mod through CAMI, with its minimum
rank. It is given to or taken from a rank **in the admin mod**; LimuleLib only displays it. Each addon page, in the
menu, lists its perms and says which admin mod they are set in.

**Without an admin mod**: by default, superadmins only (except `min = "user"`). A superadmin can change them on the
addon page: everyone, admins or superadmins. Saved in `data/limule/perms.json`.

Safeguards of this editor:

- only when there is no admin mod: none known, and CAMI knows no rank other than user / admin / superadmin (an
  unknown admin mod always adds ranks);
- only by a real superadmin (`IsSuperAdmin`), never through a perm: otherwise it could be used to grant yourself
  the right to use it;
- never the library's own perms (`limule.*`); closed set of ranks; giving a perm to everyone asks for confirmation;
- every change and every refusal is logged (console, Activity).

An admin mod installed later takes over: settings made in LimuleLib are ignored but kept (they come back if it is
removed), and the addon page says how many. They are not copied into the admin mod.

For an addon: `Limule.Perm.SetLevel(ply, name, rank)` is the only write path (`""` = back to the addon's rank); it
runs all the checks above and returns `true`, or `false` and the reason.

---

← [Networking and variables](EN-Networking-and-variables) · [Contents](EN-Home) · [Data (server)](EN-Data) →
