# Autoday_fan_ha
un template yaml pour piloter un ventilateur de plafond Autoday via HomeAssistant

Ce template a été créé pour piloter un ventilateur de la marque Autoday. Il utilise une télécommande RF (433Mhz) et n'est pas connectable nativement à un système domotique.

J'ai donc pris l'option d'utiliser un module esp32 couplé à un CC1101 pour piloter ce ventilateur. Sur le modèle de ce qu'à réalisé David_Simon qui m'a bcp inspiré:
https://forum.hacf.fr/t/controler-des-volets-dooya-rf433-avec-un-esp32-cc1101-via-esphome/75687

Une bonne partie de ce code a été généré par IA, merci à "Claude" qui a comblé mes lacunes en codage.

## Prérequis matériel: 

- un ESP32
- un module CC1101
- 8 fiches DUPONT

<img width="300" height="300" alt="c1101" src="https://github.com/user-attachments/assets/bb713e72-26cf-4f4a-aa34-5e76f7ca607a" />
<img width="300" height="300" alt="esp32" src="https://github.com/user-attachments/assets/a0e9a5fa-a696-40a5-9f37-797f6bac8e78" />

## Prérequis Logiciel
- Une instance HomeAssistant
- L'application ESPhome

## Cablage : 

<table>
<tr>
<td>Pin CC1101</td><td>Nom</td><td>ESP32 GPIO</td><td>Fonction</td>
<tr><td>1 	</td><td>GND 	</td><td>GND 	    </td><td>Masse</td></tr>
<tr><td>2 	</td><td>VCC 	</td><td>3V3 	    </td><td>Alimentation 3.3V</td></tr>
<tr><td>3 	</td><td>GDO0 	</td><td>GPIO 4 	  </td><td>TX (Emission données RF)</td></tr>
<tr><td>4 	</td><td>CSN 	</td><td>GPIO 5 	  </td><td>SPI Chip Select</td></tr>
<tr><td>5 	</td><td>SCK 	</td><td>GPIO 18 	</td><td>SPI Clock</td></tr>
<tr><td>6 	</td><td>MOSI 	</td><td>GPIO 23 	</td><td>SPI MOSI</td></tr>
<tr><td>7 	</td><td>MISO 	</td><td>GPIO 19 	</td><td>SPI MISO</td></tr>
<tr><td>8 	</td><td>GDO2 	</td><td>GPIO 17 	</td><td>RX (Réception données RF)</td></tr>
</table>


## Utilisation
* Charger le fichier Yaml dans Esphome et flasher le ESP32
* Modifier les variables / substitutions pour correspondre à votre environnement.
* Compiler
* Activer le toggle "Mode Capture RF"

* Afficher les logs du module et utiliser la télécommande du ventilateur, chaque appui renverra les trames RF:
  - Trame RAW : à utiliser pour envoyer les commandes via les scripts
  - Préfixes Bits : a reporter dans les substitutions pour la détection de la télécommande.

Une fois les touches traitées, vous pouvez desactiver les logs pour limiter la charge sur l'ESP32


Une fois les commandes adaptées avec vos captures, vous pourrez utiliser le ventilateur avec sa télécommande ou dans HA directement, avec le retour d'état si la télécommande est utilisée.

Point de vigilance : le script temporise les envois de trames et peut donc manquer certaines touches si les appuis sont trop rapprochés. Comme tout protocole RF, l'environnement peut impacter le fonctionnement et la qualité de réception.
