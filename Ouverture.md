# Réflexion sur les futures améliorations possibles
Afin de pallier au temps de réaction lors du début de test, nous aurions pu mettre en place un timer de 5 secondes et nous aurions fait la moyenne de tous les signaux reçus durant cet intervalle en enlevant tous les résultats équivalents à 0. Cela aurait permis une meilleure réactivité au démarrage de la simulation.


# Les défis à relever.
## Différence d'utilisation

Pour le capteur SPO2-BPM, son utilisation est assez simple. En effet, il suffit de poser son doigt dessus. Si le capteur ne perçoit aucune information (personne n'a son doigt dessus), il transmet comme signal -1. (Sur node-red nous avons fait en sorte que le message transmis dans ce cas la soit 0 pour une meilleure cohérence des données).

Pour le capteur ECG-BPM, son utilisation est plus complexe. En effet, comme vu au début dans la partie "projet principal" de ce wiki, ce capteur s’utilise en plaçant des patchs sur le corps. Le problème réside dans la mise en place approximative des patchs à cause d'un manque d'expertise de notre côté et leur positionnement n'étant pas précis.

<p align="center">
  <img src="https://github.com/user-attachments/assets/98d5daa5-c505-4dbd-89b2-9b3ed22b7f16" alt="Image centrée">
</p>

De plus, les patchs ont tendance à ne plus adhérer au bout de 5 utilisations ce qui rend son utilisation plus complexe que le SPO2/BPM. Afin de pouvoir utiliser ce dernier de manière simplifié, il serait intéressant de voir si nous ne pouvons pas utiliser un système se fixant différemment comme dans l'exemple suivant : 

<p align="center">
  <img src="https://github.com/user-attachments/assets/ca2ead15-242b-43f7-bdf4-dbe8806842f7" alt="Image centrée">
</p>