# Activer une licence

Les addons payants de Limule s'activent en ligne : le serveur vérifie sa licence au démarrage, puis toutes les 6 h.
Les joueurs ne voient rien de tout ça.

## Ce qu'il faut

- LimuleLib et **Limule License** (gratuits) dans `garrysmod/addons/` ;
- l'addon acheté ;
- conseillé : le module [gmsv_reqwest](https://github.com/WilliamVenner/gmsv_reqwest), pour des requêtes web fiables.

Une licence vaut pour **2 serveurs** (une adresse IP et un port chacun).

## 1. Récupérer la clé

L'achat se fait avec ton compte Steam. Ensuite, sur le Discord de Limule :

1. `/licence lier` relie ton compte Discord à ton compte Steam (celui de l'achat) ;
2. `/licence voir` donne ta clé, de la forme `LIM-…`.

## 2. Coller la clé

En jeu, en superadmin : menu LimuleLib > carte **Limule License** > Configuration > **Clés de licence**. Une clé par
ligne si tu as plusieurs addons. Enregistre.

Le champ est secret : la clé reste sur le serveur, elle n'est jamais envoyée aux joueurs ni réaffichée.

## 3. Lier le serveur

À la première vérification, le service ne connaît pas encore ce serveur : il répond « serveur non lié ». Les
superadmins connectés voient une fenêtre **Licence à lier**, et la même chose s'affiche dans Santé et dans la console
du serveur. Deux façons de lier :

- **Lier avec Steam** : ouvre le lien proposé et connecte-toi avec le compte Steam de l'achat. Le lien est valable
  30 minutes (il est renouvelé à chaque vérification) ;
- **sur Discord** : colle la commande proposée, du type `/licence lier serveur:<ip:port>`.

Une fois lié, l'addon s'active dans les 5 minutes, sans redémarrer. Pour vérifier tout de suite : `!licence` au chat
(ou `limule_limlicense_check` en console), réservé à `limule.admin`.

## Changer de machine

`/licence liberer serveur:<ip:port>` sur Discord libère une place (une fois par 24 h), puis lie le nouveau serveur.
Une place qui ne sert plus pendant 7 jours se libère toute seule.

## Mettre à jour un addon

`/licence telecharger` sur Discord donne un lien vers ta copie de l'addon (valable 15 minutes). Quand l'onglet Santé
dit « version non publiée », c'est qu'il faut mettre l'addon à jour.

## Si le service ne répond pas

- **Au démarrage** : l'addon reste inactif (sans erreur) et le serveur réessaie tout seul après 10 s, 30 s, 60 s,
  puis toutes les 5 minutes.
- **En cours de partie** : une coupure réseau est tolérée trois vérifications de suite (environ 18 h). Au premier
  succès, tout repart normalement.
- **Refus** (clé inconnue, licence révoquée ou suspendue, serveur délié) : l'addon s'arrête. Santé donne la raison et
  quoi faire.

## Les états dans Santé

| État | Quoi faire |
|---|---|
| licence active | rien |
| en attente du service de licences | rien, le serveur réessaie tout seul |
| aucune clé de licence | colle ta clé (étape 2) |
| serveur non lié | lie le serveur (étape 3) |
| clé inconnue | vérifie la clé avec `/licence voir` |
| version non publiée | mets l'addon à jour (`/licence telecharger`) |
| service injoignable depuis trop longtemps | vérifie que le serveur a accès à internet ; l'addon reprend tout seul |
| licence suspendue, licence révoquée, refusée par le service | contacte Limule sur Discord |
| erreur dans le code reçu | signale-le à Limule ; nouvel essai à la prochaine vérification |

Partager sa clé avec d'autres serveurs suspend la licence.
