# Dépannage

Le premier réflexe : l'onglet **Santé** du menu, ou `limule_doctor` dans la console du serveur. Il dit ce qui coince
et quoi faire.

### « This addon requires Limule » dans la console

La lib n'est pas installée, ou elle n'a pas chargé. Vérifie que le dossier `limule` (ou l'addon Workshop) est bien
là, puis change de map.

### Un addon est en `failed`

Un de ses fichiers a planté au chargement. Santé montre l'erreur, le fichier et la ligne. Les autres addons ne sont
pas touchés. Si l'erreur vient d'un addon Limule, envoie-la sur le Discord.

### Un addon est en `incompatible`

Il demande une version plus récente de la lib. Mets LimuleLib à jour (le Workshop le fait tout seul).

### Le menu s'affiche avec une police bizarre

Les joueurs n'ont pas les polices de la lib : ajoute l'addon Workshop LimuleLib à la collection du serveur.

### Je ne vois pas Santé, Activité ni Mises à jour

Elles demandent la permission `limule.admin` (superadmins par défaut). Donne-la à ton rang dans ton admin mod.

### Je n'arrive pas à modifier la config d'un addon

Il faut la permission `<addon>.config` (superadmins par défaut). Une valeur refusée affiche la raison sous le réglage.

### Les commandes du chat ne répondent pas

Vérifie le préfixe dans la config de la lib (`!` par défaut). `!help` liste ce que tu as le droit de lancer. Si deux
addons veulent le même nom au chat, le premier le garde et Santé signale le conflit ; l'autre reste disponible en
console.

### Un joueur se fait expulser pour « abus réseau »

La lib expulse ceux qui envoient plus de 50 messages réseau invalides en 10 s, ce qui arrive surtout avec des outils
de triche. Pour juste le noter sans expulser : `limule_net_kick 0`. Chaque cas est dans Activité.

### La licence ne s'active pas

Voir [Activer une licence](Activer-une-licence#les-états-dans-santé) : chaque état dans Santé a sa solution.

### Le serveur rame

`limule_perf` mesure pendant 60 s le temps passé dans la lib et dans chaque addon, puis affiche les 15 points les
plus lourds dans la console.

### Le mode dev est signalé dans Santé

`limule_dev 0` puis un changement de map. Il ne doit pas rester allumé sur un serveur ouvert aux joueurs.
