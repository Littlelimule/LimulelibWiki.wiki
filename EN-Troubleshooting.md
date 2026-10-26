# Troubleshooting

First reflex: the menu's **Health** tab, or `limule_doctor` in the server console. It tells you what's wrong and what
to do.

### "This addon requires Limule" in the console

The lib isn't installed, or didn't load. Check that the `limule` folder (or the Workshop addon) is there, then change
map.

### An addon is `failed`

One of its files crashed while loading. Health shows the error, the file and the line. Other addons aren't affected.
If the error comes from a Limule addon, send it on Discord.

### An addon is `incompatible`

It needs a newer version of the lib. Update LimuleLib (the Workshop does it on its own).

### The menu shows up in an odd font

Players don't have the lib's fonts: add the LimuleLib Workshop addon to the server's collection.

### I can't see Health, Activity or Updates

They need the `limule.admin` permission (superadmins by default). Give it to your rank in your admin mod.

### I can't edit an addon's config

You need the `<addon>.config` permission (superadmins by default). A rejected value shows the reason under the field.

### Chat commands don't answer

Check the prefix in the lib's config (`!` by default). `!help` lists what you may run. If two addons want the same
chat name, the first one keeps it and Health reports the conflict; the other stays available in the console.

### A player gets kicked for "network abuse"

The lib kicks players who send more than 50 invalid net messages in 10 s, which mostly happens with cheating tools.
To only log it without kicking: `limule_net_kick 0`. Each case is in Activity.

### The licence won't activate

See [Activating a licence](EN-Activating-a-licence#states-in-health): each state in Health has its fix.

### The server lags

`limule_perf` measures for 60 s the time spent in the lib and in each addon, then prints the 15 heaviest spots in
the console.

### Health flags dev mode

`limule_dev 0` then a map change. It must not stay on on a server open to players.
