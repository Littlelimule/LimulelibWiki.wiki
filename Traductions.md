# Traductions

```lua
-- shared/ : les textes de l'addon, rangés sous son id
Limule.Lang("monaddon", "fr", { hello = "Salut {name} !", cmd = { give = "Donner de l'argent" } })
Limule.Lang("monaddon", "en", { hello = "Hi {name}!", cmd = { give = "Give money" } })

Limule.L("monaddon.hello", { name = "Gael" })   -- « Salut Gael ! »
A.L("hello", { name = "Gael" })                 -- même chose, préfixe ajouté
Limule.L("monaddon.hello", vars, ply)           -- serveur : dans la langue de ce joueur
```

- Les tables imbriquées deviennent des clés à points : `cmd.give` → `monaddon.cmd.give`.
- `{variable}` est remplacée ; une variable absente reste telle quelle.
- Une clé sans texte dans la langue demandée retombe sur sa langue de base (`fr-ca` → `fr`), puis l'anglais, puis la
  clé elle-même (message de débogage avec `limule_debug 1`).

## Pluriel

```lua
Limule.Lang("monaddon", "fr", { errors_one = "{n} erreur", errors_many = "{n} erreurs" })
Limule.Lang("monaddon", "ru", { errors_one = "{n} ошибка", errors_few = "{n} ошибки", errors_many = "{n} ошибок" })

Limule.Plural("monaddon.errors", n)             -- choisit la forme selon la langue, {n} rempli
Limule.Plural("monaddon.errors", n, vars, ply)  -- serveur : dans la langue de ce joueur
UI.Plural("home.issues", n)                     -- textes de la lib (limule.ui.*)
```

| Forme | Quand |
|---|---|
| `_one` | le singulier : 1 (en français aussi 0 : « 0 erreur ») |
| `_few` | « peu », seulement dans certaines langues : en russe 2 à 4, 22 à 24… (mais pas 12 à 14) |
| `_many` | tout le reste |

Une langue sans `_few` (français, anglais…) n'a besoin que de `_one` et `_many`. Règles connues : français, russe,
ukrainien, biélorusse ; les autres langues prennent « 1 = singulier, le reste = pluriel ».

## Quelle langue

- **Joueur** : `limule_lang` s'il l'a choisie (pastille de son avatar dans le menu, ou Préférences), sinon celle de
  son jeu. Hook client `Limule.LanguageChanged(lang)`.
- **Serveur** : `limule_sv_lang` (`en` par défaut), pour les journaux et la console.

## Libellés déclarés

Partout où un addon **déclare** un texte affiché plus tard (nom et description de l'addon, champs de config,
préférences, permissions, titres de Santé, aide des commandes), on peut donner :

- un texte : `"Mon Addon"` ;
- une clé de traduction : `"monaddon.cfg.points"` ;
- une clé et ses variables : `{ "monaddon.cfg.url_desc", { url = URL } }` ;
- un texte par langue : `{ fr = "Nouveau", en = "New" }` (sa langue de base, puis l'anglais en repli).

Une variable peut elle-même être à traduire : `{ "monaddon.failed", { name = { "monaddon.name" } } }` (une table en
variable est traduite d'abord, comme un libellé).

Ils sont traduits **au moment de l'affichage**, dans la langue de chacun (`Limule.Text(v, cible)`). N'appelle pas
`L()` au chargement pour ces champs : un joueur qui change de langue garderait l'ancienne.

Le menu (`limule_menu`) traduit tout **chez le joueur**, données du serveur comprises : le serveur lui envoie les clés,
et un changement de langue refait la page aussitôt. Les fichiers de langue vont donc dans `shared/` : des textes
déclarés dans un fichier serveur n'arriveraient pas aux joueurs (la lib l'écrit en console).

Les notifications et les réponses de commandes acceptent aussi une clé ou `{ clé, vars }`, traduites chez chaque
joueur.

---

← [Interface (client)](Interface) · [Sommaire](Home) · [Santé (serveur)](Sante) →
