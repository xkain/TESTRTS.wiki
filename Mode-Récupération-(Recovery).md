## Pourquoi il existe

Le mode Récupération sert à réparer un appareil dont la configuration ou l'interface web
pose problème, **sans dépendre de rien de ce qui pourrait être cassé** : il ne touche ni
au réseau configuré, ni au système de fichiers de l'interface normale, ni au module radio.
C'est une porte de secours indépendante du reste du firmware.

Il est différent du **point d'accès de secours** habituel (celui qui s'ouvre quand
l'appareil n'a pas ou plus de Wi-Fi) — voir [la comparaison plus bas](#différence-avec-le-point-daccès-de-secours-habituel).

## Comment le déclencher

Deux façons, une volontaire et une automatique :

- **Trois coupures d'alimentation délibérées**, chacune dans les 5 secondes qui suivent le
  démarrage précédent. C'est un geste physique, pas un bouton à maintenir : débranchez et
  rebranchez l'appareil trois fois de suite, rapidement.
- **Automatiquement**, si le système de fichiers de l'interface web est illisible au
  démarrage (mise à jour interrompue, secteur corrompu). Dans ce cas, aucune action de
  votre part n'est nécessaire — l'appareil bascule seul en mode Récupération plutôt que de
  démarrer une interface cassée.

### Signal visuel

Le voyant LED de l'appareil confirme la progression :
- pendant la fenêtre des 5 secondes du 3e cycle, il **clignote rapidement** (150 ms) pour
  signaler que le seuil est sur le point d'être atteint ;
- une fois le mode Récupération actif, il **clignote lentement** en continu (~800 ms)
  tant que vous y êtes.

Sur les [boîtiers officiels](Boîtiers-Officiels), ce signal est **natif** : la LED est déjà
câblée et reconnue par le firmware, rien à faire. Sur une carte générique, si son ESP32
dispose d'une LED intégrée, vous pouvez l'activer vous-même dans **Configurer le Système →
Firmware → Périphériques matériels → Témoin LED de statut** : il suffit d'y indiquer la
broche et sa polarité pour que ce même signal s'affiche aussi chez vous.

## Comment s'y connecter

L'appareil ouvre un réseau Wi-Fi **ouvert, sans mot de passe**, nommé
**`ESPSomfy-RECOVERY`**, à l'adresse `192.168.4.1`. Un portail captif propose généralement
d'ouvrir la page automatiquement sur votre téléphone.

Ce nom est **volontairement différent** de celui du point d'accès de secours habituel
(qui porte le nom de votre appareil) : en scannant les réseaux Wi-Fi à proximité, il doit
être immédiatement clair qu'il s'agit d'un appareil à réparer, et non d'un simple problème
de connexion.

> [!NOTE]
> Le réseau est sans mot de passe par choix : le mot de passe du point d'accès normal fait
> justement partie de ce que vous pourriez avoir à récupérer. Le seul garde-fou est le
> geste physique des trois coupures — personne ne tombe en mode Récupération par accident.

## Ce qu'on peut y faire

La page servie est minimaliste et totalement indépendante du reste du firmware : ni le
module radio, ni MQTT, ni le serveur web normal ne tournent pendant ce temps. Des cases à
cocher permettent de choisir précisément quoi réinitialiser — **rien n'est effacé tant que
vous n'avez pas cliqué sur Appliquer**.

### Réinitialisation ciblée

| Case | Effet |
|---|---|
| Réseau | Wi-Fi, adresse IP, Ethernet |
| Sécurité | Code PIN, identifiant et mot de passe |
| Configuration système | Nom d'hôte, MQTT, NTP, préférences d'affichage |
| Équipements, groupes et pièces | Supprime les équipements déclarés et leur organisation |
| Plannings | Supprime toutes les programmations horaires |
| Packs de langue | Supprime les langues téléchargées (la langue d'origine est conservée) |

> [!NOTE]
> Cocher **Équipements, groupes et pièces** coche et verrouille automatiquement
> **Plannings** : un planning n'a pas de sens sans l'équipement ou le groupe auquel il est
> rattaché. L'inverse est libre — effacer les plannings seuls ne touche à rien d'autre.

### Opérations critiques

| Case | Effet |
|---|---|
| Codes tournants Somfy | Efface les compteurs de codes tournants. **Vos moteurs déjà appairés ignoreront l'appareil** tant qu'ils n'auront pas été ré-appairés physiquement. |
| Réinitialisation d'usine complète | Efface **toute** la configuration, codes tournants compris. Équivalent d'un appareil neuf. |

### Diagnostic

Une case active les traces détaillées sur le port série, pour le dépannage.

### Interface Web

Si c'est l'interface elle-même qui est endommagée, vous pouvez téléverser le fichier
`filesystem.bin` officiel pour la réinstaller :

- vos réglages réseau, sécurité, MQTT et vos codes tournants Somfy sont **conservés** (ils
  vivent en dehors de cette partition) ;
- en revanche, **équipements, groupes, pièces et plannings sont stockés dans cette
  partition** : ils seront remplacés par le contenu de l'image et devront être restaurés
  depuis une sauvegarde après coup.

## Annuler

**Annuler** redémarre l'appareil sans rien modifier. Si personne ne se connecte pendant
10 minutes, l'appareil redémarre aussi de lui-même, sans qu'aucune case n'ait été
appliquée.

## Différence avec le point d'accès de secours habituel

| | Point d'accès de secours | Mode Récupération |
|---|---|---|
| SSID | Nom de votre appareil (ou « ESPSomfy RTS ») | `ESPSomfy-RECOVERY`, toujours le même |
| Mot de passe | Celui que vous avez configuré | Aucun |
| Se déclenche quand | L'appareil ne peut pas rejoindre le Wi-Fi/Ethernet configuré | 3 coupures d'alimentation volontaires, ou système de fichiers illisible |
| Ce qui tourne | L'interface web complète, normale | Une page minimaliste et indépendante, seule |
| À quoi ça sert | Reconfigurer le réseau | Réparer une configuration ou une interface cassée |
