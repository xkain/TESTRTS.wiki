> [!WARNING]
> **Page non encore vérifiée pour la v3.0.0.** Ce contenu vient tel quel de l'ancienne page
> "Configurer le Système" (section Firmware), lors de la scission vers
> [Général](Général) — à retravailler avec la même rigueur que les autres pages (vérification
> du code) avant de la considérer fiable.

Cet onglet (`Système → Firmware`) permet de surveiller l'état de santé de votre ESP32, de
gérer les mises à jour, de consulter les crédits du projet et de sauvegarder & restaurer vos
configurations.

* **Puce & Processeur** : Modèle d'ESP32 et fréquence de fonctionnement (généralement
  Dual-Core @ 240 MHz).
* **Mémoire Vive (RAM)** : Affiche la mémoire disponible.
    * *Niveau Min / Bloc Max* : Informations techniques sur la fragmentation pour
      diagnostiquer la stabilité.
* **Mémoire Flash** : Affiche l'espace total, disponible et utilisé du stockage de votre
  appareil ainsi que la vitesse d'horloge du système en MHz.
* **État de mise à jour** : L'interface informe de l'état du système via un bandeau de
  statut coloré ; lorsqu'une mise à jour est disponible, le bandeau prend une couleur rouge
  et indique quelle version est disponible.
* **GitHub Mise à jour** : Permet de lancer la mise à jour automatique (Firmware +
  Application) directement depuis le dépôt du projet.

  | Type | Tag / Nom | État | Utilisation recommandée |
  | :--- | :--- | :--- | :--- |
  | **Stable** | `vX.Y.Z` | 🟢 Release | Officielle, testée pour un usage quotidien. |
  | **Bêta** | `vX.Y.Z-PRE` | 🟡 Pre-release | Pour essayer les correctifs avant la sortie officielle. |
  | **Alpha** | `Main-Experimental` | 🔴 Experimental | Code en cours d'écriture, potentiellement instable. |

* **Mise à jour Firmware** : Sélectionner et flasher manuellement le fichier cœur du système
  (`.bin`) en local.
* **Mise à jour Application** : Sélectionner et mettre à jour uniquement la partition
  LittleFS, utilisée pour l'interface web. Idéal pour les corrections graphiques rapides.
* **Vider le cache** : Après une mise à jour, force le navigateur à charger la nouvelle
  interface si des bugs d'affichage persistent.
* **Mainteneur du projet**, **Documentation**, **Crédits** : liens annexes.

## Périphériques matériels

Le témoin LED de statut se configure ici — voir
[Mode Récupération (Recovery)](Mode-Récupération-(Recovery)#signal-visuel) pour le contexte
de ce réglage.

## Sauvegarde et restauration

* **Sauvegarder** : génère un fichier contenant l'intégralité de la configuration actuelle.
* **Restaurer** : une fenêtre permet de sélectionner un fichier de sauvegarde et de choisir
  précisément quels éléments restaurer (réseau, MQTT, équipements, etc.) — voir aussi
  [Mode Récupération (Recovery)](Mode-Récupération-(Recovery)) pour le mécanisme de
  réinitialisation associé.
