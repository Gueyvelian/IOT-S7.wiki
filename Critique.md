# Critique du prototipe

## Qu'est-ce qui aurait pu être fait autrement ?

Nous avons fait le choix de faire une moyenne des 5 dernière valeur transmise. Cependant ce choix, masque un peu les divert pics des batement de coeur. En effet, cela evite que les pics incohérent mais cela atténu et rallenti l'apparistion des pics normaux. De plus le fait de faire cette moyenne, la jauge mes plus de temps à afficher la valeur du batement de coeur au debut.

## Quelles sont les limites du système

Lorsqu'on compare les résultats garce au node-red, nous pouvons voir que l'ECG à tendance à avoir un signal un peu plus faible qui peut etre du au mauvais placement des patchs. Cela ce traduit par des BPM/min transmit plus bas.
Le deuxième capteur n'a pas se défaut. De plus, cela arrive au deux capteur de ne pas toujours réceptionné les données.
Cependant, même si le premier capteur à tendance à avoir un signal un peut plus faible, nous avons put voir grâce au graphique des 2 courbes, que les deux courbes se suive se qui signifie que les deux capteurs sont assez fiable en terme de variation de pouls.

Nous pouvons en effet le voir sur cet extrait :

<p align="center">
  <img src="https://github.com/user-attachments/assets/421ef7e4-07dc-47bf-b314-4d7a3aebf288" alt="Image centrée">
</p>

Sur cet exemple la jauge du capteur de pouls est à 0 car nous avons enlever le doigt du capteur. Si nous observons la courbes nous voyons que la plus par du temps le capteur ECG suit les même variation que le capteur de pouls mais avec un signal plus faible.
