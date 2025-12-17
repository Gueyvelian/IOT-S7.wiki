# Critique du prototype

## Qu'est-ce qui aurait pu être fait autrement ?

Nous avons fait le choix de faire une moyenne des 5 dernières valeurs transmises. Cependant ce choix masque un peu les divers pics des battements de cœur. En effet, cela évitent que les pics incohérents, mais cela attenu et ralenti l'apparition des pics normaux. De plus le fait de faire cette moyenne, la jauge mes plus de temps à afficher la valeur du battement de cœur au début.

## Quelles sont les limites du système

Lorsqu'on compare les résultats garce au node-red, nous pouvons voir que l'ECG à tendance à avoir un signal un peu plus faible qui peut être dû au mauvais placement des patchs. Cela se traduit par des BPM/min transmis plus bas.
Le deuxième capteur n'a pas ce défaut. De plus, cela arrive aux deux capteurs de ne pas toujours réceptionné les données.
Cependant, même si le premier capteur à tendance à avoir un signal un peu plus faible, nous avons pu voir grâce au graphique des 2 courbes, que les deux courbes se suive ce qui signifie que les deux capteurs sont assez fiables en terme de variation de pouls.

Nous pouvons en effet le voir sur cet extrait :

<p align="center">
  <img src="https://github.com/user-attachments/assets/421ef7e4-07dc-47bf-b314-4d7a3aebf288" alt="Image centrée">
</p>

Sur cet exemple, la jauge du capteur de pouls est à 0 car nous avons enlever le doigt du capteur. Si nous observons la courbe, nous voyons que la plus par du temps le capteur ECG-BPM suit les mêmes variations que le capteur de pouls-BPM mais avec un signal plus faible.