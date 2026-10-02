ESPSomfy-RTS permet de créer des groupes d'équipements. Contrairement à une exécution
séquentielle (un équipement après l'autre), un groupe utilise une **adresse radio unique**
partagée : la commande Haut/Ma Position/Bas part en **une seule trame**, reçue
simultanément par tous les moteurs membres.

## Liste des groupes

Même présentation que celle des
[équipements](EQUIPEMENTS#liste-des-équipements) : poignée de glisser-déposer, icône
(fixe pour un groupe, pas de variante par type), nom avec la pièce assignée en dessous si
elle est définie, puis à droite l'ID, l'icône télécommande virtuelle et la poubelle. Tant
qu'aucun groupe n'existe, un message *« Il n'y a pas encore de groupe créé »* invite à
cliquer sur **Ajouter Groupe**.

> [!NOTE]
> Le nombre d'équipements membres ne s'affiche **pas** sur cette carte de liste — il
> apparaît uniquement sur la carte de contrôle du groupe, au tableau de bord.

## Caractéristiques techniques

* **Capacité** : jusqu'à **14 groupes**. Un groupe peut contenir au plus **30 équipements**
  — ce n'est pas un plafond propre au groupe, mais le nombre maximal d'équipements que
  l'appareil peut gérer au total (voir [EQUIPEMENTS](EQUIPEMENTS#capacité)) :
  un groupe ne peut jamais en contenir plus qu'il n'en existe.
* **Synchronisation native** : une seule commande radio est diffusée pour Haut/Ma
  Position/Bas. Tous les moteurs la reçoivent au même instant.
* **Performance radio** : réduit considérablement le trafic sur la fréquence 433,xx MHz,
  comparé à l'envoi d'une commande par équipement.
* **Positionnement en pourcentage** : le tableau de bord d'un groupe n'offre que Haut, Ma
  Position et Bas — pas de curseur de position, les différences de timing entre moteurs ne
  permettant pas une seule trame de position valable pour tous. Un groupe reste néanmoins
  une **cible valide pour une [programmation](Plannification)** visant un pourcentage
  précis : dans ce cas, chaque équipement membre reçoit alors sa propre commande de
  positionnement et rejoint la cible indépendamment des autres — ce n'est plus une seule
  trame partagée, mais le résultat reste pratique à programmer.

## Ajouter et éditer un groupe

1. **Accès** : onglet **Somfy** → **Groupes**.
2. **Création** : cliquez sur **Créer**. Le bouton devient **Enregistrer** une fois le
   groupe créé, pour y revenir modifier les réglages plus tard.
   > Les boutons Haut/Ma Position/Bas restent grisés et inactifs tant qu'aucun équipement
   > n'a été associé au groupe.

### Paramètres du groupe

* **Nom** : Identifiant du groupe (ex: *Groupe Salon*). Limité à **20 caractères**.
* **Pièce** : Permet d'assigner le groupe à une zone (par défaut : **Accueil**) — voir [Pièces (Rooms)](Pièces-(Rooms)). Le bouton **+** juste à côté du sélecteur permet d'en créer une nouvelle sans quitter cette fiche.
* **Protocole** : `RTS`, `RTW` ou `RTV` — pas de protocole GPIO (`IO-Relay`/`IO_Remote`)
  pour un groupe, voir [EQUIPEMENTS](EQUIPEMENTS#communication) pour le détail de
  ces protocoles.
* **Bits** : **56-bit** ou **80-bit**, même logique de préréglage que pour un équipement.
* **ID Équipement (Adresse)** : identifiant unique de 24 bits, généré par défaut à partir de
  l'adresse MAC de votre ESP32. Ne le modifiez jamais après avoir associé des équipements.
* **Commandes (Inverser)** : à utiliser si les équipements descendent quand vous appuyez sur
  "Monter" — même logique que pour un équipement individuel.
* **Répéter commandes** : de 0 à **7 répétitions** — une limite plus basse que pour un
  équipement seul (20), cohérente avec le fait qu'un groupe émet déjà une seule trame pour
  plusieurs moteurs.
* **Retour lumineux** : fait clignoter la LED de statut **une fois par commande de groupe**
  envoyée — elle ne clignote pas séparément pour chaque équipement membre.
* **Programmations** : comme pour un équipement, un bloc dédié liste les plannings déjà
  associés à ce groupe avec un bouton **Ajouter une programmation** — voir
  [Plannification](Plannification).

### Visualisation

Le bloc de contrôle (Haut/Ma Position/Bas) reste grisé et inactif tant qu'aucun équipement
n'a été associé au groupe — exactement comme à la création.

## Associer un équipement au groupe

Pour qu'un moteur réponde au groupe, il doit enregistrer l'adresse du groupe dans sa
mémoire, en plus de sa propre adresse individuelle. Répétez cette procédure pour chaque
équipement membre.

Le bouton **Associer un Équipement** lance l'assistant. Comme pour
[l'appairage d'un équipement](Appairage-(Pairing)), un menu **Mode Expert / Mode Guidé** en
haut de l'assistant permet de basculer entre le suivi pas à pas et une page unique
regroupant toutes les commandes.

**Procédure (mode Guidé) :**

1. **Introduction** : l'équipement va devoir effectuer exactement **deux va-et-vient** — un
   pour ouvrir la mémoire du moteur, un second pour valider l'ajout au groupe. Cliquez sur
   **Suivant**.
2. **Sélection** : choisissez l'équipement à associer dans la liste déroulante — seuls les
   équipements pas encore membres de **ce** groupe apparaissent (un équipement peut
   appartenir à plusieurs groupes différents). Cliquez sur **Suivant**.
3. **Ouverture de la mémoire** : cliquez sur **Ouvrir Mémoire**. L'équipement doit faire un
   bref va-et-vient pour confirmer. Une fenêtre demande alors de confirmer : **Oui** si le
   mouvement a eu lieu, **Non** pour réessayer. S'il fait plus d'un va-et-vient, la mémoire
   s'est refermée par erreur — recommencez.
4. **Association** : cliquez sur **Appairer**. Si le moteur fait un nouveau va-et-vient,
   confirmez par **Oui** — l'assistant se ferme alors de lui-même, l'association est
   terminée.

## Retirer un équipement du groupe

Puisque l'adresse du groupe est physiquement enregistrée dans la mémoire du moteur, la
retirer de la liste dans l'interface ne suffit pas à faire "oublier" cette adresse au
moteur — une procédure radio de désassociation est nécessaire.

Dans la liste des équipements associés, une icône rouge de **dissociation** (un lien brisé,
pas une corbeille) lance cette procédure, qui suit les mêmes étapes que l'association
ci-dessus.
