Commencez par cliquer sur le Bouton **AJOUTER ÉQUIPEMENT** cela vous permettra d'accéder à la page de création d'une "identité numérique" pour votre appareil. Pour que le système fonctionne parfaitement et reste synchronisé avec vos télécommandes physiques, il a besoin de connaître les caractéristiques techniques de votre moteur (Nom, Type, temps de course, type de protocole, etc.).

<img width="1200" alt="Capture d’écran 2026-05-20 à 11 24 23" src="https://github.com/user-attachments/assets/c1731102-23e0-4d06-bc6d-17cfaeede0be" />


### Caractéristiques Techniques
* **Capacité** : ESPSomfy-RTS peut gérer jusqu'à **30 moteurs**.
* **Adresse Radio** : Un identifiant unique (24-bit). L'appareil en génère un par défaut (basé sur l'adresse MAC). **Ne le changez pas après l'appairage.**
* **Temps de course (Timing)** : Le temps en secondes pour faire un trajet complet.
* **Télécommande liée (Linke Remote)** : Télécommande physique déjà existante que l'ESPSomfy-RTS doit surveiller pour rester synchronisé.
* **Capteur** : Si votre appareil dispose de capteur solaire par exemple, vous pourrez l'activer ici.


## Configuration d'un équipement (Détails)

Chaque équipement possède des paramètres spécifiques qui permettent d'ajuster sa précision et son comportement radio. Voici la description détaillée de chaque champ:


### Identification et Type
* **Nom** : Identifiant de l'équipement (ex: *volet Salon*). Limité à **20 caractères**. Vous pouvez utiliser n'importe quel caractère imprimable.
* **Pièce** : Permet d'assigner l'équipement à une zone (par défaut : **Accueil**). Voir [Pièces (Rooms)](Pièces-(Rooms)) pour la gestion des pièces elles-mêmes. Le bouton **+** juste à côté du sélecteur permet d'en créer une nouvelle sans quitter cette fiche.
* **Type** : Définit l'icône et les boutons de contrôle. Le type identifie aussi les fonctions disponibles (ex: seuls les stores ont une gestion d'inclinaison/Tilt).


   Le choix du type détermine l'icône affichée ainsi que les contrôles disponibles sur l'interface.

   | Icône | Nom | Description | Fonctions |
   | :---: | :--- | :--- | :--- |
   | ![Roller Shade](https://github.com/user-attachments/assets/cfe3c9dc-bcd2-41dd-8424-da4806c34011) | **Store enrouleur** | Toile pleine qui s'élève ou s'abaisse via un tube rotatif supérieur. | Haut, Bas, My, Soleil |
   | ![Shutter](https://github.com/user-attachments/assets/d8a43f3e-0083-47ba-be9f-1329e71ac5a6) | **Volet** | Tablier composé de lames articulées s'enroulant dans un coffre. | Haut, Bas, My, Soleil |
   | ![Blind](https://github.com/user-attachments/assets/18c205d2-261b-48bd-91fe-1884e45ce93f) | **Store vénitien** | Lames reliées par des cordons. Inclut souvent un mécanisme d'inclinaison (Tilt). | Haut, Bas, My, Tilt, Soleil |
   | ![Drapery Left](https://github.com/user-attachments/assets/aba77bcb-0dac-448a-98fe-82035af283fd) | **Rideau (gauche)** | Tringle coulissante qui s'ouvre de la droite vers la gauche (fixé à gauche). | Haut, Bas, My, Soleil |
   | ![Drapery Right](https://github.com/user-attachments/assets/d13eaea2-0ca1-4a8a-b554-800fe0d887ea) | **Rideau (droit)** | Tringle coulissante qui s'ouvre de la gauche vers la droite (fixé à droite). | Haut, Bas, My, Soleil |
   | ![Drapery Center](https://github.com/user-attachments/assets/87567977-fd45-4cbf-a441-b8df6a6d735c) | **Rideau (centre)** | Rideau à deux panneaux s'ouvrant depuis le centre vers les côtés. | Haut, Bas, My, Soleil |
   | ![Awning](https://github.com/user-attachments/assets/c242cc14-d57c-4d1b-87c9-948f6bbce7fe) | **Store banne** | Mécanisme horizontal qui se déploie pour couvrir une zone (terrasse). | Haut, Bas, My, Soleil |
   | ![Garage 1](https://github.com/user-attachments/assets/c264f57a-4377-40fc-abbd-7f61b7961cc1) | **Garage (1 bouton)** | Moteur avec une seule fonction cyclique (Toggle), sans position mémorisable. **Note :** privilégiez la version 3 boutons si possible. | Cycle |
   | ![Garage 3](https://github.com/user-attachments/assets/c264f57a-4377-40fc-abbd-7f61b7961cc1) | **Garage (3 boutons)** | Porte de garage utilisant des commandes distinctes : Ouvrir, Fermer et Stop. | Haut, Bas, My |
   | ![Switch 1](https://github.com/user-attachments/assets/b6f6dc10-7a66-4c10-a734-b544cc4f2b42) | **Interrupteur (1 bouton)** | Simple bascule On/Off sur une seule broche, sans position mémorisable. | Cycle |
   | ![Switch 2](https://github.com/user-attachments/assets/b6f6dc10-7a66-4c10-a734-b544cc4f2b42) | **Interrupteur (2 boutons)** | Une broche pour l'activation, une pour la désactivation. | Haut, Bas |
   | ![Gate Left](https://github.com/user-attachments/assets/57b4b929-dcea-4e42-997c-de6f7e526441) | **Portail (gauche)** | Trois commandes distinctes : Ouvrir, Fermer, Stop. Vantail représenté à gauche. | Haut, Bas, My |
   | ![Gate Center](https://github.com/user-attachments/assets/148a6d29-0e8f-48f9-ad72-cfbff06c2def) | **Portail (centre)** | Trois commandes distinctes : Ouvrir, Fermer, Stop. Portail à deux battants. | Haut, Bas, My |
   | ![Gate Right](https://github.com/user-attachments/assets/ff351bc2-cd2b-4ee8-988e-6f2618e4813a) | **Portail (droit)** | Trois commandes distinctes : Ouvrir, Fermer, Stop. Vantail représenté à droite. | Haut, Bas, My |
   | ![Gate Left](https://github.com/user-attachments/assets/57b4b929-dcea-4e42-997c-de6f7e526441) | **Portail 1 bouton (gauche)** | Même principe que Garage (1 bouton), pour un portail à vantail gauche. | Cycle |
   | ![Gate Center](https://github.com/user-attachments/assets/148a6d29-0e8f-48f9-ad72-cfbff06c2def) | **Portail 1 bouton (centre)** | Même principe que Garage (1 bouton), pour un portail à deux battants. | Cycle |
   | ![Gate Right](https://github.com/user-attachments/assets/ff351bc2-cd2b-4ee8-988e-6f2618e4813a) | **Portail 1 bouton (droit)** | Même principe que Garage (1 bouton), pour un portail à vantail droit. | Cycle |


   > **Conseil pour les portes de garage :** Même si votre télécommande physique n'a qu'un bouton, essayez le type **Garage (3-button)**. La plupart des moteurs récents gèrent nativement les ordres séparés, ce qui est beaucoup plus fiable pour l'automatisation.

   > **Type Interrupteur sélectionné :** trois champs supplémentaires apparaissent — **Mode de
   > sortie** (maintenu ou impulsion), **Temps d'impulsion** et **Vocabulaire d'état** (On/Off,
   > Allumé/Éteint, Ouvert/Fermé, Actif/Inactif). Détails sur la page
   > [Contrôle des moteurs avec GPIO](Contrôle-des-moteurs-avec-GPIO).



* **Protocole** : Généralement **RTS** (56-bit). Vous avez néanmoins le choix d'utiliser `RTW`, `RTV`, `IO-Relay` ou `IO_Remote`.
    * **RTS** : Protocole standard.
    * **RTW** : Ce protocole est apparu en Europe sous la marque ASA Motors.
    * **RTV** : Variante du protocole où les moteurs sont marqués pour fonctionner à **433.92 MHz**.
    * _Pour **IO-Relay** et **IO_Remote** : Veuillez vous référer à la page [Contrôle des moteurs avec GPIO](Contrôle-des-moteurs-avec-GPIO)._
      > _Si vous avez par exemple défini **RTW** lors que la configuration de la Radio alors **RTW** sera proposé par defaut._
* **Bits** : Vous pouvez choisir entre **56-bit** et **80-bit**. Les modèles à molette d'orientation (Tilt) utilisent souvent le **80-bit**, si vous avez défini **80-bit** lors que la configuration de la Radio alors **80-bit** sera proposé par defaut et vice-versa.
* **ID Équipement (Adresse)** : Un identifiant unique de 24 bits. 
  * Par défaut, il est généré à partir de l'adresse MAC de votre ESP32.
  * **Important :** Cette adresse doit être **unique** pour chaque canal et chaque télécommande à portée du module. L'algorithme interne vérifie l'unicité parmi les équipements déjà connus de l'ESPSomfy-RTS.
  * _**Note :** Ne modifiez jamais cet ID après avoir appairé l'équipement, sinon le moteur ne reconnaîtra plus les ordres._

---

### Visualisation

Cette partie vous permet d'observer le comportement de l'équipement directement pendant sa configuration. Cela vous évite de multiplier les allers-retours avec la page d'accueil pour tester vos réglages.

<img height="101" alt="Copie d&#39;écran_20260520_110837" src="https://github.com/user-attachments/assets/58a44f58-7725-4176-a9cf-632b8b26840d" />


> [!NOTE]
> Tant que vous n'avez pas cliqué sur le bouton **CRÉER** les boutons seront grisés et inactifs et vos réglages ne sont pas enregistrés.
> Vous devez cliquer sur le bouton **CRÉER** pour que la visualisation correspond à vos réglages.

---

### Temps de course et Inclinaison (Motor Timing)
Ces valeurs s'expriment en **secondes** (pas de 0,1 s), de 0,1 à 180 s (3 minutes maximum).
C'est le secret d'une synchronisation parfaite.

* **Temps montée / descente (s)** : Temps total pour une course complète.
* **Mode Assistant / Manuel** : Un commutateur en haut de cette section choisit comment régler
  ces temps — Manuel (saisie directe, par défaut à la création) ou Assistant (chronométrage
  guidé, par défaut sur un équipement existant). Voir
  [Assistant de Calibration](Assistant-de-Calibration) pour le détail complet de la procédure.
* **Compenser une zone morte** : à activer si le moteur continue de tourner quelques secondes à
  vide (jeu mécanique) sans que l'équipement bouge réellement. Révèle deux champs, **Zone morte
  montée (s)** et **Zone morte descente (s)**, mêmes bornes que les temps de course. L'assistant
  de calibration sait la mesurer automatiquement plutôt que de la saisir à la main — un
  équipement sans jeu mécanique n'en a pas besoin, c'est le cas le plus courant.

* **Type d’inclinaison** : Cette option apparaît uniquement si le type choisi est **Store Vénitien**.
    * **Aucun** : Aucun mécanisme d'inclinaison n'existe sur le store.
    * **Moteur inclinaison** : Un moteur séparé est installé dans le mécanisme du store ; il utilise des pressions longues sur les boutons de la télécommande pour incliner les lames.
    * **Intégré** : Les mécanismes d'inclinaison intégrés utilisent un seul moteur pour l'inclinaison et la levée. Ces mécanismes inclinent les lames jusqu'à l'ouverture complète avant de lever le store, et les inclinent jusqu'à la fermeture complète avant de le baisser.
    * **Inclinaison seule** : Seul le temps d'inclinaison peut être contrôlé.
    * **Inclinaison Euro** : Pour les moteurs d'inclinaison gérant les pressions courtes et longues.

* **Pas (Step Size - 80-bit uniquement)** : Si vous avez un moteur 80-bit, un curseur supplémentaire apparaît pour régler le "pas" de la molette d'inclinaison. Il faudra expérimenter pour trouver le bon ratio entre la levée (lift) et l'inclinaison (tilt).

<p align="center">
  <img alt="Réglage Step Size" src="https://github.com/user-attachments/assets/53470159-e318-4c74-a079-af81021aa25e" />
</p>


---

### Options et Comportements Avancés

#### Capteur Solaire & Inversions
* **Capteur solaire** : Active la gestion du soleil pour les moteurs compatibles. Une icône "Soleil" apparaîtra sur l'écran d'accueil pour activer/désactiver la fonction.
  
    <img width="471" src="https://github.com/user-attachments/assets/e0496fcb-2e0f-4de7-aa2e-2103dced03bd" />
 
  
   _NOTE: Pour que cela fonctionne, un capteur physique doit être lié au moteur._

* **Commandes (Inverser)** : À utiliser si l'équipement descend quand vous appuyez sur "Monter". 
  > *Note :* Monter n'est pas descendre. Si c'est inversé, votre moteur est mal configuré et vous devriez normalement inverser le sens sur le moteur lui-même. Cette case vous permet toutefois d'enverser le comportement dans l'application.
* **Position (Inverser %)** : Par défaut, **100% = Fermé** (logique Somfy). Cochez cette case si vous tenez absolument à ce que 100% signifie "Ouvert".

#### Fiabilité et Fonctions Spéciales
* **Répéter commandes** : Par défaut, l'ordre est envoyé une fois, puis répété une fois. 
  > *Conseil :* Augmentez cette valeur (jusqu'à 20) pour les moteurs à batterie qui "s'endorment" et sont lents à se réveiller. Restez raisonnable : chaque répétition retarde d'autant les commandes suivantes, et l'ESP ne peut rien entendre quand il parle !
* **Favoris (Simuler)** : Si votre moteur ne supporte pas nativement l'enregistrement d'une position "MY", l'application simulera cet arrêt en calculant le temps de trajet nécessaire depuis n'importe quel point.
* **Retour lumineux** : Fait clignoter la LED de statut de l'appareil à chaque commande envoyée à
  cet équipement — pratique pour confirmer visuellement qu'un ordre est bien parti, sans ouvrir
  l'interface. N'apparaît que si une LED est configurée sur votre appareil (voir **Configurer le
  Système → Firmware → Témoin LED de statut**, ou nativement sur les
  [boîtiers officiels](Boîtiers-Officiels)).

---


Une fois les réglages validés et l'équipement créé via le bouton **CRÉER**, de nouvelles options apparaissent :

* **APPAIRER** : Voir [Appairage (Pairing)](Appairage-(Pairing)).
* **DÉFINIR CODE** : Voir [Définir Code (Rolling Code)](#définir-code-rolling-code) plus bas sur cette page.
* **LIER TÉLÉCOMMANDE** : Voir [Liaison Télécommande (Link Remote)](Liaison-Télécommande-(Link-Remote)).
* **Programmations** : Voir [Plannification](Plannification).
* **ENREGISTRER** : Enregistre vos modifications.

### 💡 Conseils

> [!IMPORTANT]
> **Le secret de la précision :** Prenez une minute pour chronométrer réellement vos équipements. Le poids du tablier fait que la montée est souvent plus lente que la descente. Si vous réglez ces temps précisément, votre interface sera toujours parfaitement synchronisée avec la réalité.

> [!TIP]
> **Moteurs "paresseux" (Batteries) :** Si un équipement ne répond pas de temps en temps (notamment ceux sur batterie qui "s'endorment"), augmentez le réglage **Répéter Commandes** à 2 ou 3. Cela force l'envoi du signal plusieurs fois pour être sûr de réveiller le moteur.

> [!NOTE]
> **Position favorite (MY) :** Si votre moteur ne supporte pas nativement la position "MY", cochez la case **Simuler la position favorite**. L'ESPSomfy-RTS calculera lui-même le temps nécessaire pour atteindre votre position préférée.


---


## Procédures liées

Trois actions de la fiche équipement ont désormais leur propre page, chacune réutilisable
en dehors du contexte de création :

- [Appairage (Pairing)](Appairage-(Pairing)) — enregistrer l'adresse de l'ESPSomfy-RTS dans la mémoire du moteur.
- [Liaison Télécommande (Link Remote)](Liaison-Télécommande-(Link-Remote)) — faire suivre une télécommande ou un capteur physique.
- [Plannification](Plannification) — programmer des déclenchements automatiques.

### Définir Code (Rolling Code)

L'ESPSomfy-RTS vous permet de modifier manuellement le "Rolling Code" d'un équipement. Cependant, cette fonctionnalité est à utiliser avec une **extrême prudence**.

> [!CAUTION]
> **Risque de désynchronisation :** Chaque commande envoyée incrémente ce code de 1 dans la mémoire du moteur. Si le code envoyé par l'ESPSomfy-RTS ne correspond pas à celui attendu par le moteur (à l'intérieur d'une petite fenêtre de tolérance), le moteur ignorera la commande par sécurité.

> [!NOTE]
> * **Utilité :** Cette option est principalement informative ou utile en cas de restauration d'une configuration sur un nouveau module.
> * **Conséquence d'une erreur :** Si vous désynchronisez le code, vous devrez probablement réinitialiser complètement la mémoire du moteur (procédure souvent fastidieuse).
> * **Conseil :** Vous pouvez cliquer sur le bouton **DÉFINIR CODE** juste pour satisfaire votre curiosité et voir la valeur actuelle, mais ne modifiez rien à moins de savoir exactement ce que vous faites. L'application veille sur vous, mais elle ne peut pas empêcher une erreur de saisie manuelle !


<img width="828" height="694" alt="Copie d&#39;écran_20260520_113445" src="https://github.com/user-attachments/assets/966a95fe-166c-404e-8d89-fe45996f2165" />

