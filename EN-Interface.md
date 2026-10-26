# Interface (client)

## Sizes, fonts, icons

```lua
local UI = Limule.UI
UI.S(16)                                 -- 16 px designed for 1080p, converted to the player's screen
UI.Font(14, 600)                         -- Manrope 400 to 700; UI.Font(13, 500, { mono = true }): JetBrains Mono
UI.DrawIcon("house", x, y, 20, color, "fill")   -- Phosphor icons (phosphoricons.com): regular, bold, fill
```

- `UI.S` applies the screen scale (1080p reference, ×0.8 floor) and the player setting `limule_ui_scale`
  (0.75 to 1.5). Hook `Limule.UI.ScaleChanged(scale)`: rebuild your panels.
- Fonts and sounds reach players through the library's Workshop addon. `UI.CheckFonts()` tells which families GMod
  really found.
- Text: `UI.TextMid(text, font, x, cy, col)` centers by eye on `cy`; `UI.DrawFit` cuts with "…" and puts the full
  text in a tooltip; `UI.Wrap(text, font, maxW)` splits into lines.

## Colors and theme

`UI.Colors`: `Bg`, `Surface1` to `Surface3`, `Line`, `Line2`, `Text`, `Text2`, `Text3`, `Accent`, `AccentText`,
`Ok`, `Warn`, `Bad`, `Info`, `OnAccent`, `OnInfo`, `OnWarn`, `OnBad`. **Read them when drawing** (do not copy them at
load time): the player can switch themes.

- `UI.Alpha(col, a)` and `UI.Mix(base, col, t)`: color variants, without allocating every frame.
- `AccentText`: green for text or an icon (on a light background, the button green is unreadable).
- Light theme: experimental, a player setting (Preferences > Developer > Experimental features, then Theme).
  Hook `Limule.UI.ThemeChanged(theme)`.

## Panels

| Panel | Use |
|---|---|
| `LimuleUIButton` | button: `SetLabel`, `SetIcon`, `SetVariant("primary" / "secondary" / "ghost")`, `SetSmall`, `SetBusy(true, "…")`, `DoClick` |
| `LimuleUIIconButton` | icon button: `SetIcon(name, size, style)`, `SetTip(text)` |
| `LimuleUIToggle` | toggle: `SetValue(v, silent)`, `GetValue`, `OnChange(self, v)` |
| `LimuleUIEntry` | text field: `SetValue`, `GetValue`, `SetPlaceholder`, `OnChange`, `OnEnter` |
| `LimuleUINumber`, `LimuleUISlider` | number; slider (`SetMinMax`, `SetDecimals`, `SetFormat`, `OnRelease`) |
| `LimuleUISelect`, `LimuleUISeg` | dropdown; segmented choice (`SetOptions({ { value, label } })`, `SetValue`, `OnSelect`) |
| `LimuleUIChips` | word list |
| `LimuleUIText` | paragraph taking the height of its text (`SetText`, `SetFontSpec`, `SetColor`) |
| `LimuleUIScroll` | scrolling area, smooth scrolling |
| `LimuleUISurface` + `UI.Row(parent, title, desc, control)` | a settings box, one row per setting |
| `LimuleUIGrid`, `LimuleUICollapse` | grid; collapsible section |

Tooltip on any panel: `pnl.LimuleTip = "text"` (or a function). Animations: `UI.Anim`, `UI.Play` / `UI.Progress`.
Widgets play their own sounds.

## Dialogs and bubbles

```lua
UI.OpenDialog({ title = "Rewards", desc = "…", width = 860, build = function(body, dlg) end })

UI.Confirm({
    kind = "danger",                          -- "info", "warn" or "danger" (color and icon)
    title = "Reset the config?", text = "…", note = "This cannot be undone.", noteIcon = "prohibit",
    confirm = "Reset",
    onConfirm = function() end, onCancel = function() end,
})
```

- Danger: an "I understand" box unlocks the button (`guard = false` to remove it, `true` to add it to another kind).
- `anchor = panel` (info or warn): a bubble under that panel instead of a dialog, for example under the toggle just
  switched.
- Cancel, the cross, Escape or a click outside: `onCancel`.

## Search

```lua
-- In a page: the bar, before the content; the filter hides rows without the text and empty sections.
local _, field = UI.SearchBar(page, "Search a setting…")
local body = UI.PageBody(page)
-- ... sections and UI.Row ...
field.OnChange = function(_, q) field.count = UI.FilterSections(sections, q) end
```

Search ignores case and accents (`Limule.String.Fold`, `FindPlain`) and highlights the matching part
(`UI.DrawMatch`). In the menu, the rail magnifier or Ctrl+F searches everywhere (pages, addons, preferences, config
settings).

## Sounds

```lua
UI.Sound("success")                       -- the player's settings apply (on/off, volume)
local h = UI.Sound("refresh") ... h:Stop()
UI.RegisterSound("myaddon.ding", { "myaddon/ding.ogg" }, 1, { label = "Ding", desc = "When…" })
```

The catalog (`click`, `open`, `close`, `toggle_on`, `success`, `warn`, `error`…) and when to use each sound:
`UI.SoundList()`, or in game in Preferences > Developer > All sounds (developer tools on).

## Home showcase

At the top of the home page, the showcase cycles through the server status, the `news.json` announcements
(`limule-versions` repository) and the store. An announcement can pick a **ready-made template** with its `visual`
field: on the right, a tilted visual that overflows the banner, with a glow in the announcement's color. Without
`visual`, the banner stays plain. An addon can declare its own template:

```lua
-- Client file. w, h: card size in 1080p px. draw paints from (0, 0) to (w, h), in screen px:
-- the library places, tilts and clips the card.
UI.RegisterHeroVisual("myaddon.card", {
    w = 300, h = 190,
    back = function(v) return { type = "menu" } end,   -- optional: second visual, set back
    draw = function(w, h, v, ctx)
        UI.Box(0, 0, w, h, UI.Colors.Surface1, UI.Colors.Line, UI.S(8))
        draw.SimpleText(Limule.Text(v.title) or "", UI.Font(16, 700), UI.S(16), UI.S(16), ctx.tint)
    end,
})
```

An announcement uses it with `"visual": { "type": "myaddon.card", "title": "..." }`. Library visuals: `icon`
(`icon`, or a big `text`, `"limule"` for the penguin), `image` (`src`: a file of the `limule-versions` repository,
never a URL), `tiles`, `ring`, `points`, `menu`. Unknown type, missing addon or image not there yet: a colored block
with the icon. `ctx.alpha` is the opacity to give `Limule.Paint`; after drawing with it, call `ctx.clip()`.
Details: `ui/widgets/cl_hero_visuals.lua`.

## The menu

`limule_menu`, the C menu icon, or Q > Options > LimuleLib. `UI.OpenMenu("health")`, `UI.OpenAddon("myaddon", "config")`.
Player: home and Preferences; perm `limule.admin`: dashboard, Health, Activity, Updates, and each addon's page
(overview, configuration, preferences, diagnostics, history).

## Drawing

`UI.Box(x, y, w, h, fill, border)`, `UI.Pill`, `UI.RoundRect(x, y, w, h, radius, col)`, `UI.Dot`, `UI.DrawLogo`,
`UI.Loading(parent)`. `Limule.Paint` (the [paint](https://github.com/Jaffies/paint) library) for gradients, glows and
rings without banding; it can be `nil` if it did not load: plan a fallback.

---

← [Notifications](EN-Notifications) · [Contents](EN-Home) · [Translations](EN-Translations) →
