# Notifications

```lua
-- Serveur : à un joueur, une liste, ou Limule.Notify.All
Limule.Notify(ply, { "monaddon.lie", { name = ply:Nick() } }, Limule.NOTIFY.SUCCESS)
Limule.Notify(Limule.Notify.All, "Redémarrage dans 5 min", Limule.NOTIFY.WARN, 0, { id = "restart" })

-- Client : pour le joueur local
Limule.Notify.Show("Copié", Limule.NOTIFY.SUCCESS, 3)
```

- **Cible** (serveur) : un joueur, une table de joueurs, un `CRecipientFilter` ou `Limule.Notify.All`. Au plus 10
  notifications par seconde et par joueur. Côté client, `Limule.Notify(...)` ignore la cible et s'affiche localement.
- **Types** : `INFO`, `SUCCESS`, `WARN`, `ERROR`, `LOADING` (« en cours », l'icône pulse).
- **Durée** : absente = selon le type (5, 5, 7, 8 s ; `LOADING` reste jusqu'à `Limule.Notify.Clear(id)`) ;
  `0` = reste affichée.
- **`id`** : une notification avec le même id remplace la précédente (une barre de progression, un statut).
- **Texte** : un texte, une clé de traduction ou `{ clé, vars }`, lu dans la langue de chaque joueur.

## Actions

Jusqu'à 4 boutons sous le texte :

```lua
Limule.Notify(ply, "Liaison refusée", Limule.NOTIFY.ERROR, nil, {
    actions = {
        { label = "Réessayer", cmd = "limule_limdiscord_link" },   -- une commande limule_* (ses perms s'appliquent)
        { label = "Santé", menu = "health" },                      -- ouvre le menu à cette page (ou { "addon", "monaddon" })
        { label = "Aide", url = "https://..." },
        { label = "Plus tard", reply = "later" },                  -- réponse renvoyée au serveur
    },
    onReply = function(p, reply) end,                              -- et le hook Limule.NotifyReply(ply, id, reply)
})
```

Côté client, une action peut aussi être `{ label, run = function() end }`.

## À l'écran

Des pilules d'une ligne en haut à droite. Souris dessus (curseur visible) : la pilule s'étend pour montrer le texte
complet, les boutons et une croix, et son temps s'arrête. Une notification sous la souris n'est jamais retirée ;
tant que la souris est sur la pile, aucune n'expire. Plus de 3 à la fois : les autres se replient en « +N ».
Un son par type, selon les préférences de sons du joueur.

Option du joueur `limule_notify_legacy 1` : les notifications de GMod passent aussi par ce style.

---

← [Commandes (serveur)](Commandes) · [Sommaire](Home) · [Interface (client)](Interface) →
