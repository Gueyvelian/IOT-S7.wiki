# Utilisation avec le home trainer

## Comment ce montage peut-il s'intégrer dans le projet plus global de Home Trainer ? 

Notre projet autour du home trainer est de prévenir les crises d'asthme d'une personne asthmatique afin qu'elle puisse faire un effort physique controlé, malgré cette pathologie.
Par conséquent, la première partie de ce montage peut parfaitement s'intégrer au projet home trainer afin d'indiquer quand les battements du cœur commencent à atteindre des taux trop élevés pour réduire les risques de crise d'asthme. En effet, cela permet aux personnes asthmatique de pratiquer une activité physique en ayant une crainte de crise réduite. Les leds viennent prévenir d'un bpm trop élevé.

## Dans quelle mesure devra-t-il être adapté ?

Afin d'adapter ce dispositif, il faut choisir le bon capteur. Pour cela, il nous faut non seulement le capteur le plus précis, mais aussi le plus simple d'utilisation possible et le plus fiable possible. En effet, dans ce projet, nous pensons qui serait plus commode d'utilisé le capteur SPO2-BPM. Ce capteur évite les donnés qui peuvent être trop basses à cause du mauvais placement du capteur, ce qui dans notre projet, ces valeurs basses seraient peu pertinentes.

Le capteur SPO2-BPM est assez simple d'utilisation contrairement à l'ECG-BPM qui nous lie à la machine le temps de l'utilisation. 

La courbe du node-RED et le bouton, quant à eux, n'ont pas d'utilité dans la mise en place sur le home trainer. En effet, cette courbe est surtout là pour mieux comparer les deux capteurs. De plus, le bouton servant à réinitialiser la courbe n'est donc plus utile.

La jauge de node-red et les leds quant à elles sont toujours très utile afin d'informer avec simplicité et signaux lumineux l'utilisateur de l'état de son bpm.
