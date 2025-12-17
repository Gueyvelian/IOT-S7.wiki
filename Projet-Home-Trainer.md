# Utilisation avec le home trainer

## Comment ce montage peut-il s'intégrer dans le projet plus global de Home Trainer ? 

Notre projet autour de l'home trainer est d'essayer de prévenir les crises d'asthme d'un asthmatique afin que malgré cette particularité, il puisse faire un effort cardiaque (dans le contrôle).
Par conséquent, la première partie de ce montage peut parfaitement s'intégrer au projet de home trainer afin d'indiquer quand les battements du cœur commencent à s'emballer pour réduire les risques de crise d'asthme. En effet, cela permet au asthmatique de pratiquer une activité physique/cardiaque sans risquer une crise d'asthme. Les leds viennent prévenir d'un battement de cœur trop élevé.

## Dans quelle mesure devra-t-il être adapté ?

Afin d'adapter ce dispositif, il faut choisir le bon capteur. Pour cela, il nous faut le capteur le plus précis mais surtout le plus simple d'utilisation ainsi que le fiable. En effet, dans ce projet, nous pensons qui serait plus commode d'utilisé le capteur SPO2-BPM. En effet, ce capteur évite les donnés qui peuvent être un peu basse à cause du mauvais placement du capteur, ce qui dans notre projet serait peu pertinent que le capteur nous donne des battement "bas". Cela pourrait, mal indiquer l'utilisateur et lui faire faire une crise d'asthme. 
Le capteur SPO2-BPM est assez simple d'utilisation contrairement à l'ECG-BPM qui nous lie à la machine le temps de l'utilisation. 

La courbe du node-RED et le bouton, quant à eux, n'ont pas d'utilité dans la mise en place sur le home trainer. En effet, cette courbe est surtout là pour mieux comparer les deux capteurs. De plus, le bouton servant à réhinissialisé la courbe n'est donc, plus utile.

La jauge de node-red et les leds quant à elles sont toujours très utile afin d'informé avec simplicité et signaux lumineux l'utilisateur.
