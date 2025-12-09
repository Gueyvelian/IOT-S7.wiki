# Réflexion sur les futures améliorations possibles et les défis à relever.



## Différence d'utilisation

Pour le capteur SPO2-BPM, son utilisation est assez simple. en effet, il sufi de posé son doigt dessus, si nous l'enlevont il transmet comme signal -1. (Sur node-red nous avons fait en sorte que le message transmis dans se cas la soit 0 pour une cohérence des donné plus optimal.)

Pour le capteur ECG-BPM, son utilisation est plus complexe. En effet, comme vu au début de ce wiki, ce capteur s’utilise en placent des patch sur le corps. Le problème est que la mise en place reste approximative étant donné les endroit des patch. De plus, les patchs ont tendance a ne plus adhérer au bout de 5 utilisation se qui rends sont utilisation plus complexe que le SPO2/BPM.