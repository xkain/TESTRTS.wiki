<p align="center">
 <img width="1927" alt="banniereRTS" src="https://github.com/user-attachments/assets/5d253b64-b88f-4121-84c9-ea9d288d3e9a" />
</p>

<h1 align="center">Wiki ESPSomfy-RTS</h1>
<p align="center"><b>Une interface moderne et multilingue pour piloter simplement vos équipements RTS 433 MHz.</b></p>

---

### À propos du projet
Ce projet est un fork du firmware créé par **[rstrouse](https://github.com/rstrouse/ESPSomfy-RTS)**, qui en reste l'auteur d'origine. Cette version reprend l'intégralité de l'interface web et, depuis la **v3.0.0**, une refonte en profondeur du cœur du firmware.
*Les versions jusqu'à la v2.5.7 incluse restaient publiées sous les mêmes termes que le projet d'origine ; ce n'est plus le cas depuis — voir [NOTICE](https://github.com/xkain/ESPSomfy-RTS/blob/main/NOTICE) pour le détail de la licence et de la chaîne d'attribution.*

---

## Guide de Configuration

### 1. Matériel
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Préparez votre boîtier ou fabriquez-le</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="Boîtiers-Officiels">Boîtiers Officiels</a></b> : Fiche technique de mes boîtiers pré-assemblés, livrés déjà entièrement préconfigurés.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Composants">Composants</a></b> : Liste du matériel requis pour fabriquer un appareil ESPSomfy-RTS.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Contrôle-des-moteurs-avec-GPIO">Contrôle via GPIO</a></b> : Raccordement de boutons et commandes physiques.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Installateur-Web">Installateur Web</a></b> : Écrire le firmware sur la puce depuis le navigateur, sans rien installer.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 2. Premier Pas
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(31, 111, 235, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Configurer ESPSomfy-RTS à votre environnement local</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Configurer-le-Réseau">Configurer le Réseau</a></b> : Procédure pour vous connecter en <a href="/xkain/ESPSomfy-RTS/wiki/Configurer-le-Réseau#utiliser-une-connexion-wifi">Wi-Fi</a> et/ou en<a href="/xkain/ESPSomfy-RTS/wiki/Configurer-le-Réseau#utiliser-une-connexion-ethernet"> Ethernet</a> à votre réseau.</li>
          <li><b><a href="Général">Général</a></b> : identité de l'appareil, <a href="Sécurité-de-l'appareil">Sécurité</a>, <a href="Gérer-les-langues">Langues</a> et <a href="Tableau-de-bord">Tableau de bord</a>.</li>
          <li><b><a href="Firmware">Firmware</a></b> : diagnostic matériel, mises à jour et sauvegarde/restauration.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio">Configurer la Radio</a></b> : Ajustement des fréquences radio et <a href="/xkain/ESPSomfy-RTS/wiki/Configurer-la-Radio#journaux-logs">Logs</a>.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 3. Gestion Somfy RTS
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(163, 113, 247, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Créez votre installation virtuelle, lier vos moteurs et télécommandes</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Pièces-(Rooms)">Pièces (Rooms)</a></b> : Organiser et découper votre maison par zones.</li>
          <li><b><a href="EQUIPEMENTS">Équipements</a></b> : Ajouter vos équipements (volets, stores, portes de garage, portails…) et gérer l'<b><a href="Appairage-(Pairing)">Appairage</a></b>, les <b><a href="Liaison-Télécommande-(Link-Remote)">Télécommandes</a></b> ou les Rolling Codes.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/GROUPES-(Groups)">Groupes</a></b> & <b><a href="/xkain/ESPSomfy-RTS/wiki/RÉPÉTEUR-(Repeaters)">Répéteurs</a></b> : Centraliser vos commandes et étendre la portée du signal radio.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/TÉLÉCOMMANDE-VIRTUELLE-(Virtual-Remote)">Télécommande Virtuelle</a></b> : Simuler un émetteur physique depuis l'interface.</li>
          <li><b><a href="Plannification">Plannification</a></b> : Programmer des déclenchements automatiques, à heure fixe ou au lever/coucher du soleil.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

<br>

### 4. Intégrations & Domotique
<div style="border: 1px solid rgba(255, 255, 255, 0.15); overflow: hidden; width: 100%;">
  <table border="0" style="width: 100%; border-collapse: collapse; border-style: hidden;">
    <tr style="background-color: rgba(46, 160, 67, 0.12);">
      <td style="padding: 12px 15px; border-style: hidden; width: 99vw;"><b>Connectez vos équipements à vos serveurs et applications externes</b></td>
    </tr>
    <tr>
      <td style="padding: 15px; border-style: hidden; vertical-align: top;">
        <ul>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Intégrations#options-dintégrations-disponibles">Options de connectivité</a></b> : Vue d'ensemble des services d'intégrations vers d'autres systèmes.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Intégrations#mqtt">Protocole MQTT</a></b> : Paramétrage du broker pour vos serveurs tiers.</li>
          <li><b><a href="/xkain/ESPSomfy-RTS/wiki/Intégrations#home-assistant">Home Assistant</a></b> : intégration de ESPSomfy-RTS dans Home Assistant.</li>
        </ul>
      </td>
    </tr>
  </table>
</div>

---

## Maintenance & Reset
* **[Factory Reset](/xkain/ESPSomfy-RTS/wiki/Factory-Reset)** : Outil de réinitialisation pour restaurer l'appareil à son état "out-of-the-box" à deux paliers.
* **[Mode Récupération (Recovery)](Mode-Récupération-(Recovery))** : Point d'accès de réparation indépendant, pour un appareil dont la configuration ou l'interface web pose problème.



