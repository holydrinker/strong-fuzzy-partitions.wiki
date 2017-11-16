In questo capitolo vengono mostrati e discussi i risultati ottenuti implementando la soluzione proposta, partendo dalle configurazioni con cui sono stati impostati gli esperimenti.

Gli esperimenti sono stati impostati su uno spazio bidimensionale, per fare in modo di poter plottare in maniera comprensibile i risultati ottenuti e avere gli strumenti necessari per darne una valutazione qualitativa.
Per uno spazio bidimensionale sono richiesti in input:
* due liste di tagli
* due liste di coppie minimo - massimo
* un parametro *depth* per fissare l'altezza dei trapezi. L'altezza è necessaria per il calcolo dello slope.

#### Dati di input
```
cuts_list = [[3, 8, 15, 23], [4, 7, 10]]
minmax_list = [[2, 25], [3, 15]]
depth = 5
```

#### Generazione della partizione a constant slope
La strong fuzzy partition a constant slope costituisce il punto di partenza dello studio. Con i dati di input appena specificati viene generata con successo la seguente partizione (in versione, estesa, non compatta):
```
[[2, 2, 2.75, 3.25, 7.75, 8.25, 14.75, 15.25, 22.75, 23.25, 25, 25], [3, 3, 3.75, 4.25, 6.75, 7.25, 9.75, 10.25, 15, 15]]
```
Graficamente, la partizione si mostra esattamente come ci si aspettava. I lati obliqui di tutti i trapezi hanno di fatto la stessa inclinazione, per entrambe le dimensioni:
![constant-slope]


INSERIRE I RISULTATI DEI RUN

[constant-slope]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/constant-slope.png