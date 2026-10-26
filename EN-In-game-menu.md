# The in-game menu

## Opening it

- `limule_menu` in the console;
- the **LimuleLib** icon in the C menu;
- Q > Options > Utilities > LimuleLib (settings only).

## Who sees what

The admin pages need the `limule.admin` permission, given to **superadmins** by default. With an admin mod, you can
give it to another rank from the admin mod.

| Page | For | What's inside |
|---|---|---|
| Home | everyone | The showcase (server status, news, store) and the addon cards. Players see a reduced home. |
| Health | `limule.admin` | What works and what doesn't, with what to do: lib and per-addon diagnostics, grouped Lua errors with their trace, missing recommended modules. |
| Activity | `limule.admin` | Config changes, failed addons, migrations, kicks for network abuse, permission changes. |
| Updates | `limule.admin` | New versions of the lib and addons. Admins also get a notification when they join. |
| Settings | everyone | Language, interface size, sounds, notifications; one section per addon. |

**Search**: the magnifier on the rail, or Ctrl+F, searches everything (pages, addons, settings, config fields).

**Language**: the badge on the avatar at the top of the menu, or Settings.

## An addon's page

Clicking an addon's card opens its page, with five tabs:

| Tab | |
|---|---|
| Overview | Version, state, author, the addon's permissions and where they are set |
| Configuration | The addon's server-wide settings |
| Settings | Each player's own settings for this addon |
| Diagnostics | This addon's Health checks |
| History | Who changed what in the config, and when |

### Editing the config

Changes pile up in a bar at the bottom; **Save** sends them to the server together. The server checks every value: a
rejected value shows its error under the field. If another admin changed the same field in the meantime, the menu
tells you instead of overwriting their change.

Each field has its help text and a button to go back to the default. Secret fields (API keys, tokens) are never
shown: you can only replace them.

By default, an addon's config needs superadmin (permission `<addon>.config`).

<a id="permissions"></a>

### Permissions

The Overview tab lists the addon's permissions.

- **With an admin mod**: they are set in the admin mod; the menu says which one.
- **Without an admin mod**: a superadmin picks "everyone", "admins" or "superadmins" for each. The lib's own
  permissions (`limule.*`) can't be changed here. Settings are kept in `data/limule/perms.json`; if you install an
  admin mod later, it takes over.

## Dev mode

Settings > Developer > Server dev mode (or `limule_dev 1` in the server console). It takes effect on the next map
change and is meant for developers: Lua files reload as soon as they are saved. Health and the home page flag it while
it's on. **Turn it off on a server open to players.**
