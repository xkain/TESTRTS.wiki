Pour que l'ESPSomfy-RTS puisse suivre précisément la position de vos équipements, il doit "écouter" vos télécommandes physiques. Si vous ne liez pas vos télécommandes, l'interface affichera une position erronée dès que vous utiliserez un bouton réel.

Le bouton **LIER TÉLÉCOMMANDE** apparaît dans la fiche équipement une fois celle-ci créée — voir [EQUIPEMENTS](EQUIPEMENTS). Vous pouvez lier jusqu'à **7 canaux** par équipement.

> [!IMPORTANT]
> **Cas des Groupes :** Si vous avez une télécommande (ex: Telis 4 canaux) qui commande plusieurs équipements en même temps, vous devez lier ce canal à **chaque équipement** défini dans l'interface.

## Procédure de liaison

1.  **Ouvrez la liste** : Dans la fenêtre d'édition de l'équipement, cliquez sur le bouton **LIER TÉLÉCOMMANDE**. Une liste des télécommandes déjà liées s'ouvre, avec un bouton **Rechercher** en bas pour en lier une nouvelle.
2.  **Mise en écoute** : Cliquez sur **Rechercher** — l'interface passe en mode "écoute" et attend un signal radio.
3.  **Action physique** : Appuyez simplement sur un bouton de votre télécommande réelle (le bouton **MONTER** est le plus simple).
4.  **Détection automatique** : Dès que l'ESPSomfy-RTS entend le signal, il capture l'adresse de la télécommande et l'ajoute à la liste.


<img width="828" alt="Copie d&#39;écran_20260520_113543" src="https://github.com/user-attachments/assets/f520a33b-047b-447d-9888-6ad002d8d7a4" />

## La liste des télécommandes liées

Chaque télécommande liée apparaît sous forme de carte (*« Émetteur 1 »*, *« Émetteur 2 »*…),
avec deux lignes d'information :

- **ADDR** / **CODE** : l'adresse radio de la télécommande et son dernier code tournant reçu.
- **Signal** : la force du signal de la dernière trame reçue de cette télécommande précise, en
  dBm — pratique pour repérer une télécommande mal placée ou à portée limite, sans attendre un
  problème de commande. Cette valeur vit en mémoire (pas persistée), mais reste affichée après
  un redémarrage grâce à une sauvegarde locale dans le navigateur.

Une icône **poubelle** sur chaque carte retire la télécommande de la liste.

> [!NOTE]
> Vous pouvez lier autant de télécommandes ou de capteurs que vous le souhaitez à un même équipement.

<img width="877" alt="Copie d&#39;écran_20260520_113114" src="https://github.com/user-attachments/assets/86ea8168-6f24-478f-8095-2c9a0458b089" />

## Liaison des capteurs (Linking Sensors)

Si vous possédez des capteurs automatiques (comme le capteur de soleil/vent **Soliris** ou le capteur de vent **Eolis**), vous devez également les lier à vos équipements, exactement comme s'il s'agissait d'une télécommande manuelle.

Bien que ces capteurs n'envoient pas de commandes "bouton", l'ESPSomfy-RTS intercepte leurs signaux radio et les traduit en actions (ex: "Le vent souffle trop fort, le store remonte"). Sans cette liaison, votre interface ne saura pas que le store s'est replié par sécurité.

**Procédure pour les capteurs :**

La méthode est identique à celle d'une télécommande (**LIER TÉLÉCOMMANDE**), mais vous devez forcer le capteur à émettre un signal pendant que l'assistant est en écoute.

* **Options pour déclencher le signal :**
    * Faire tourner l'anémomètre (le "moulinet") rapidement (un sèche-cheveux ou un souffleur de feuilles font l'affaire).
    * Couvrir le capteur solaire pour simuler un changement de luminosité.
    * Appuyer brièvement sur le bouton **PROG** du capteur s'il en possède un.
    * *L'astuce de l'auteur :* Agiter un os de poulet cru en l'air jusqu'à ce que la fenêtre disparaisse. Ça n'aide pas techniquement, mais ça fera parler vos voisins et vous donnera une idée pour le dîner.

Une fois que l'ESPSomfy-RTS entend le signal du capteur, l'assistant se ferme et le capteur apparaît dans la liste des appareils liés.
