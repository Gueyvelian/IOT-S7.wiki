# Rendu du TP IOT avec le Home trainer

## Contenue des composent générique: introduction

Dans ce TP nous avons utilisé un oxymètre de poul/capteur cardiaque et un capeur cardiaque (ECG) qui est sencé etre plus préci. nous verrons par la suite les avantage et utilité de chacun et pour finir nous verrons quel composant et utilisable ou non dans notre projet de home Trainer.

/// photo du circuit intégralle a metre ici

## Aperçu: 

Ci-dessous nous pouvons retrouver un shémat nous montrant le montage descriptif de ce projet:

// photo du montage final

## Prérequis

Afin de réaliser se projet, il est nécessaire d'installer node-RED, mqqt broker ... Pour cela vous pouvez retrouver ci-dessous les liens affin de procéder a leurs installations.

## Composants nécessaires :

### Le capteur de SPO2/capteur cardiaque (Gravity Heart rate and Oximeter Sensor V1.0.0 DFROBOT)

Ce capteur nous fournie une donner sur la SPO2, c'est a dire la proportion de 02 présente dans le sang ainsi que le rythme cardiaque.
Le composant sans les branchement est le suivant :

<img src="https://cdn1.botland.store/109008-large_default/gravity-max30102-heart-rate-and-oximeter-sensor-dfrobot-sen0518.jpg" alt="" width="300" height="300">

Afin de le connecter a l’Arduino, il a fallut le brancher a ce dernier. 
Le composant et ses branchement:

<img src="https://dfimg.dfrobot.com/enshop/image/data/SEN0518/Connection-Diagram-w-Arduino_0x0.png.webp" alt="" width="400" height="400">

Par conséquent:

* Board Label | Arduino Connection
* D/T         | SDA
* C/R         | SCL
* GRD         | GND
* VCC         | 5V

<img src="https://media.discordapp.net/attachments/1417201872288088106/1440984222750740491/IMG_20251120_093507.jpg?ex=692024a2&is=691ed322&hm=8de38d53ded39c7dd9e95d5b033d1ba61acd6299a8e53284b5f74db40b46493e&=&format=webp&width=788&height=1050" alt="" width="600" height="600">

[La documentation du capteur présenté ci-dessus](https://www.dfrobot.com/product-2529.html)

### Capteur cardiaque (ECG)

<img src="https://www.dhm-online.com/4841737-large_default/sparkfun-single-lead-heart-rate-monitor-ad8232.jpg" alt="" width="300" height="300">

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

### Liste des composants adjassant:

* Bouton X 1
* Résistances X 3
* led X 3 

Nous avons fait le choix d'ajouter des led pour un suivi des information cardiaque plus simple, pédagogique et parlant. En effet, lorsque Les batement du coeur sont entre inferieur a 85 la led vert est allumé. Si le batement est entre 85 et 120, la led jaune s'allume. Si le batement du coeur est supérieur à 120bpm, la led rouge s'allume.
Ci-dessous, nous pouvons voir le montage intermédiaire (les leds ne sont pas encore connecter mais cela permet de visualiser le montage effectué): 

<img src="https://media.discordapp.net/attachments/1417201872288088106/1441457471808999474/IMG_20251121_165641.jpg?ex=6921dd62&is=69208be2&hm=fdaa5279f912cdef69d6d3a4b71b24a42b6efbc998f5528a3490b8faf545873d&=&format=webp&width=788&height=1050" alt="" width="450" height="600">
## Schéma du montage final 

// schéma du montage final


## Node-Red et c'est fonctionnalité
Dans le node-red, nous récupérons les donné du capteur ECG et du capteur SPO2-BPM. Grace à c'est donné nous pouvons faire différentes actions. 
Afin de pouvoir exploité les donné et les comparé nous avons fait le choix de "lissé" les résultat. Pour cela, nous avons fait une moyenne des 5 derniere valeur transmise. Au fur et a mesure du temps, la moyenne se met a jour en remplacent la dernière valeur de la moyenne par la nouvelle valeur reçu En effet, nous avons pu afficher des "jauge" (pour chaque capteur) qui nous permettent de suivre le rythme cardiaque mesuré. Nous avons fait le choix de mettre un code couleur afin que la jauge soit plus parlante pour l'utilisateur. Par conséquent, nous avons 4 couleurs, le noir (0-50 bpm), le vert (50-85 bpm), le jaune (85-120 bpm) et le rouge (120 bpm et plus). 
Une courbe est aussi disponible. Cette dernière nous permet de comparer les donner fourni par les deux capteurs. Grace a cela, nous avons pu comparer la performance et les différence d'utilisation des deux capteurs.

## Explication de portion de code


// autre page
## Différence des résultats entre 2 Capteurs

Lorsqu'on compare les résultats garce au node-red, nous pouvons voir que l'ECG à tendance à avoir un signal un peu plus faible qui peut etre du au movais placement des patch. Cela ce traduit par des BPM/min transmit plus bas.
Le deuxième capteur n'a pas se défaut. De plus, cela arrive au deux capteur de ne pas toujours réceptionné les données.
Cependant, même si le premier capteur à tendance à avoir un signal un peut plus faible, nous avons put voir grace au graphique des 2 courbes, que les deux courbes se suive se qui signifie que les deux capteurs fonctionnes.

## Différence d'utilisation

Pour le capteur SPO2-BPM, son utilisation est assez simple. en effet, il sufi de posé son doigt dessus, si nous l'enlevont il transmet comme signal -1. (Sur node-red nous avons fait en sorte que le message transmis dans se cas la soit 0 pour une cohérence des donné plus optimal.)

Pour le capteur ECG-BPM, son utilisation est plus complexe. En effet, comme vu au début de ce wiki, ce capteur s’utilise en placent des patch sur le corps. Le problème est que la mise en place reste approximative étant donné les endroit des patch. De plus, les patchs ont tendance a ne plus adhérer au bout de 5 utilisation se qui rends sont utilisation plus complexe que le SPO2/BPM.

# Utilisation optimal pour le home trainer

Dans le projet de home trainer, nous pensons qui serait plus simple d'utilisation le capteur SPO2-BPM. En effet se capteur evite les donné qui peuvent etre un peu basse a cause du movais placement de ce dernier. De plus, il est assez simple d'utilisation contrairement a l'ECG-BPM qui nous lit a la machine le temps de l'utilisation.

