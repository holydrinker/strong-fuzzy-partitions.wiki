## Design of Strong Fuzzy Partition
La logica fuzzy è una logica in grado di attribuire a ciascuna proposizione un grado di verità compresa fra 0 e 1. Questo porta alla nascita di nuove strutture matematiche basate su questo tipo di logica, come gli insiemi fuzzy. La funzione che determina l'appartrenenza di un elemento ad un insieme fuzzy non è di tipo booleano come nella teoeria dell'insiemistica classica, bensì ha un codominio compreso fra 0 e 1 (esterni inclusi). Questo tipo di strutture permettono una modellazione della realtà più autentica e ugualmente formale rispetto alle strutture dell'insiemistica classica. 

Questo lavoro parte dallo studio delle _Strong Fuzzy Partition_ (SFP), una tecnica che permette di rappresentare delle partizioni di uno spazio vettoriale come degli insiemi fuzzy, privandoli della proprietà della mutua esclusione. Dato uno spazio ![s] e due sue partizioni ![s1] e ![s2], un elemento ![x] può appartenere all'insieme fuzzy corrispondente alla partizione ![s1] con probabilità ![p1] e al'insieme fuzzy corrispondente alla partizione ![s2] con probabilità ![p2].

In letteratura sono presenti più tipi di SFP, e le più utilizzate sono le SFP triangolari e le SFP trapezoidali. La differenza fondamentale fra questi due tipi di SFP sta nel fatto che in una SFP triangolare esiste un solo punto dello spazio che rappresenta in cui le istanze posso avere un grado di appartenenza all'insieme uguale ad 1. In questo studio ci si concentra sullo studio delle SFP trapezoidali. 

Uno degli utilizzi più frequenti delle SFP è quello di utilizzarle in seguito ad una fase di clustering di dati multidimensionali. I punti di separazione fra i cluster sono proiettati su ogni dimensione dello spazio vettoriale, dando origine a dei veri e propri tagli dello spazio. 
A partire da un insieme di tagli, da un valore minimo *m* e da un valore massimo *M* per una dimensione dello spazio è possibile generare una SFP trapezoidale.
Una SFP trapezoidale generata da un insieme di tagli è una collezione di insiemi fuzzy trapezoidali, ognuno dei quali interseca i tagli che lo delimitano con i sui 0.5-cuts.
![sfp]
Un fuzzy set trapezoidale è definito come segue
![sfpmath]
ed si può definire ben formato se e solo se ![abcd].
Per ogni SFP devono essere rispettati inoltre i seguenti vincoli:
* i vertici a e b di ogni insieme fuzzy devono coincidere con i vertici c e d dell'insieme fuzzy precedente
* i vertici a e b del primo insieme fuzzy devono coincidere con il valore minimo *m*
* i vertici c e d dell'ultimo insieme fuzzy devono coincidere con il valore massimo *M*

La sezione successiva illustra un algoritmo per la generazione di una SFP su una dimensione, a partire da un insieme di tagli, un valore minimo e un valore massimo.

### Constant Slope
Il *constant slope* è un algoritmo che consente di generare una SFP trapezoidale a partire da un insieme di tagli, da un valore minimo e da un valore massimo. Tutti gli insiemi fuzzy avranno lo stesso slope (in valore assoluto).
Dato un insieme di tagli ![cuts], un valore minimo *m* e uno massimo *M* è possibile generare la SFP seguendo il seguente algoritmo:
* Calcolare la differenza fra i tagli ![diffcut] assumendo che ![t0] e ![tn1]
* Calcolare la più piccola differenza ![minD]
* Calcolare lo slope positivo ![slope]
* Calcolare lo slope negativo ![negslope]
* Utilizzare gli slope per costruire i fuzzy set 

La costruzione dei fuzzy set avviene secondo le seguenti regole:
* ![rule1]
* ![rule2]
* ![rule3]
* ![rule4]

[p1]: http://mathurl.com/c2gptpr.png
[p2]: http://mathurl.com/cj3wc6k.png
[x]: http://mathurl.com/3y5ao38.png
[s]: http://mathurl.com/32b5w4t.png
[s1]: http://mathurl.com/yc9rljxf.png
[s2]: http://mathurl.com/743xtp8.png
[sfp]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/TSFP.jpeg
[sfpmath]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/TSFP-formula.jpeg
[abcd]: http://mathurl.com/ybmwe6xz.png
[cuts]: http://mathurl.com/ybzjn2l9.png
[diffcut]: http://mathurl.com/ybov8a4f.png
[t0]: http://mathurl.com/ydbk4x6h.png
[tn1]: http://mathurl.com/y76gwfxr.png
[minD]: http://mathurl.com/ybselyuu.png
[slope]: http://mathurl.com/ya4cweal.png
[negslope]:http://mathurl.com/y96fkr4m.png
[rule1]: http://mathurl.com/ycwagh4c.png
[rule2]: http://mathurl.com/y9chxghx.png
[rule3]: http://mathurl.com/y7m87b4c.png
[rule4]: http://mathurl.com/ya249zza.png

## Particle Swarm Optimization


