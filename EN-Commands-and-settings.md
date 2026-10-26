# Commands and settings

## Console commands

| Command | Where | |
|---|---|---|
| `limule_menu` | client | opens the menu |
| `limule_addons` | server | Limule addons and their state |
| `limule_addons_cl` | client | the same, on the player's side |
| `limule_doctor` | server | the Health diagnostics in the console |
| `limule_help` | anywhere | the commands you may run (in chat: `!help`) |
| `limule_config <id>` | server | an addon's config |
| `limule_config_set <id> <key> <value>` | server | changes a setting |
| `limule_config_history <id>` | server | the latest config changes |
| `limule_perf [seconds \| stop]` | server or `limule.admin` | measures time spent in the lib and each addon (60 s by default) |
| `limule_online [check]` | server or `limule.admin` | status of the update and news check; `check` reads again now |
| `limule_secrets_reload` | server | reloads secrets after a manual edit |
| `limule_dev 0/1` | server | dev mode, on the next map change |

"server" = the server console (or the host of a local game).

## Server convars

| Convar | Default | |
|---|---|---|
| `limule_sv_lang` | `en` | language of console messages |
| `limule_debug` | `0` | detailed logs: `1`, or a comma-separated list of tags |
| `limule_dev` | `0` | dev mode |
| `limule_net_abuse` | `50` | rejected net messages in 10 s before acting |
| `limule_net_kick` | `1` | kick players who flood the server with invalid messages |

## Player convars

All of them can also be set in Settings.

| Convar | Default | |
|---|---|---|
| `limule_lang` | empty | menu language (empty = the game's) |
| `limule_ui_scale` | `1` | interface size, from `0.75` to `1.5` |
| `limule_ui_sounds` | `1` | interface sounds |
| `limule_ui_sounds_volume` | `0.6` | sound volume |
| `limule_ui_sounds_hover` | `0` | sound when hovering buttons |
| `limule_notify_legacy` | `0` | GMod notifications in LimuleLib style |
| `limule_ui_theme` | `dark` | theme (`light`: experimental) |

## The lib's config

Menu > LimuleLib card > Configuration (permission `limule.admin`):

| Setting | Default | |
|---|---|---|
| Chat command prefixes | `!` | up to 4 prefixes |
| Check for updates | yes | at startup, then every 6 h |
| Tell admins when they join | yes | one notification per new version |
| Show news | yes | the announcements in the home showcase |

## Files in `garrysmod/data/limule/`

| File | |
|---|---|
| `db.json` | database engine (see [Installation](EN-Installation#database)) |
| `config/` | each addon's config |
| `perms.json` | permissions set in the menu, without an admin mod |
| `secrets/<addon>.json` | API keys and tokens, never sent to players |

After editing a secret by hand: `limule_secrets_reload`. For config, prefer the menu or `limule_config_set`: the
value is checked and the change goes into the history.
