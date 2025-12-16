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

### Le capteur de SPO2/capteur cardiaque (Gravity Heart rate and Oximeter Sensor V1.0.0 DFROBOT)

Ce capteur nous fournie une donner sur la SPO2, c'est a dire la proportion de 02 présente dans le sang ainsi que le rythme cardiaque.
Le composant sans les branchement est le suivant :

<p align="center">
  <img src="https://www.podconsultsbutik.dk/cache/3/4/5/0/6/6/6/gravity-max30102-ppg-heart-rate-and-oximeter-sensor-i2cuart-fit-500x500x75.webp" alt="Image centrée">
</p>

Afin de le connecter a l’Arduino, il a fallut le brancher a ce dernier. 
Le composant et ses branchement:

<p align="center">
  <img src="https://dfimg.dfrobot.com/enshop/image/data/SEN0518/Connection-Diagram-w-Arduino_0x0.png.webp" alt="Image centrée">
</p>

Par conséquent:

* Board Label | Arduino Connection
* D/T         | SDA
* C/R         | SCL
* GRD         | GND
* VCC         | 5V


<p align="center">
  <img src="https://github.com/user-attachments/assets/7c37ff15-ebe7-4b77-8540-8479379d56d1" alt="Image centrée">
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
<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/3860159a-3333-4e5c-bb82-793d07e9ef15" alt="Image 1" width="450">
  <img src="https://github.com/user-attachments/assets/e4d6c142-c93e-4ac1-a8be-9d88e58d854d" alt="Image 2" width="420">
</div>

### Les branchements des composant de santé

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1db3c9b-6ee1-4f72-a305-6169fe17375a" alt="Image centrée">
</p>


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

Ensuite, importez le flux Node-RED fourni. Allez dans le [dépôt GitHub](https://github.com/Gueyvelian/IOT-S7.git) et copiez le code fourni ou copier collé le code ci-dessous:

<details>
<summary>Afficher le code</summary>

<pre style="max-height:200px; overflow:auto;">
<code>
[
    {
        "id": "57a3c3f5c98dbf58",
        "type": "tab",
        "label": "Flux 1",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "b58861acd4650756",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.emqx.io",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "b3e415aafd975bbb",
        "type": "ui-base",
        "name": "My Dashboard",
        "path": "/dashboard",
        "appIcon": "",
        "includeClientData": true,
        "acceptsClientConfig": [
            "ui-notification",
            "ui-control"
        ],
        "showPathInSidebar": false,
        "headerContent": "page",
        "navigationStyle": "default",
        "titleBarStyle": "default",
        "showReconnectNotification": true,
        "notificationDisplayTime": 1,
        "showDisconnectNotification": true,
        "allowInstall": false
    },
    {
        "id": "5f5f5437f2e99cee",
        "type": "ui-theme",
        "name": "Default Theme",
        "colors": {
            "surface": "#ffffff",
            "primary": "#0094CE",
            "bgPage": "#eeeeee",
            "groupBg": "#ffffff",
            "groupOutline": "#cccccc"
        },
        "sizes": {
            "density": "default",
            "pagePadding": "12px",
            "groupGap": "12px",
            "groupBorderRadius": "4px",
            "widgetGap": "12px"
        }
    },
    {
        "id": "f8170f25e1a23c4e",
        "type": "ui-page",
        "name": "Capteurs cardiaque",
        "ui": "b3e415aafd975bbb",
        "path": "/page1",
        "icon": "home",
        "layout": "grid",
        "theme": "5f5f5437f2e99cee",
        "breakpoints": [
            {
                "name": "Default",
                "px": "0",
                "cols": "3"
            },
            {
                "name": "Tablet",
                "px": "576",
                "cols": "6"
            },
            {
                "name": "Small Desktop",
                "px": "768",
                "cols": "9"
            },
            {
                "name": "Desktop",
                "px": "1024",
                "cols": "12"
            }
        ],
        "order": 1,
        "className": "",
        "visible": "true",
        "disabled": "false"
    },
    {
        "id": "bfbb15ba0bfd474b",
        "type": "ui-group",
        "name": "Group 1",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 1,
        "showTitle": true,
        "className": "",
        "visible": true,
        "disabled": false,
        "groupType": "default"
    },
    {
        "id": "b404fa3b9331d95c",
        "type": "ui-group",
        "name": "Group 2",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 2,
        "showTitle": true,
        "className": "",
        "visible": true,
        "disabled": false,
        "groupType": "default"
    },
    {
        "id": "17ae38f505a3a4cb",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "",
        "topic": "homeTrainerCastres/Group1-B/Heartbeat",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 220,
        "y": 460,
        "wires": [
            [
                "0c053f10ee514715",
                "9d7e06f4c513c3e9",
                "28c6beb802a83341"
            ]
        ]
    },
    {
        "id": "23256fd0eb75eb26",
        "type": "ui-gauge",
        "z": "57a3c3f5c98dbf58",
        "name": "Jauge pouls",
        "group": "bfbb15ba0bfd474b",
        "order": 2,
        "value": "payload",
        "valueType": "msg",
        "width": 3,
        "height": 3,
        "gtype": "gauge-half",
        "gstyle": "needle",
        "title": "gauge",
        "alwaysShowTitle": false,
        "floatingTitlePosition": "top-left",
        "units": "units",
        "icon": "",
        "prefix": "",
        "suffix": "",
        "segments": [
            {
                "from": "0",
                "color": "#5cd65c",
                "text": "",
                "textType": "label"
            },
            {
                "from": "90",
                "color": "#ffc800",
                "text": "",
                "textType": "label"
            },
            {
                "from": "120",
                "color": "#ea5353",
                "text": "",
                "textType": "label"
            }
        ],
        "min": 0,
        "max": "160",
        "sizeThickness": 16,
        "sizeGap": 4,
        "sizeKeyThickness": 8,
        "styleRounded": true,
        "styleGlow": false,
        "className": "",
        "x": 830,
        "y": 500,
        "wires": [
            []
        ]
    },
    {
        "id": "4eabad22ca2e3a21",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "ECG poul",
        "topic": "homeTrainerCastres/Group1-B/ECG",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 120,
        "y": 540,
        "wires": [
            [
                "5f4f3a6830ac7734"
            ]
        ]
    },
    {
        "id": "91a011a69f05e392",
        "type": "ui-text",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "ECG",
        "label": "text",
        "format": "{{msg.payload}}",
        "layout": "row-spread",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 830,
        "y": 560,
        "wires": []
    },
    {
        "id": "f2abe81f2d0d4a9f",
        "type": "ui-chart",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "name": "",
        "label": "chart",
        "order": 9007199254740991,
        "chartType": "line",
        "category": "topic",
        "categoryType": "msg",
        "xAxisLabel": "",
        "xAxisProperty": "",
        "xAxisPropertyType": "timestamp",
        "xAxisType": "time",
        "xAxisFormat": "",
        "xAxisFormatType": "auto",
        "xmin": "",
        "xmax": "",
        "yAxisLabel": "",
        "yAxisProperty": "payload",
        "yAxisPropertyType": "msg",
        "ymin": "",
        "ymax": "",
        "bins": 10,
        "action": "append",
        "stackSeries": false,
        "pointShape": "circle",
        "pointRadius": 4,
        "showLegend": true,
        "removeOlder": "1",
        "removeOlderUnit": "60",
        "removeOlderPoints": "100",
        "colors": [
            "#0095ff",
            "#ff0000",
            "#ff7f0e",
            "#2ca02c",
            "#a347e1",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "textColor": [
            "#666666"
        ],
        "textColorDefault": true,
        "gridColor": [
            "#e5e5e5"
        ],
        "gridColorDefault": true,
        "width": 6,
        "height": 8,
        "className": "",
        "interpolation": "linear",
        "x": 1130,
        "y": 660,
        "wires": [
            []
        ]
    },
    {
        "id": "5f4f3a6830ac7734",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "limitation des valeur mesuré",
        "func": "if(msg.payload > 50)\n{\n    return msg;\n}\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 560,
        "y": 540,
        "wires": [
            [
                "91a011a69f05e392",
                "bbef41506504fe4a"
            ]
        ]
    },
    {
        "id": "0c053f10ee514715",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Filtre de prise de poul",
        "func": "\nif(msg.payload > 50)\n{\n    return msg;\n}",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 560,
        "y": 460,
        "wires": [
            [
                "23256fd0eb75eb26",
                "34aefd313a91d4b1"
            ]
        ]
    },
    {
        "id": "d679b624ca384fc3",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "Reset",
        "topic": "homeTrainerCastres/Group1-B/reset",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 290,
        "y": 660,
        "wires": [
            [
                "6e3569cb8821fe7a"
            ]
        ]
    },
    {
        "id": "6e3569cb8821fe7a",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "function 1",
        "func": "msg.payload = [];\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 540,
        "y": 660,
        "wires": [
            [
                "f2abe81f2d0d4a9f"
            ]
        ]
    },
    {
        "id": "bbef41506504fe4a",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "moyenne de de 5 points",
        "func": "const N = 5; // moyenne glissante (5 points)\n\n// Récupère les dernières valeurs\nlet buffer = context.get('buffer') || [];\nconsole.log(\"BUFFER \" + buffer);\n\n// Ajoute la nouvelle donnée\nbuffer.push(Number(msg.payload));\n\n// Garde seulement les N dernières valeurs\nif (buffer.length > N) {\n    buffer.shift();\n}\n\n// Sauvegarde dans le contexte\ncontext.set('buffer', buffer);\n\n// Calcule la moyenne\nlet sum = buffer.reduce((a, b) => a + b, 0);\nlet avg = sum / buffer.length;\n\n// Envoie au chart\nmsg.payload = avg;\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 870,
        "y": 620,
        "wires": [
            [
                "f2abe81f2d0d4a9f"
            ]
        ]
    },
    {
        "id": "52612bbd408617e0",
        "type": "mqtt out",
        "z": "57a3c3f5c98dbf58",
        "name": "",
        "topic": "homeTrainerCastres/Group1-B/led",
        "qos": "",
        "retain": "",
        "respTopic": "",
        "contentType": "",
        "userProps": "",
        "correl": "",
        "expiry": "",
        "broker": "b58861acd4650756",
        "x": 900,
        "y": 840,
        "wires": []
    },
    {
        "id": "34aefd313a91d4b1",
        "type": "debug",
        "z": "57a3c3f5c98dbf58",
        "name": "debug 1",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "statusVal": "",
        "statusType": "auto",
        "x": 820,
        "y": 400,
        "wires": []
    },
    {
        "id": "9d7e06f4c513c3e9",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "moyenne de de 5 points",
        "func": "console.log(\"ICI \" + msg.payload);\n\nlet arrayValues = flow.get(\"arrayValues\");\n\nlet value = msg.payload;\n\narrayValues.push(value);\n\nconsole.log(arrayValues);\n\nlet arrLength = arrayValues.length; // 20\nlet stop = arrLength - 5; // 15\n\nconsole.log(\"Longueur du tableau : \" + arrLength);\nconsole.log(\"Longueur du tableau - 5 : \" + stop);\n\nlet average = 0;\n\nif(arrLength >= 5)\n{\n    let sum = 0;\n    for (let i = arrLength - 1; i > stop; i--)\n    {\n        console.log(i);\n        console.log(arrayValues[i]);\n        sum += arrayValues[i];\n    }\n\n    average = sum/5;\n\n    console.log(average);\n\n    // Envoie au chart\n    msg.payload = average;\n\n    return msg;\n}\n\nflow.set(\"arrayValues\", arrayValues);",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "// Le code ajouté ici sera exécuté une fois\n// à chaque démarrage du noeud.\nflow.set(\"arrayValues\", new Array(90, 110, 120, 105));",
        "finalize": "",
        "libs": [],
        "x": 550,
        "y": 340,
        "wires": [
            [
                "3362d36ff2dbef08"
            ]
        ]
    },
    {
        "id": "3362d36ff2dbef08",
        "type": "ui-chart",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "name": "Moyenne des 5 dernières valeurs de BPM",
        "label": "Moyenne des 5 dernières valeurs de BPM",
        "order": 9007199254740991,
        "chartType": "line",
        "category": "topic",
        "categoryType": "msg",
        "xAxisLabel": "",
        "xAxisProperty": "",
        "xAxisPropertyType": "timestamp",
        "xAxisType": "time",
        "xAxisFormat": "",
        "xAxisFormatType": "auto",
        "xmin": "",
        "xmax": "",
        "yAxisLabel": "",
        "yAxisProperty": "payload",
        "yAxisPropertyType": "msg",
        "ymin": "",
        "ymax": "",
        "bins": 10,
        "action": "append",
        "stackSeries": false,
        "pointShape": "circle",
        "pointRadius": 4,
        "showLegend": true,
        "removeOlder": "1",
        "removeOlderUnit": "60",
        "removeOlderPoints": "100",
        "colors": [
            "#0095ff",
            "#ff0000",
            "#ff7f0e",
            "#2ca02c",
            "#a347e1",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "textColor": [
            "#666666"
        ],
        "textColorDefault": true,
        "gridColor": [
            "#e5e5e5"
        ],
        "gridColorDefault": true,
        "width": 6,
        "height": 8,
        "className": "",
        "interpolation": "linear",
        "x": 940,
        "y": 340,
        "wires": [
            []
        ]
    },
    {
        "id": "4eba9c63c76eb270",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "function 2",
        "func": "\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 600,
        "y": 760,
        "wires": [
            []
        ]
    },
    {
        "id": "28c6beb802a83341",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Couleur LED à allumer en fonction du BPM",
        "func": "let bpm = msg.payload;\n\nlet ledToLight = \"\";\n\nif(bpm < 85)\n{\n    ledToLight = \"green\";\n}\nelse if(bpm < 120)\n{\n    ledToLight = \"yellow\";\n}\nelse if(bpm > 120)\n{\n    ledToLight = \"red\";\n}\n\nmsg.payload = ledToLight;\n\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 470,
        "y": 840,
        "wires": [
            [
                "52612bbd408617e0"
            ]
        ]
    },
    {
        "id": "b837733c1f9a77a4",
        "type": "global-config",
        "env": [],
        "modules": {
            "@flowfuse/node-red-dashboard": "1.29.0"
        }
    }
]
</code>
</pre>

</details>

<pre style="max-height:200px; overflow:auto;"><code>
&lt;!-- [
    {
        "id": "57a3c3f5c98dbf58",
        "type": "tab",
        "label": "Flux 1",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "b58861acd4650756",
        "type": "mqtt-broker",
        "name": "",
        "broker": "broker.emqx.io",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "b3e415aafd975bbb",
        "type": "ui-base",
        "name": "My Dashboard",
        "path": "/dashboard",
        "appIcon": "",
        "includeClientData": true,
        "acceptsClientConfig": [
            "ui-notification",
            "ui-control"
        ],
        "showPathInSidebar": false,
        "headerContent": "page",
        "navigationStyle": "default",
        "titleBarStyle": "default",
        "showReconnectNotification": true,
        "notificationDisplayTime": 1,
        "showDisconnectNotification": true,
        "allowInstall": false
    },
    {
        "id": "5f5f5437f2e99cee",
        "type": "ui-theme",
        "name": "Default Theme",
        "colors": {
            "surface": "#ffffff",
            "primary": "#0094CE",
            "bgPage": "#eeeeee",
            "groupBg": "#ffffff",
            "groupOutline": "#cccccc"
        },
        "sizes": {
            "density": "default",
            "pagePadding": "12px",
            "groupGap": "12px",
            "groupBorderRadius": "4px",
            "widgetGap": "12px"
        }
    },
    {
        "id": "f8170f25e1a23c4e",
        "type": "ui-page",
        "name": "Capteurs cardiaque",
        "ui": "b3e415aafd975bbb",
        "path": "/page1",
        "icon": "home",
        "layout": "grid",
        "theme": "5f5f5437f2e99cee",
        "breakpoints": [
            {
                "name": "Default",
                "px": "0",
                "cols": "3"
            },
            {
                "name": "Tablet",
                "px": "576",
                "cols": "6"
            },
            {
                "name": "Small Desktop",
                "px": "768",
                "cols": "9"
            },
            {
                "name": "Desktop",
                "px": "1024",
                "cols": "12"
            }
        ],
        "order": 1,
        "className": "",
        "visible": "true",
        "disabled": "false"
    },
    {
        "id": "bfbb15ba0bfd474b",
        "type": "ui-group",
        "name": "Group 1",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 1,
        "showTitle": true,
        "className": "",
        "visible": true,
        "disabled": false,
        "groupType": "default"
    },
    {
        "id": "b404fa3b9331d95c",
        "type": "ui-group",
        "name": "Group 2",
        "page": "f8170f25e1a23c4e",
        "width": 6,
        "height": 1,
        "order": 2,
        "showTitle": true,
        "className": "",
        "visible": true,
        "disabled": false,
        "groupType": "default"
    },
    {
        "id": "17ae38f505a3a4cb",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "",
        "topic": "homeTrainerCastres/Group1-B/Heartbeat",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 220,
        "y": 460,
        "wires": [
            [
                "0c053f10ee514715",
                "9d7e06f4c513c3e9",
                "28c6beb802a83341"
            ]
        ]
    },
    {
        "id": "23256fd0eb75eb26",
        "type": "ui-gauge",
        "z": "57a3c3f5c98dbf58",
        "name": "Jauge pouls",
        "group": "bfbb15ba0bfd474b",
        "order": 2,
        "value": "payload",
        "valueType": "msg",
        "width": 3,
        "height": 3,
        "gtype": "gauge-half",
        "gstyle": "needle",
        "title": "gauge",
        "alwaysShowTitle": false,
        "floatingTitlePosition": "top-left",
        "units": "units",
        "icon": "",
        "prefix": "",
        "suffix": "",
        "segments": [
            {
                "from": "0",
                "color": "#5cd65c",
                "text": "",
                "textType": "label"
            },
            {
                "from": "90",
                "color": "#ffc800",
                "text": "",
                "textType": "label"
            },
            {
                "from": "120",
                "color": "#ea5353",
                "text": "",
                "textType": "label"
            }
        ],
        "min": 0,
        "max": "160",
        "sizeThickness": 16,
        "sizeGap": 4,
        "sizeKeyThickness": 8,
        "styleRounded": true,
        "styleGlow": false,
        "className": "",
        "x": 830,
        "y": 500,
        "wires": [
            []
        ]
    },
    {
        "id": "4eabad22ca2e3a21",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "ECG poul",
        "topic": "homeTrainerCastres/Group1-B/ECG",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 120,
        "y": 540,
        "wires": [
            [
                "5f4f3a6830ac7734"
            ]
        ]
    },
    {
        "id": "91a011a69f05e392",
        "type": "ui-text",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "order": 1,
        "width": 0,
        "height": 0,
        "name": "ECG",
        "label": "text",
        "format": "{{msg.payload}}",
        "layout": "row-spread",
        "style": false,
        "font": "",
        "fontSize": 16,
        "color": "#717171",
        "wrapText": false,
        "className": "",
        "value": "payload",
        "valueType": "msg",
        "x": 830,
        "y": 560,
        "wires": []
    },
    {
        "id": "f2abe81f2d0d4a9f",
        "type": "ui-chart",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "name": "",
        "label": "chart",
        "order": 9007199254740991,
        "chartType": "line",
        "category": "topic",
        "categoryType": "msg",
        "xAxisLabel": "",
        "xAxisProperty": "",
        "xAxisPropertyType": "timestamp",
        "xAxisType": "time",
        "xAxisFormat": "",
        "xAxisFormatType": "auto",
        "xmin": "",
        "xmax": "",
        "yAxisLabel": "",
        "yAxisProperty": "payload",
        "yAxisPropertyType": "msg",
        "ymin": "",
        "ymax": "",
        "bins": 10,
        "action": "append",
        "stackSeries": false,
        "pointShape": "circle",
        "pointRadius": 4,
        "showLegend": true,
        "removeOlder": "1",
        "removeOlderUnit": "60",
        "removeOlderPoints": "100",
        "colors": [
            "#0095ff",
            "#ff0000",
            "#ff7f0e",
            "#2ca02c",
            "#a347e1",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "textColor": [
            "#666666"
        ],
        "textColorDefault": true,
        "gridColor": [
            "#e5e5e5"
        ],
        "gridColorDefault": true,
        "width": 6,
        "height": 8,
        "className": "",
        "interpolation": "linear",
        "x": 1130,
        "y": 660,
        "wires": [
            []
        ]
    },
    {
        "id": "5f4f3a6830ac7734",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "limitation des valeur mesuré",
        "func": "if(msg.payload > 50)\n{\n    return msg;\n}\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 560,
        "y": 540,
        "wires": [
            [
                "91a011a69f05e392",
                "bbef41506504fe4a"
            ]
        ]
    },
    {
        "id": "0c053f10ee514715",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Filtre de prise de poul",
        "func": "\nif(msg.payload > 50)\n{\n    return msg;\n}",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 560,
        "y": 460,
        "wires": [
            [
                "23256fd0eb75eb26",
                "34aefd313a91d4b1"
            ]
        ]
    },
    {
        "id": "d679b624ca384fc3",
        "type": "mqtt in",
        "z": "57a3c3f5c98dbf58",
        "name": "Reset",
        "topic": "homeTrainerCastres/Group1-B/reset",
        "qos": "2",
        "datatype": "auto-detect",
        "broker": "b58861acd4650756",
        "nl": false,
        "rap": true,
        "rh": 0,
        "inputs": 0,
        "x": 290,
        "y": 660,
        "wires": [
            [
                "6e3569cb8821fe7a"
            ]
        ]
    },
    {
        "id": "6e3569cb8821fe7a",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "function 1",
        "func": "msg.payload = [];\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 540,
        "y": 660,
        "wires": [
            [
                "f2abe81f2d0d4a9f"
            ]
        ]
    },
    {
        "id": "bbef41506504fe4a",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "moyenne de de 5 points",
        "func": "const N = 5; // moyenne glissante (5 points)\n\n// Récupère les dernières valeurs\nlet buffer = context.get('buffer') || [];\nconsole.log(\"BUFFER \" + buffer);\n\n// Ajoute la nouvelle donnée\nbuffer.push(Number(msg.payload));\n\n// Garde seulement les N dernières valeurs\nif (buffer.length > N) {\n    buffer.shift();\n}\n\n// Sauvegarde dans le contexte\ncontext.set('buffer', buffer);\n\n// Calcule la moyenne\nlet sum = buffer.reduce((a, b) => a + b, 0);\nlet avg = sum / buffer.length;\n\n// Envoie au chart\nmsg.payload = avg;\nreturn msg;\n",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 870,
        "y": 620,
        "wires": [
            [
                "f2abe81f2d0d4a9f"
            ]
        ]
    },
    {
        "id": "52612bbd408617e0",
        "type": "mqtt out",
        "z": "57a3c3f5c98dbf58",
        "name": "",
        "topic": "homeTrainerCastres/Group1-B/led",
        "qos": "",
        "retain": "",
        "respTopic": "",
        "contentType": "",
        "userProps": "",
        "correl": "",
        "expiry": "",
        "broker": "b58861acd4650756",
        "x": 900,
        "y": 840,
        "wires": []
    },
    {
        "id": "34aefd313a91d4b1",
        "type": "debug",
        "z": "57a3c3f5c98dbf58",
        "name": "debug 1",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "targetType": "msg",
        "statusVal": "",
        "statusType": "auto",
        "x": 820,
        "y": 400,
        "wires": []
    },
    {
        "id": "9d7e06f4c513c3e9",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "moyenne de de 5 points",
        "func": "console.log(\"ICI \" + msg.payload);\n\nlet arrayValues = flow.get(\"arrayValues\");\n\nlet value = msg.payload;\n\narrayValues.push(value);\n\nconsole.log(arrayValues);\n\nlet arrLength = arrayValues.length; // 20\nlet stop = arrLength - 5; // 15\n\nconsole.log(\"Longueur du tableau : \" + arrLength);\nconsole.log(\"Longueur du tableau - 5 : \" + stop);\n\nlet average = 0;\n\nif(arrLength >= 5)\n{\n    let sum = 0;\n    for (let i = arrLength - 1; i > stop; i--)\n    {\n        console.log(i);\n        console.log(arrayValues[i]);\n        sum += arrayValues[i];\n    }\n\n    average = sum/5;\n\n    console.log(average);\n\n    // Envoie au chart\n    msg.payload = average;\n\n    return msg;\n}\n\nflow.set(\"arrayValues\", arrayValues);",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "// Le code ajouté ici sera exécuté une fois\n// à chaque démarrage du noeud.\nflow.set(\"arrayValues\", new Array(90, 110, 120, 105));",
        "finalize": "",
        "libs": [],
        "x": 550,
        "y": 340,
        "wires": [
            [
                "3362d36ff2dbef08"
            ]
        ]
    },
    {
        "id": "3362d36ff2dbef08",
        "type": "ui-chart",
        "z": "57a3c3f5c98dbf58",
        "group": "bfbb15ba0bfd474b",
        "name": "Moyenne des 5 dernières valeurs de BPM",
        "label": "Moyenne des 5 dernières valeurs de BPM",
        "order": 9007199254740991,
        "chartType": "line",
        "category": "topic",
        "categoryType": "msg",
        "xAxisLabel": "",
        "xAxisProperty": "",
        "xAxisPropertyType": "timestamp",
        "xAxisType": "time",
        "xAxisFormat": "",
        "xAxisFormatType": "auto",
        "xmin": "",
        "xmax": "",
        "yAxisLabel": "",
        "yAxisProperty": "payload",
        "yAxisPropertyType": "msg",
        "ymin": "",
        "ymax": "",
        "bins": 10,
        "action": "append",
        "stackSeries": false,
        "pointShape": "circle",
        "pointRadius": 4,
        "showLegend": true,
        "removeOlder": "1",
        "removeOlderUnit": "60",
        "removeOlderPoints": "100",
        "colors": [
            "#0095ff",
            "#ff0000",
            "#ff7f0e",
            "#2ca02c",
            "#a347e1",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "textColor": [
            "#666666"
        ],
        "textColorDefault": true,
        "gridColor": [
            "#e5e5e5"
        ],
        "gridColorDefault": true,
        "width": 6,
        "height": 8,
        "className": "",
        "interpolation": "linear",
        "x": 940,
        "y": 340,
        "wires": [
            []
        ]
    },
    {
        "id": "4eba9c63c76eb270",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "function 2",
        "func": "\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 600,
        "y": 760,
        "wires": [
            []
        ]
    },
    {
        "id": "28c6beb802a83341",
        "type": "function",
        "z": "57a3c3f5c98dbf58",
        "name": "Couleur LED à allumer en fonction du BPM",
        "func": "let bpm = msg.payload;\n\nlet ledToLight = \"\";\n\nif(bpm < 85)\n{\n    ledToLight = \"green\";\n}\nelse if(bpm < 120)\n{\n    ledToLight = \"yellow\";\n}\nelse if(bpm > 120)\n{\n    ledToLight = \"red\";\n}\n\nmsg.payload = ledToLight;\n\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 470,
        "y": 840,
        "wires": [
            [
                "52612bbd408617e0"
            ]
        ]
    },
    {
        "id": "b837733c1f9a77a4",
        "type": "global-config",
        "env": [],
        "modules": {
            "@flowfuse/node-red-dashboard": "1.29.0"
        }
    }
] --&gt;
</code></pre>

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

