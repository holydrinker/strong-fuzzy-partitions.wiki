# Progettazione
Nella seguente sezione vengono descritte le scelte progettuali fatte per implementare la soluzione proposta al problema. Il sistema è realizzato in python, e lo scopo di questa fase consiste nel raggiungere la soluzione modularizzando e separando gli interessi il più possibile, con la finalità ultima di risolvere il problema scrivendo del codice leggibile, robusto, estendibile e manuntenibile.

Il problema generale è stato scomposto in problemi più piccoli. I sotto problemi individuati sono i seguenti:
* calcolo di una strong fuzzy partition con slope costante
* scelta di un insieme di funzioni obiettivo per la fase di minimizzazione
* fase di ottimizzazione
* fase di visualizzazione

Ogni sotto problema individuato e stato risolto tramite l'implementazione di un modulo apposito. L'esecuzione del flow principale è centralizzata in un modulo *main*, che ha il compito di utilizzare i moduli per risolvere ogni sotto problema e di comporre la soluzione di volta in volta, con l'obiettivo finale di comporre una pipeline corretta e coerente con gli obiettivi dello studio. 
Un insieme di operazioni utili e condivise fra più moduli è stato incapsulato in un modulo di *utility*, per essere facilmente utilizzabile da ogni modulo.

Prima di entarre nel dettaglio di ogni fase viene mostrato un diagramma che descrive in maniera astratta la struttura del progetto:
![seq-diagram]

### Generazione di una SFP a constant slope
Il primo modulo `strong_fuzzy_partition.py` non è altro che l'implementazione del processo di generazione di una strong fuzzy partition a slope costante accuratamente descritta nel capitolo 2. Il modulo principale si incarica di chiamare l'unica funzione `costant_slope` esposta dal modulo, passandogli come parametri una lista di tagli per ogni dimensione dello spazio da discretizzare, e una lista di coppie di valore, che rappresentano il minimo e il massimo valore per ogni dimensione dello spazio.

Come già spiegato in precedenza, una strong fuzzy partition a slope costante generata da *n* tagli è una serie di trapezi così formata:
![series]
tale che:
* ![series-constr]
* ![min-constr]
* ![max-constr]

Un esempio di utilizzo:
```
cuts_list = [[3, 8, 15, 23], [4, 7, 10]]
minmax_list = [[2, 25], [3, 15]]
constant_slopt(cuts_list, minmax_list)
```
L'output previsto è una lista di strong fuzzy partition, una per ogni dimensione.
Per la proprietà appena descritta, il formato di ogni partizione sarà il seguente:
![output-format]

Segue l'output dell'esempio mostrato:
```
[[2, 2, 2.75, 3.25, 7.75, 8.25, 14.75, 15.25, 22.75, 23.25, 25, 25], [3, 3, 3.75, 4.25, 6.75, 7.25, 9.75, 10.25, 15, 15]]
```

Esiste una rappresentazione alternativa per le serie di trapezi. Conoscendo i tagli su una dimensione, e conoscendo soltanto i vertici *a* di ogni trapezio, è possibile ricostruire l'intera serie, in quanto risulta che ![fb] e *c* e *d* sono ricavabili dalla *a* e dalla *b* del trapezio successivo.
Una rappresentazione compatta dell'output in esempio è la seguente:
```
[[2, 2.75, 7.75, 14.75, 22.75, 25], [3, 3.75, 6.75, 9.75, 15]]
```
Essere a conoscenza del valore minimo e del valore massimo di ogni dimensione, porta anche il primo e l'ultimo valore di ogni serie ad essere ridondante.
```
[[2.75, 7.75, 14.75, 22.75], [3.75, 6.75, 9.75]]
```
Infine, essere a conoscenza anche del numero di tagli su ogni dimensione rende possibile unire le due serie. 
```
[2.75, 7.75, 14.75, 22.75, 3.75, 6.75, 9.75]
```
Conoscere in ogni momento dell'esecuzione tutti questi parametri rende possibile in ogni momento ricostruire le partizioni per ogni dimensione.

È preferibile utilizzare questa rappresentazione più compatta nei problemi di minimizzazione per ridurre al minimo la quantità di informazione ridondante.
Tutte le funzioni che permettono di ricostruire una serie a partire da questi parametri sono implementate nel modulo di *utility*

### Definizione della funzioni obiettivo
Una funzione obiettivo è la funzione oggetto del processo di ottimizzazione. L'obiettivo dell'ottimizzazione è quello di trovare un *x* nello spazio di ricerca in grado di rendere il valore di *f(x)* più basso possibile, dove per spazio di ricerca di intende un sottoinsieme del dominio della funzione.

In questo studio sono state definite e utilizzate nelle sperimentazioni due funzioni obiettivo, racchiuse nel modulo `objective_function.py`:
* `minimize_slope_std` a partire da una rappresentazione compatta di una partizione ricostruire la partizione originale di ogni dimensione. Per ogni partizione viene estratta la lista degli slope in valore assoluto (che indicano l'inclinazione di ogni lato obliquo di ogni trapezio) e ne viene calcolata la deviazione standard. La funzione restituisce la media delle deviazioni standard degli slope per ogni dimensione. Cercare di minimizzare questa funzione significa cercare all'interno di uno spazio di ricerca una partizione con slope costante.

* `minimize_slope_sum` a partire da una rappresentazione compatta di una partizione ricostruire la partizione originale di ogni dimensione. Per ogni partizione viene estratta la lista degli slope in valore assoluto (che indicano l'inclinazione di ogni lato obliquo di ogni trapezio) e ne viene fatta la somma. La funzione restituisce la media delle somme degli slope per ogni dimensione, con segno meno davanti. 

Particolare attenzione merita il calcolo dello slope di un segmento.
Lo slope è l'inclinazione di un segmento che collega due punti nello spazio con coordinate *(x1, y1)* e *(x2, y2)*.
La formula per il calcolo dello slope è la seguente:

![slope]

Come verrà spiegato nella sezione riguardante la PSO, l'algoritmo si muove all'interno dello spazio di ricerca in maniera autonoma e non controllabile. Gli input per la funzione di minimizzazione sono generati in maniera pseudo-casuale, tentando tutte le combinazione possibili fra i valori. Lo slope viene calcolato su questi valori, e questo porta sicuramente ad avere almeno un caso in cui *x2 = x1*, causando un errore nella esecuzione a causa di una divisione per zero.

La formula dello slope è stata quindi modificata per gestire il problema di avere zero al denominatore calcolando il seguente limite:

![limit-slope]

Questo ha portato ad un nuovo problema da gestire, ovvero quello dei valori infiniti. Per evitare che lo slope assuma valore infinito quando la *x* tende a *0* si è deciso di calcolare il limite l'arcotangente della funzione di slope.
La funzione di calcolo definitiva dello slope è la seguente

![fixed-slope]


# Pyswarm
Per la fase di ottimizzazione è stato utilizzato l'algoritmo della Particle Swarm Optimization, descritto nel dettaglio nel capitolo precedente. Per utilizzare l'algoritmo all'interno del sistema sviluppato è stato integrato nel sistema il package [Pyswarm](https://github.com/tisimst/pyswarm), una delle implementazioni di maggior successo dell'algoritmo in questione.

Il package espone una sola funzione, che ha bisogno di tre soli parametri per la configurazione minimale tale da poter effettuare l'ottimizzazione. Molti parametri opzionali sono disponibili.

[seq-diagram]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/seq-diagram.jpg
[seq-diagram]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/comp-diagram.jpg
[series]: http://mathurl.com/y6uk9okq.png
[series-constr]: http://mathurl.com/y8erfuub.png
[min-constr]: http://mathurl.com/y9smuzhb.png
[max-constr]: http://mathurl.com/ybpbg2br.png
[output-format]: http://mathurl.com/y79eol9j.png
[fb]: http://mathurl.com/ycm3y8m3.png
[slope]: http://mathurl.com/yd3ejuxo.png
[limit-slope]: http://mathurl.com/yak3gcmk.png
[fixed-slope]: http://mathurl.com/yclhyrru.png