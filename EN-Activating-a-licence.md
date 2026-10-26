# Activating a licence

Limule's paid addons activate online: the server checks its licence at startup, then every 6 hours. Players see none
of this.

## What you need

- LimuleLib and **Limule License** (free) in `garrysmod/addons/`;
- the addon you bought;
- recommended: the [gmsv_reqwest](https://github.com/WilliamVenner/gmsv_reqwest) module, for reliable web requests.

One licence covers **2 servers** (one IP address and port each).

## 1. Get your key

You buy with your Steam account. Then, on Limule's Discord:

1. `/licence lier` links your Discord account to your Steam account (the one you bought with);
2. `/licence voir` gives you your key, which looks like `LIM-…`.

## 2. Paste the key

In game, as superadmin: LimuleLib menu > **Limule License** card > Configuration > **Licence keys**. One key per line
if you have several addons. Save.

The field is secret: the key stays on the server, it is never sent to players or shown again.

## 3. Link the server

On the first check, the service doesn't know this server yet and answers "server not linked". Superadmins who are
online get a **Licence to link** window, and the same shows up in Health and in the server console. Two ways to link:

- **Link with Steam**: open the link shown and sign in with the Steam account you bought with. The link is valid for
  30 minutes (renewed at each check);
- **on Discord**: paste the command shown, like `/licence lier serveur:<ip:port>`.

Once linked, the addon activates within 5 minutes, without restarting. To check right away: `!licence` in chat (or
`limule_limlicense_check` in the console), for `limule.admin` only.

## Moving to another machine

`/licence liberer serveur:<ip:port>` on Discord frees a slot (once every 24 h), then link the new server. A slot
unused for 7 days frees itself.

## Updating an addon

`/licence telecharger` on Discord gives you a link to your copy of the addon (valid for 15 minutes). When Health says
"version not published", the addon needs updating.

## When the service doesn't answer

- **At startup**: the addon stays inactive (no errors) and the server retries on its own after 10 s, 30 s, 60 s, then
  every 5 minutes.
- **While running**: a network outage is tolerated for three checks in a row (about 18 h). On the first success,
  everything is back to normal.
- **Refusal** (unknown key, revoked or suspended licence, unlinked server): the addon stops. Health gives the reason
  and what to do.

## States in Health

| State | What to do |
|---|---|
| licence active | nothing |
| waiting for the licence service | nothing, the server retries on its own |
| no licence key | paste your key (step 2) |
| server not linked | link the server (step 3) |
| unknown key | check the key with `/licence voir` |
| version not published | update the addon (`/licence telecharger`) |
| licence service unreachable for too long | check the server has internet access; the addon resumes on its own |
| licence suspended, licence revoked, refused by the service | contact Limule on Discord |
| error in the received code | report it to Limule; retried at the next check |

Sharing your key with other servers suspends the licence.
