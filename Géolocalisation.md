# Géolocalisation

Fournit à l'appareil les **coordonnées GPS de votre domicile**, pour qu'il calcule
localement le lever et le coucher du soleil.

## Pourquoi il existe

ESPSomfy-RTS sait déclencher une [programmation](Plannification) « au lever du soleil » ou
« au coucher du soleil » plutôt qu'à une heure fixe — un équipement qui suit la saison sans
qu'on y touche. Mais ces deux instants ne se calculent pas à partir de l'heure : ils
dépendent de **l'endroit où vous êtes**, et varient de plus d'une heure entre le nord et le
sud d'un même pays.

L'appareil a donc besoin d'une latitude et d'une longitude. Il n'a aucun moyen de les
deviner : pas de GPS, pas de service de géolocalisation embarqué, et l'adresse IP d'un
réseau domestique ne dit pas grand-chose.

**Vous n'en avez besoin qu'une fois**, sauf déménagement. Et vous n'en avez pas besoin du
tout si vous ne programmez qu'à heure fixe.

Une précision suffit largement : quelques centaines de mètres décalent le lever du soleil de
moins d'une seconde. Le nom de votre commune fait parfaitement l'affaire, inutile de
chercher votre rue.

## Où la régler

**Configurer le Système → Position géographique** ouvre la fenêtre de réglage, directement
dans l'interface de l'appareil. Un badge indique l'état actuel (**Non configurée** tant que
rien n'est enregistré).

> [!NOTE]
> **Vie privée :** les coordonnées sont arrondies à 2 décimales (environ 1 km) avant d'être
> enregistrées — largement suffisant pour une précision de calcul à la minute, sans
> conserver votre adresse exacte.

Trois façons de remplir les champs **Latitude** / **Longitude**, de la plus simple à la plus
manuelle :

### 1. Localisation via assistant GitHub

Ouvre, dans un nouvel onglet, le même assistant que celui décrit plus bas (détection GPS du
navigateur **ou** recherche par ville/code postal). C'est l'option proposée en premier :
contrairement à la page de l'appareil, cet assistant est servi en HTTPS, donc la détection
GPS du navigateur y fonctionne de façon fiable.

Une fois la position choisie dans cet onglet, elle revient **automatiquement** remplir les
champs de la fenêtre restée ouverte sur l'appareil, et l'onglet de l'assistant se referme de
lui-même — rien à copier-coller. Si cette communication directe échoue pour une raison ou
une autre (bloqueur de fenêtres, onglet ouvert isolément plus tard), l'assistant repasse
alors par l'adresse de la page elle-même pour transmettre la position ; l'effet pour vous est
identique, le remplissage reste automatique.

### 2. Localisation via Navigateur

Utilise la géolocalisation de votre propre navigateur, une seule fois, pour préremplir les
champs directement sur place — rien n'est envoyé ailleurs. Ce bouton n'apparaît que si la
page de l'appareil elle-même est chargée dans un contexte sécurisé (HTTPS) : sur l'immense
majorité des installations, l'interface de l'appareil est servie en HTTP simple sur le
réseau local, et la géolocalisation du navigateur n'y fonctionne pas — c'est précisément
pour ce cas que l'assistant externe (option 1) existe.

### 3. Saisie manuelle

Les champs Latitude/Longitude acceptent aussi une saisie ou un collage direct. Collez les
deux valeurs d'un coup au format `latitude, longitude` : elles se répartissent
automatiquement dans les deux champs. Un bouton de collage assisté est proposé quand le
navigateur le permet ; sinon, `Ctrl+V` (ou l'appui long sur mobile) fait l'affaire.

## Enregistrer

**Appliquer** enregistre la position. **Effacer** la retire (l'appareil repasse à l'état non
configuré, et toute programmation au lever/coucher du soleil reste inactive tant qu'aucune
position n'est renseignée).

## L'assistant externe, en détail

L'assistant ouvert par **Localisation via assistant GitHub** propose deux façons d'obtenir la
position, qui alimentent ensuite le retour automatique vers l'appareil décrit plus haut.

### Détection automatique

**Détecter ma position** demande la position au navigateur, qui vous demandera votre accord.
C'est le chemin le plus court, et le plus discret : la position **ne part nulle part**, elle
reste dans la page jusqu'à son retour vers l'appareil.

Selon la machine, la précision vient du GPS, du Wi-Fi environnant ou de l'adresse réseau —
largement assez dans tous les cas.

Si vous refusez l'autorisation, ou si le navigateur ne sait pas répondre, la page vous le dit
et il reste la saisie manuelle ou la recherche par ville.

### Recherche par ville

Tapez une **ville ou un code postal**, éventuellement en filtrant par pays, puis choisissez
une suggestion dans la liste. La position n'est retenue qu'à ce choix.

Cette recherche interroge **OpenStreetMap** : le nom que vous tapez sort de votre machine.
C'est le seul endroit de tout le parcours où cela se produit. Si cela vous gêne, la détection
automatique ne l'exige pas.

## En cas de refus ou d'erreur

| Message | Ce qu'il veut dire |
|---|---|
| *Votre navigateur ne prend pas en charge la géolocalisation* | le navigateur n'a pas l'interface requise |
| *Accès à la position refusé ou indisponible* | vous avez refusé l'autorisation, ou le système n'a pas su localiser la machine — saisissez les coordonnées manuellement |
| *La latitude/longitude doit être comprise entre…* | une valeur hors plage a été saisie à la main |
| *Lecture automatique du presse-papiers indisponible ici* | collez avec `Ctrl+V`, ou appui long puis « Coller » sur mobile |
| *Aucun résultat* (recherche par ville) | orthographe, ou filtre pays trop restrictif — réessayez sans le filtre |
| *La recherche a échoué* (recherche par ville) | pas d'accès à Internet, ou OpenStreetMap indisponible |
