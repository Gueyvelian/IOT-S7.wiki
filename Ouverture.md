# Réflexion sur les futures améliorations possibles
Afin de palié au temps de réaction lors du début de test, nous aurions pu mètre un timeur de 5 seconde et nous aurions fait la moyenne de tout les signaux reçu durant cette intervalle en enlèvent tout les résultats équivalent à 0. Cela aurai permis une meilleur réactivité au démarrage de la simulation.


# Les défis à relever.
## Différence d'utilisation

Pour le capteur SPO2-BPM, son utilisation est assez simple. En effet, il sufi de posé son doigt dessus, si nous l'enlevons il transmet comme signal -1. (Sur node-red nous avons fait en sorte que le message transmis dans se cas la soit 0 pour une cohérence des donné plus optimal.)

Pour le capteur ECG-BPM, son utilisation est plus complexe. En effet, comme vu au début dans la parti "projet principal" de ce wiki, ce capteur s’utilise en placent des patchs sur le corps. Le problème est que la mise en place reste approximative étant donné les endroit des patchs.

<p align="center">
  <img src="https://github.com/user-attachments/assets/98d5daa5-c505-4dbd-89b2-9b3ed22b7f16" alt="Image centrée">
</p>

De plus, les patchs ont tendance a ne plus adhérer au bout de 5 utilisation se qui rends sont utilisation plus complexe que le SPO2/BPM. Afin de pouvoir utilisé se dernier de manière simplifié, il serai intéressant de voir si nous ne pouvons pas avoir un système a installé au poigné. Comme cela : 