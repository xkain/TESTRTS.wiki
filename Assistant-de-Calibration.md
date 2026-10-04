L'assistant de calibration chronomètre automatiquement les temps de montée, de descente et
d'inclinaison d'un équipement en le faisant réellement bouger pendant que vous l'observez,
plutôt que de vous demander de saisir des secondes au jugé.

> [!WARNING]
> **L'équipement va réellement bouger pendant toute la procédure.** Dégagez la zone de
> course avant de commencer.

## Quand l'utiliser

Il remplace la saisie manuelle des temps dans la section **Temps de course et Inclinaison**
de la fiche équipement (voir [EQUIPEMENTS](EQUIPEMENTS)) : un commutateur **Assistant /
Manuel** bascule entre les deux. L'Assistant est proposé par défaut pour un équipement déjà
créé, le Manuel pour une création.

Il n'est disponible que pour les équipements qui ont une notion de course ou d'inclinaison —
store enrouleur, volet, store vénitien, rideaux, store banne, garage, portail. Les
interrupteurs (1 ou 2 boutons), sans position mémorisable, n'ont pas accès à l'assistant : il
n'y a rien à chronométrer.

Les étapes diffèrent selon que votre équipement a ou non une **inclinaison** (store
vénitien, rideaux — voir la liste des [types d'équipement](EQUIPEMENTS#types-déquipement-disponibles)) :

- Pas d'inclinaison (store enrouleur, volet, store banne, garage, portail) → section
  [Étapes pour un équipement sans inclinaison](#étapes-pour-un-équipement-sans-inclinaison),
  plus courte.
- Inclinaison → section
  [Étapes pour un équipement avec inclinaison](#étapes-pour-un-équipement-avec-inclinaison),
  qui inclut des étapes supplémentaires.

## Principe général

À chaque étape de mesure, le bouton **Démarrer** envoie la commande de mouvement réelle à
l'équipement et lance un chronomètre affiché en continu (dixièmes de seconde). Vous observez
l'équipement et cliquez au bon moment — le bouton **Stop** arrête à la fois le moteur et le
chronomètre. Pendant qu'un chronométrage est en cours, impossible de fermer l'assistant ou de
changer d'étape : on ne peut pas abandonner un moteur en plein mouvement par erreur.

Un bouton **Annuler**, à côté de Stop, permet d'arrêter le moteur sans enregistrer la mesure
si vous vous êtes trompé de moment. Après toute tentative (valide ou annulée), **Démarrer**
devient **Refaire**.

Une mesure de moins de 0,5 seconde ou de plus de 180 secondes (3 minutes) est rejetée avec
un message d'erreur et **n'écrase jamais** une valeur déjà enregistrée — recommencez-la.

# Étapes pour un équipement sans inclinaison

### 1. Temps de montée / descente

Pour chaque sens, un bouton de **préparation** optionnel (ex. *Fermer l'équipement d'abord*)
remet l'équipement dans le bon état de départ avant de chronométrer pour de vrai.

Le bouton Stop porte alors le nom du repère qu'il pose plutôt qu'un simple « Stop » :
- **Montée** : Stop = *« L'équipement est ouvert »*. Un bouton optionnel supplémentaire,
  *« L'équipement commence à bouger »*, permet de marquer séparément l'instant où le mouvement
  démarre réellement — utile si le moteur tourne un court instant à vide avant que l'équipement
  ne s'ébranle.
- **Descente** : Stop = *« Le moteur s'est arrêté »*. Le repère optionnel est *« L'équipement
  est fermé »*, à poser quand l'équipement a fini sa course mais que le moteur continue
  encore de tourner un instant.

C'est précisément de l'écart entre ces deux repères que vient la **zone morte** décrite dans
[EQUIPEMENTS](EQUIPEMENTS#assistant-ou-manuel) : en montée, la zone
morte est en tête de course (avant que l'équipement ne bouge) ; en descente, elle est en fin
de course (après que l'équipement s'est arrêté mais que le moteur tourne encore). Si vous ne
posez jamais le repère intermédiaire, il reste *« repère non posé »* et la zone morte
correspondante vaut 0 — c'est le cas le plus courant, pour un équipement sans jeu mécanique.

Après un Stop, un réglage fin apparaît : **Trop tôt** (ajoute 0,1 s) / **Trop tard** (retire
0,1 s) pour les étapes simples, ou directement la liste des repères posés avec un +/- par
repère pour les étapes à zone morte — sans avoir à refaire toute la mesure.

### 2. Résumé

Récapitule les temps mesurés avant d'enregistrer. Les temps que vous n'avez pas mesurés à
cette session gardent leur valeur actuelle — l'assistant ne les écrase pas à zéro. Si rien
n'a été mesuré du tout, un message le signale explicitement et rien n'est modifié.

# Étapes pour un équipement avec inclinaison

### 1. Introduction

L'assistant demande d'abord le type de mécanisme — exactement les 5 options déjà décrites
dans [EQUIPEMENTS](EQUIPEMENTS#assistant-ou-manuel) : Course uniquement, Moteur
d'orientation séparé, Moteur unique (intégré), Orientation seule, Mode Euro. La réponse
détermine les étapes suivantes — répondre **Course uniquement** ramène au même déroulé que
la section [sans inclinaison](#étapes-pour-un-équipement-sans-inclinaison) ci-dessus, sans
aucune étape de temps d'inclinaison.

### 2. Temps de montée / descente

Pour chaque sens, un bouton de **préparation** optionnel (ex. *Fermer l'équipement d'abord*)
remet l'équipement dans le bon état de départ avant de chronométrer pour de vrai.

Le bouton Stop porte alors le nom du repère qu'il pose plutôt qu'un simple « Stop » :
- **Montée** : Stop = *« L'équipement est ouvert »*. Un bouton optionnel supplémentaire,
  *« L'équipement commence à bouger »*, permet de marquer séparément l'instant où le mouvement
  démarre réellement — utile si le moteur tourne un court instant à vide avant que l'équipement
  ne s'ébranle.
- **Descente** : Stop = *« Le moteur s'est arrêté »*. Le repère optionnel est *« L'équipement
  est fermé »*, à poser quand l'équipement a fini sa course mais que le moteur continue
  encore de tourner un instant.

C'est précisément de l'écart entre ces deux repères que vient la **zone morte** décrite dans
[EQUIPEMENTS](EQUIPEMENTS#assistant-ou-manuel) : en montée, la zone
morte est en tête de course (avant que l'équipement ne bouge) ; en descente, elle est en fin
de course (après que l'équipement s'est arrêté mais que le moteur tourne encore). Si vous ne
posez jamais le repère intermédiaire, il reste *« repère non posé »* et la zone morte
correspondante vaut 0 — c'est le cas le plus courant, pour un équipement sans jeu mécanique.

Après un Stop, un réglage fin apparaît : **Trop tôt** (ajoute 0,1 s) / **Trop tard** (retire
0,1 s) pour les étapes simples, ou directement la liste des repères posés avec un +/- par
repère pour les étapes à zone morte — sans avoir à refaire toute la mesure.

### 3. Temps d'inclinaison (montée / descente)

Même principe, mais avec un seul bouton Stop (pas de repère intermédiaire ni de zone morte sur
l'inclinaison). Pour un mécanisme à **moteur unique (intégré)**, l'instruction change : vous
cliquez Stop dès que les lames s'arrêtent de s'incliner et que l'équipement commence à se
déplacer — c'est la frontière entre les deux phases d'un même mouvement moteur.

### 4. Ordre tilt/translation (moteurs intégrés uniquement)

Propre aux mécanismes à moteur unique : certains inclinent les lames avant de déplacer
l'équipement, d'autres font l'inverse selon le sens. Deux boutons de test — **Tester
l'ouverture** et **Tester la fermeture** — déclenchent un mouvement réel pendant que vous
observez ce qui se passe en premier, puis vous cochez le constat pour chaque sens
(*Incliner avant l'ouverture* / *Incliner avant la fermeture*).

### 5. Résumé

Récapitule les temps mesurés avant d'enregistrer. Les temps que vous n'avez pas mesurés à
cette session gardent leur valeur actuelle — l'assistant ne les écrase pas à zéro. Si rien
n'a été mesuré du tout, un message le signale explicitement et rien n'est modifié.

> [!NOTE]
> Changer la réponse à la question du type d'inclinaison à l'étape 1 réinitialise toutes les
> mesures déjà prises à cette session et reconstruit les étapes suivantes en conséquence.

## Calibration de l'inclinaison 80-bit (Step Size)

Le curseur **Pas (Step Size)**, pour les moteurs 80-bit, est un réglage manuel indépendant de
cet assistant — voir [EQUIPEMENTS](EQUIPEMENTS#assistant-ou-manuel).
