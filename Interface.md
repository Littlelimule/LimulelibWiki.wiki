# Interface (client)

## Tailles, polices, icônes

```lua
local UI = Limule.UI
UI.S(16)                                 -- 16 px pensés pour 1080p, convertis à l'écran du joueur
UI.Font(14, 600)                         -- Manrope 400 à 700 ; UI.Font(13, 500, { mono = true }) : JetBrains Mono
UI.DrawIcon("house", x, y, 20, color, "fill")   -- icônes Phosphor (phosphoricons.com) : regular, bold, fill
```

- `UI.S` applique l'échelle de l'écran (référence 1080p, plancher ×0,8) et le réglage du joueur `limule_ui_scale`
  (0,75 à 1,5). Hook `Limule.UI.ScaleChanged(scale)` : reconstruire ses panneaux.
- Les polices et les sons arrivent chez les joueurs par l'addon Workshop de la lib. `UI.CheckFonts()` dit quelles
  familles GMod a vraiment trouvées.
- Texte : `UI.TextMid(text, font, x, cy, col)` centre à l'œil sur `cy` ; `UI.DrawFit` coupe avec « … » et met le
  texte complet en info-bulle ; `UI.Wrap(text, font, maxW)` découpe en lignes.

## Couleurs et thème

`UI.Colors` : `Bg`, `Surface1` à `Surface3`, `Line`, `Line2`, `Text`, `Text2`, `Text3`, `Accent`, `AccentText`,
`Ok`, `Warn`, `Bad`, `Info`, `OnAccent`, `OnInfo`, `OnWarn`, `OnBad`. **Les lire au moment de dessiner** (pas en les
copiant au chargement) : le joueur peut changer de thème.

- `UI.Alpha(col, a)` et `UI.Mix(base, col, t)` : variantes d'une couleur, sans allocation à chaque image.
- `AccentText` : le vert pour du texte ou une icône (sur fond clair, le vert des boutons ne se lit pas).
- Thème clair : expérimental, réglage du joueur (Préférences > Développeur > Fonctions expérimentales, puis Thème).
  Hook `Limule.UI.ThemeChanged(theme)`.

## Panneaux

| Panneau | Usage |
|---|---|
| `LimuleUIButton` | bouton : `SetLabel`, `SetIcon`, `SetVariant("primary" / "secondary" / "ghost")`, `SetSmall`, `SetBusy(true, "…")`, `DoClick` |
| `LimuleUIIconButton` | bouton icône : `SetIcon(nom, taille, style)`, `SetTip(texte)` |
| `LimuleUIToggle` | interrupteur : `SetValue(v, silencieux)`, `GetValue`, `OnChange(self, v)` |
| `LimuleUIEntry` | champ texte : `SetValue`, `GetValue`, `SetPlaceholder`, `OnChange`, `OnEnter` |
| `LimuleUINumber`, `LimuleUISlider` | nombre ; curseur (`SetMinMax`, `SetDecimals`, `SetFormat`, `OnRelease`) |
| `LimuleUISelect`, `LimuleUISeg` | liste déroulante ; choix segmenté (`SetOptions({ { value, label } })`, `SetValue`, `OnSelect`) |
| `LimuleUIChips` | liste de mots |
| `LimuleUIText` | paragraphe qui prend la hauteur de son texte (`SetText`, `SetFontSpec`, `SetColor`) |
| `LimuleUIScroll` | zone qui défile, défilement doux |
| `LimuleUISurface` + `UI.Row(parent, titre, desc, contrôle)` | une boîte de réglages, une ligne par réglage |
| `LimuleUIGrid`, `LimuleUICollapse` | grille ; section repliable |

Info-bulle sur n'importe quel panneau : `pnl.LimuleTip = "texte"` (ou une fonction). Animations : `UI.Anim`,
`UI.Play` / `UI.Progress`. Les widgets jouent leurs sons tout seuls.

## Fenêtres et bulles

```lua
UI.OpenDialog({ title = "Récompenses", desc = "…", width = 860, build = function(body, dlg) end })

UI.Confirm({
    kind = "danger",                          -- "info", "warn" ou "danger" (couleur et icône)
    title = "Réinitialiser la config ?", text = "…", note = "Impossible d'annuler.", noteIcon = "prohibit",
    confirm = "Réinitialiser",
    onConfirm = function() end, onCancel = function() end,
})
```

- Danger : une case « J'ai compris » débloque le bouton (`guard = false` pour l'enlever, `true` pour l'ajouter à un
  autre type).
- `anchor = panneau` (info ou attention) : une bulle sous ce panneau au lieu d'une fenêtre, par exemple sous
  l'interrupteur qu'on vient de toucher.
- Annuler, la croix, Échap ou un clic à côté : `onCancel`.

## Recherche

```lua
-- Dans une page : la barre, avant le contenu ; le filtre masque les lignes sans le texte et les sections vides.
local _, field = UI.SearchBar(page, "Rechercher un réglage…")
local body = UI.PageBody(page)
-- ... sections et UI.Row ...
field.OnChange = function(_, q) field.count = UI.FilterSections(sections, q) end
```

La recherche ignore les majuscules et les accents (`Limule.String.Fold`, `FindPlain`) et surligne la partie trouvée
(`UI.DrawMatch`). Dans le menu, la loupe du rail ou Ctrl+F cherche partout (pages, addons, préférences, réglages de
config).

## Sons

```lua
UI.Sound("success")                       -- les préférences du joueur s'appliquent (activés, volume)
local h = UI.Sound("refresh") ... h:Stop()
UI.RegisterSound("monaddon.ding", { "monaddon/ding.ogg" }, 1, { label = "Ding", desc = "Quand…" })
```

Le catalogue (`click`, `open`, `close`, `toggle_on`, `success`, `warn`, `error`…) et quand utiliser chaque son :
`UI.SoundList()`, ou en jeu dans Préférences > Développeur > Tous les sons (outils de dev allumés).

## Vitrine de l'accueil

En haut de l'accueil, la vitrine fait défiler l'état du serveur, les annonces de `news.json` (dépôt
`limule-versions`) et la boutique. Une annonce peut choisir un **modèle tout fait** avec son champ `visual` : à
droite, un visuel penché qui déborde du bandeau, avec un halo de la couleur de l'annonce. Sans `visual`, la bannière
reste simple. Un addon peut déclarer son propre modèle :

```lua
-- Fichier client. w, h : taille de la carte en px 1080p. draw dessine de (0, 0) à (w, h), en px d'écran :
-- la lib place, penche et coupe la carte.
UI.RegisterHeroVisual("monaddon.carte", {
    w = 300, h = 190,
    back = function(v) return { type = "menu" } end,   -- facultatif : second visuel, en retrait
    draw = function(w, h, v, ctx)
        UI.Box(0, 0, w, h, UI.Colors.Surface1, UI.Colors.Line, UI.S(8))
        draw.SimpleText(Limule.Text(v.titre) or "", UI.Font(16, 700), UI.S(16), UI.S(16), ctx.tint)
    end,
})
```

Une annonce s'en sert avec `"visual": { "type": "monaddon.carte", "titre": "..." }`. Visuels de la lib : `icon`
(`icon`, ou `text` en gros, `"limule"` pour le pingouin), `image` (`src` : un fichier du dépôt `limule-versions`,
jamais une URL), `tiles`, `ring`, `points`, `menu`. Type inconnu, addon absent ou image pas encore là : bloc de
couleur avec l'icône. `ctx.alpha` est l'opacité à donner à `Limule.Paint` ; après un dessin par lui, appeler
`ctx.clip()`. Détails : `ui/widgets/cl_hero_visuals.lua`.

## Le menu

`limule_menu`, l'icône du menu C, ou Q > Options > LimuleLib. `UI.OpenMenu("health")`,
`UI.OpenAddon("monaddon", "config")`. Joueur : accueil et Préférences ; perm `limule.admin` : tableau de bord, Santé,
Activité, Mises à jour, et la page de chaque addon (aperçu, configuration, préférences, diagnostic, historique).

## Dessin

`UI.Box(x, y, w, h, fond, bord)`, `UI.Pill`, `UI.RoundRect(x, y, w, h, rayon, col)`, `UI.Dot`, `UI.DrawLogo`,
`UI.Loading(parent)`. `Limule.Paint` (la lib [paint](https://github.com/Jaffies/paint)) pour les dégradés, lueurs et
anneaux sans marches ; elle peut être `nil` si elle n'a pas chargé : prévoir un repli.

---

← [Notifications](Notifications) · [Sommaire](Home) · [Traductions](Traductions) →
