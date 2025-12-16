# Rendu du TP IOT avec le Home trainer

## Contenue des composent générique: introduction

Dans ce TP nous avons utilisé un oxymètre de poul/capteur cardiaque et un capeur cardiaque (ECG). A l'aide de node-RED et de MQTT nous avons pu créé un dashbord qui nous permets de mieux visualiser les résultats obtenu de ces 2 capteurs. Grace à cela nous avaons pu les compârer.



/// photo du circuit intégralle a metre ici

## Aperçu: 

Grace a existance d'une application Node-RED qui contrôle les sorties des led et reçoit les lectures des capteurs de l’cardiaque/ECG/bouton via le protocole de communication MQTT. L’application Node-RED fonctionne sur un Raspberry Pi.

Ci-dessous nous pouvons retrouver un schéma nous montrant le montage descriptif de ce projet:

// photo du montage final

## Prérequis

Afin de réaliser se projet, il est nécessaire d'installer node-RED, mqqt broker ... Pour cela vous pouvez retrouver ci-dessous les liens affin de procéder a leurs installations.

* Vous devriez connaître le Raspberry Pi – [lisez Commencer avec le Raspberry Pi](https://randomnerdtutorials.com/getting-started-with-raspberry-pi/).
* Vous devriez avoir le système d’exploitation Raspbian installé dans votre Raspberry Pi – [lisez Installer Raspbian Lite, Activer et se connecter avec SSH](https://randomnerdtutorials.com/installing-raspbian-lite-enabling-and-connecting-with-ssh/).
* Vous devez [installer Node-RED sur votre Pi](https://randomnerdtutorials.com/getting-started-with-node-red-on-raspberry-pi/) et le [tableau de bord Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-dashboard/).
* [Apprenez ce qu’est MQTT et comment il fonctionne](https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/).

Si vous aimez la domotique et souhaitez en savoir plus sur Node-RED, Raspberry Pi et Arduino, nous vous recommandons d’essayer le cours : [Construire un système d’automatisation domestique avec Node-RED, ESP8266 et Arduino](https://randomnerdtutorials.com/build-a-home-automation-system-for-100/).

## Composants nécessaires :

### Liste des composants basique:

* Bouton x 1
* Résistances x 3
* led x 3 
* Breadboard
* Fils de démarrage

<p align="center">
  <img src="https://github.com/user-attachments/assets/f8d43000-d165-43ee-a151-1d146323d809" alt="Image centrée">
</p>

Nous avons fait le choix d'ajouter des led pour un suivi des information cardiaque plus simple, pédagogique et parlant. En effet, lorsque Les batement du coeur sont entre inferieur a 85 la led vert est allumé. Si le batement est entre 85 et 120, la led jaune s'allume. Si le batement du coeur est supérieur à 120bpm, la led rouge s'allume.
Ci-dessous, nous pouvons voir les montages intermédiaires des branchement des leds/bouton sur l'arduino : 

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/558ed3d5-94ce-4c3a-ad08-146d26d8c707" alt="Image 1" width="420">
  <img src="https://github.com/user-attachments/assets/0b288bc0-7de9-44a8-8881-a383ae6df3e3" alt="Image 2" width="450">
</div>

Le shcéma regroupé de c'est deux dernier est :

<p align="center">
  <img src="https://github.com/user-attachments/assets/0051223d-bdcf-4279-8ab0-3f53d48f3d78" alt="Image centrée">
</p>

<p align="center">
  <img src="https://media.discordapp.net/attachments/1417201872288088106/1441457471808999474/IMG_20251121_165641.jpg?ex=6921dd62&is=69208be2&hm=fdaa5279f912cdef69d6d3a4b71b24a42b6efbc998f5528a3490b8faf545873d&=&format=webp&width=788&height=1050" alt="Image centrée">
</p>

### Le capteur de SPO2/capteur cardiaque (Gravity Heart rate and Oximeter Sensor V1.0.0 DFROBOT)

Ce capteur nous fournie une donner sur la SPO2, c'est a dire la proportion de 02 présente dans le sang ainsi que le rythme cardiaque.
Le composant sans les branchement est le suivant :

<p align="center">
  <img src="https://www.podconsultsbutik.dk/cache/3/4/5/0/6/6/6/gravity-max30102-ppg-heart-rate-and-oximeter-sensor-i2cuart-fit-500x500x75.webp" alt="Image centrée">
</p>

Afin de le connecter a l’Arduino, il a fallut le brancher a ce dernier. 
Le composant et ses branchement:

<p align="center">
  <img src="https://github.com/user-attachments/assets/7c37ff15-ebe7-4b77-8540-8479379d56d1" alt="Image centrée">
</p>

Par conséquent:

* Board Label | Arduino Connection
* D/T         | SDA
* C/R         | SCL
* GRD         | GND
* VCC         | 5V


<p align="center">
  <img src="https://media.discordapp.net/attachments/1417201872288088106/1440984222750740491/IMG_20251120_093507.jpg?ex=692024a2&is=691ed322&hm=8de38d53ded39c7dd9e95d5b033d1ba61acd6299a8e53284b5f74db40b46493e&=&format=webp&width=788&height=1050" alt="Image centrée">
</p>

[La documentation du capteur présenté ci-dessus](https://www.dfrobot.com/product-2529.html)

### Capteur cardiaque (ECG)

Le capteur ECG transmet des Hertz à l'Arduino il permet plusieurs choses. Il permet principalement de tracé une courbe d'un électrocardiogramme mais nous pouvons extraire de ce dernier les bpm/min.

<p align="center">
  <img src="https://www.dhm-online.com/4841737-large_default/sparkfun-single-lead-heart-rate-monitor-ad8232.jpg" alt="Image centrée">
</p>

* Board Label | Pin Function      | Arduino Connection
* GND         | Ground            | GND
* 3.3v        | 3.3v Power Supply | 3.3v
* OUTPUT      | Output Signal     | A0
* LO-         | Leads-off Detect -| 11
* LO+         | Leads-off Detect +| 10
* SDN         | Shutdown          | Not used



[La documentation du capteur présenté ci-dessus](https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all)

Les branchements avec l'arduino

<img src="https://media.discordapp.net/attachments/1417201872288088106/1441012036958945404/IMG_20251120_095206.jpg?ex=6921900a&is=69203e8a&hm=af0e742754890badd1613ff1b3e2253c91ca08510b25e44cd1768ae48cf6ff36&=&format=webp&width=690&height=920" alt="" width="450" height="600">

<img src="https://media.discordapp.net/attachments/1417201872288088106/1441012036250370098/IMG_20251120_095225.jpg?ex=6921900a&is=69203e8a&hm=26c2b2b17aa88b18370961ba0bf04d6422218918c25ab8d68f46e830a55a19bd&=&format=webp&width=690&height=920" alt="" width="450" height="600">

### Les branchements des composant de santé

<img src="https://media.discordapp.net/attachments/1417201872288088106/1441012038414372874/IMG_20251120_095200.jpg?ex=6921900a&is=69203e8a&hm=753bca255a1fe58634889f157ccf667dadaf564b9e50f9ea4361d8883dbceb64&=&format=webp&width=690&height=920" alt="" width="450" height="600">


## Schéma du montage final 

// schéma du montage final


## Node-Red et c'est fonctionnalité

### Les diverses transformation et filtres du signal

Dans le node-red, nous récupérons les donné du capteur ECG et du capteur SPO2-BPM. Grace à c'est donné nous pouvons faire différentes actions. 
Afin de pouvoir exploité les donné et les comparé nous avons fait le choix de "lissé" les résultat. Pour cela, nous avons fait une moyenne des 5 derniere valeur transmise que nous stockons dans un tableau. Au fur et a mesure du temps, la moyenne se met à jour en remplacent la dernière valeur de la moyenne par la nouvelle valeur reçu. Le tableau ce mets alors à jour et la nouvelle moyenne est calculé. Cette moyenne est faites dans le node-RED que pour le capteur de pouls. Nous faisons la même moyenne pour le capteur ECG mais dans le code directement. Nous avons decidé de faire la fonction de part et d'autre afin de comparer la complexité de mise en place des deux solutions mais aussi afin de voir l'efficacité de node-RED dans c'est cas la. La fonction dans node-RED est :

// photo

De plus, nous avons fait le choix de filtrer les valeurs reçu. Quand les valeurs sont entre 50 et 1 nous ne les prenons pas. Quand la valeurs est 0 ou -1 en fonction du capteur, cela signifi que le capteur ne capte rien. dans c'est cas la nous renvoyons 0.

//photo du filtre

Avec ce système, nous avons affiché des "jauges" (pour chaque capteur) qui nous permettent de suivre le rythme cardiaque mesuré. Nous avons fait le choix de mettre un code couleur afin que la jauge soit plus parlante pour l'utilisateur. Par conséquent, nous avons 4 couleurs, le noir (0-50 bpm), le vert (50-85 bpm), le jaune (85-140 bpm) et le rouge (140 bpm et plus). 
Node-RED gere l'activation de ces leds. En effet, quand la valeur de la moenne du bpm/min est dans le vert de la jauge du capteur de pouls, nod-RED envoie comme message "vert" à arduino. Il en est de même pour la led jaune et la rouge. lorsque la jauge indique une valeur se situant dans le jaune, il renvoie "jaune" et lorsqu'elle est dans le rouge, il renvoie "rouge". 


// photo code

Sur le board cela nous affiche ceci : 

<p align="center">
  <img src="https://github.com/user-attachments/assets/64b66d22-5ca5-4bea-9dc2-a2b13213449a" alt="Image centrée">
</p>

Une courbe est aussi disponible. Cette dernière nous permet de comparer les donner fourni par les deux capteurs. Grace à cela, nous avons pu comparer la performance et les différence d'utilisation des deux capteurs.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fa9bf4b6-7ea7-4265-8b06-ae87d78953da" alt="Image centrée">
</p>

Il a été mis en place un bouton dans le circuit électrique qui permet d'envoyer un signal a node-RED. Ce dernier sert à envoyer une liste vide au graphique afin que celui-ci ce réinitialise.

Le board ce présente comme suit :

<p align="center">
  <img src="https://github.com/user-attachments/assets/7f224362-115f-4942-83e3-d03b2fe6fba8" alt="Image centrée">
</p>

### Import de notre node-RED

Avant de créer le flow, vous devez avoir installé dans votre Raspberry Pi :

* [Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-on-raspberry-pi/)
* [Tableau de bord Node-RED](https://randomnerdtutorials.com/getting-started-with-node-red-dashboard/)
* [Courtier Mosquitto](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)

Ensuite, importez le flux Node-RED fourni. Allez dans le [dépôt GitHub](https://github.com/Gueyvelian/IOT-S7.git) et copiez le code fourni.

Ensuite, dans la fenêtre Node-RED, en haut à droite, sélectionnez le menu, puis allez dans Importer > presse-papier.

<img width="523" height="291" alt="image" src="https://github.com/user-attachments/assets/24d7d0ab-5032-4442-a20b-9f5955b345d9" />

Ensuite, collez le code fourni et cliquez sur Importer.

Les nœuds suivants doivent se charger :

// photo

Après avoir effectué des modifications, cliquez sur le bouton Déployer pour enregistrer toutes les modifications.

<img width="138" height="40" alt="image" src="https://github.com/user-attachments/assets/1ec76040-f5c7-4abe-b44f-3e49f9865466" />

Maintenant, votre application Node-RED est prête. Pour accéder à l’interface Node-RED et voir à quoi ressemble votre application, accédez à n’importe quel navigateur de votre réseau local et tapez :

http://Your_RPi_IP_address:1880/ui

Dans la fenetre qui souvre vous pouvez voir le graphe ainsi que les 2 jauges.

## Explication de portion de code


## Démo en vidéo

