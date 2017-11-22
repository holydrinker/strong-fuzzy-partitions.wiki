# Progettazione
Nella seguente sezione vengono descritte le scelte progettuali adottate per la risoluzione del problema. Il sistema è realizzato in python, e durante questa fase si cerca di progettare una soluzione che sia modulare, manutenibile ed estendibile oltre che corretta.

Il problema generale è stato scomposto in problemi più piccoli. I sotto problemi individuati sono i seguenti:
* calcolo di una strong fuzzy partition con slope costante
* definire un insieme di funzioni obiettivo per la fase di minimizzazione
* fase di ottimizzazione

La risoluzione di ogni sotto problema prevede la progettazione di un modulo apposito, al quale viene delegato il compito di risolverlo. L'esecuzione principale è centralizzata in un modulo *main*, che ha il compito di utilizzare i moduli per risolvere ogni sotto problema e di comporre una pipeline coerente con gli obiettivi di questo studio. 
Per le operazioni condivise da più moduli è stato previsto un modulo di *utility*, per essere facilmente utilizzabile da ogni modulo.

Prima di entarre nel dettaglio di ogni fase viene mostrato un diagramma che descrive in maniera astratta la struttura del progetto, e un diagramma di sequenza che descrive l'interazione fra i moduli progettati.
Nel resto di questo capitolo si entrarà nel merito di ogni componente progettata.
![comp-diagram]
![seq-diagram]

### Generazione di una SFP a constant slope
Il primo modulo `strong_fuzzy_partition.py` non è altro che l'implementazione del processo di generazione di una strong fuzzy partition a slope costante accuratamente descritta nel capitolo 2. Il modulo principale si incarica di chiamare l'unica funzione `costant_slope` esposta dal modulo, passandogli come parametri una lista di tagli per ogni dimensione dello spazio da partizionare, e una lista di coppie di valore, che rappresentano il minimo e il massimo valore per ogni dimensione dello spazio.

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

È possibile utilizzare una rappresentazione alternativa per descrivere una serie di trapezi. Conoscendo i tagli su una dimensione, e conoscendo soltanto i vertici *a* di ogni trapezio, è possibile ricostruire l'intera serie, in quanto risulta che ![fb] e *c* e *d* sono ricavabili dalla *a* e dalla *b* del trapezio successivo.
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

È preferibile utilizzare questo tipo di rappresentazione compatta nei problemi di ottimizzazione per ridurre al minimo la quantità di informazione ridondante.
Tutte le funzioni che permettono di ricostruire una serie a partire da questi parametri sono implementate nel modulo di *utility*

### Definizione delle funzioni obiettivo
Una funzione obiettivo è la funzione oggetto del processo di ottimizzazione. L'obiettivo dell'ottimizzazione è quello di trovare un *x* nello spazio di ricerca in grado di rendere il valore di *f(x)* più basso possibile, dove per spazio di ricerca di intende un sottoinsieme del dominio della funzione.

In questo studio sono state definite e utilizzate per le sperimentazioni due funzioni obiettivo, racchiuse nel modulo `objective_function.py`:
* `minimize_slope_std` a partire da una rappresentazione compatta di un insieme di partizioni ricostruisce la partizione originale di ogni dimensione. Per ogni partizione viene estratta la lista degli slope in valore assoluto (che indicano l'inclinazione di ogni lato obliquo di ogni trapezio) e ne viene calcolata la deviazione standard. La funzione restituisce la media delle deviazioni standard degli slope per ogni dimensione. Cercare di minimizzare questa funzione significa favorire le partizioni a slope costanti fra quelle calcolabili all'interno dello spazio di ricerca.

* `minimize_slope_sum` a partire da una rappresentazione compatta di un insieme di partizioni, ricostruisce la partizione originale di ogni dimensione. Per ogni partizione viene estratta la lista degli slope in valore assoluto (che indicano l'inclinazione di ogni lato obliquo di ogni trapezio) e ne viene fatta la somma. La funzione restituisce la media delle somme degli slope per ogni dimensione, con segno meno davanti. Cercare di minimizzare questa funzione significa favorire le partizioni i cui trapezi hanno i lati obliqui il più perpendicolare possibili alla base maggiore e alla base minore.

Il calcolo dello slope di un segmento è un argomento che merita particolare attenzione.
Lo slope è l'inclinazione di un segmento che collega due punti nello spazio con coordinate *(x1, y1)* e *(x2, y2)*.
La formula per il calcolo dello slope è la seguente:

![slope]

Come è stato spiegato nel capitolo precedente, l'algoritmo PSO si muove all'interno dello spazio di ricerca in maniera autonoma e non controllabile. Gli input per la funzione di minimizzazione sono generati in maniera pseudo-casuale, tentando tutte le combinazione possibili fra i valori. Lo slope viene calcolato su questi valori, e questo porta sicuramente ad avere almeno un caso in cui *x2 = x1*, causando un errore nella esecuzione a causa di una divisione per zero.

La formula dello slope è stata quindi modificata per gestire il problema di avere zero al denominatore calcolando il seguente limite:

![limit-slope]

Questo ha portato ad un nuovo problema da gestire, ovvero quello dei valori infiniti. Per evitare che lo slope assuma valore infinito quando la *x* tende a *0* si è deciso di calcolare l'arcotangente del limite della funzione di slope.
La funzione di calcolo definitiva dello slope è la seguente

![fixed-slope]

Il valore *m* così facendo potrà essere calcolato su un dominio compreso fra *-inf* e *+inf* estremi inclusi, e avrà come codominio l'intervallo ![arctan-codom]. Una volta calcolata l'inclinazione di ogni lato obliquo, questo verrà inserito nella lista degli slope in valore assoluto, in modo tale che ogni slope sarà compreso nell'intervallo ![abs-arctan-codom]

### Ottimizzazione
La fase di ottimizzazione è delegata al modulo `particle_swarm_optimization.py` che espone la sola funzione `run`.
Tale funzione prende in input un insieme di partizioni (una per ogni dimensione) e la funzione obiettivo da minimizzare. L'obiettivo locale è quello di generare una rappresentazione compatta dei dati (come spiegato in precedenza) e di delineare lo spazio di ricerca, per poter innescare il meccanismo di ottimizzazione tramite l'utilizzo del package Pyswarm.

#### Pyswarm
Per la procedura vera e propria di ottimizzazione è stato utilizzato l'algoritmo della Particle Swarm Optimization, descritto nel dettaglio nel capitolo precedente. Per integrare l'algoritmo nel sistema sviluppato in questo studio, è stato utilizzato il package [Pyswarm](https://github.com/tisimst/pyswarm), una delle implementazioni di maggior successo dell'algoritmo in questione.

Il package espone una sola funzione, che ha bisogno di tre parametri obbligatori per poter procedere all'ottimizzazione. Molti parametri opzionali sono disponibili,ma l'unico utile ai fini di questo studio è stato il parametro `maxiter`, che determina il numero massimo di epoche entro cui deve avvenire l'ottimizzazione.

Uno dei tre parametri obbligatori è rappresentato dalla funzione da minimizzare. Gli altri due parametri sono i parametri che delimitano lo spazio di ricerca dell'algoritmo, e sono denominati *lower_bounds* (LB) e *upper_bounds* (UB). Se la funzione oggetto accetta in input dati *k*-dimensionali, anche i vettori LB e UB dovranno avere *k* dimensioni. L'algoritmo si occuperà si generare in maniera pseudo casuale un nuovo vettore *k*- dimensionale, tale che ogni *i*-esimo elemento del vettore dovrà essere compreso fra l'*i*-esimo estremo inferiore e l'*i*-esimo estremo superiore. Ogni nuovo vettore generato viene dato in input alla funzione da minimizzare, che verifica se il nuovo vettore è il miglior vettore trovato fino a quel momento. Al termine della iterazione (in base ai criteri di stop illustrati nel capitolo 2) il miglior vettore viene restituito alle funzioni chiamanti, fino a rientrare nel flusso generale.

Esempio di utilizzo di pyswarm:
```
from pyswarm import pso
def f(x):
    assert len(x) == 2
    return sum(x)
lb = [1, 4]
ub = [3, 10]

best_vector, best_fun_result = pso(f, lb, ub)
```

#### Calcolo dello spazio di ricerca
In questo studio, dato un problema specifico, è stato utilizzato l'insieme delle partizioni con slope costante generate nella prima fase descritta in questo capitolo come base per calcolare lo spazio di ricerca, dominio del problema di ottimizzazione.

Data una rappresentazione compatta di una partizione, i tagli, il minimo e il massimo di una dimensione, è possibile calcolare il range entro cui ogni elemento della partizione compatta (quindi ogni vertice *a*) può variare.
È necessario tenere a mente che:
* ogni vertice *b* può essere calcolato in funzione di *a* e del taglio *cut* con la formula ![fb]
* ogni vertice *a* si trova alla sinistra del taglio corrispondente, e ogni vertice *b* si trova alla destra del taglio di cui è funzione.
* è vero che ogni vertice *b* si trova alla destra del taglio in base al quale è stato calcolato, ma deve essere vero anche che *b* deve trovare alla sinistra del taglio succesivo. In altre parole, fra ogni vertice *a* ed ogni vertice *b* non può essere presente più di un taglio. Questo è garantito nella fase di costruizione di una partizione a constant slope, e deve continuare ad essere garantito in questa fase.

Fatte queste premesse, è facile calcolare l'estremo superiore per ogni vertice *a[i]*: l'unico vincolo che ci interessa soddisfare è che non superi il taglio alla sua destra, quindi l'estremo superiore per *a[i]* è *t[i]*. Intuitivamente, il limite inferiore di *a[i]* è *b[i-1]*. Questa intuizione è corretta, ma è fortemente soggetta alla disposizione dei tagli sul piano. Più nello specifico presenta problemi quando due tagli sono eccessivamente vicini.

Si tenga a mente che ogni vertice *b* di un trapezio è calcolato in funzione del vertice *a* dello stesso trapezio e del taglio corrispondente *t* con la seguente formula:

*b[i] = f(a[i], t[i])* 

dove

*f(a[i], t[i]) = a[i] + 2(t[i] - a[i])*

Si supponga di trovarsi nella seguente situazione:
* si vuole calcolare un l'i-esimo vertice b in funziona dell'i-esimo un vertice a = 2 e dell'i-esimo taglio t = 4
* sia cuts la lista dei tagli cuts = [1, 4, 5, 7]
* si calcola b con la formula precedente, e quindi b = f(2, 4) = 2 + 2 x 2 = 6

Il risultato è che b = 6 calcolata va oltre il taglio t[i+1] = 5, e questo viola le condizioni iniziali, portando alla definizione di trapezi non ben formati.

Il task di questa fase è quello di calcolare il range entro il quale può variare ogni a. Il ragionamento si basa su quanto detto finora ma non può essere esattamente lo stesso: il valore del vertice *a[i]* determina il valore del vertice *b[i]*, che a sua volta determina il valore di *a[i+1]* e così via. Nel calcolo di ogni range, non si conosce il valore esatto che potrà assumere *a[i]* durante il processo di generazione casuale di una partizione.

Siano *lb[i-1]* e *ub[i-1]* il lower bound e l'upper bound di *a[i-1]*.
Si supponga di voler calcolare *lb[i]* e *ub[i]* per *a[i]*, dove *ub[i]* è già noto essere *t[i]*.
Non conoscendo il valore di *a[i-1]* contenuto fra *lb[i-1]* e *ub[i-1]*, e quindi non è possibile calcolare *b[i-1]*, che sarebbe potuto essere *lb[i]* per lo stato iniziale *lb[i]*. Per avere la garanzia che che i trapazi siano ben formati, si assume che l'*a[i-1]* selezionato sarà esattamente *lb[i-1]*.

Lo stato di partenza del range calcolato per a[i] è il seguente:
* *lb[i] = f(lb[i - 1], t[i - 1])*
* *ub[i] = t[i]*

Lo stato di partenza diventa automaticamente stato finale a condizione che 
*f(lb[i], t[i]) < t[i+1]*
Questo è il caso da gestire, ovvero la violazione del vincolo che fra i vertici *a* e *b* ci sia un solo taglio. Se il range calcolato per *a[i]* (che è sempre minore di *t[i]*) genera un *b[i]* maggiore di *t[i+1]*, significa che fra *a[i]* e *b[i]* ci saranno due tagli, *t[i]* e *t[i+1]*.
L'obiettivo per ottenere lo stato finale è quello di correggere il lower bound di *a[i]* affinchè, anche nel caso pessimo, il valore per *b[i]* risulti essere minore di *t[i+1]*.
A questo punto la risoluzione del problema è banale: la soluzione adottata si basa sul fatto che *a* ed *f(a,t)* sono inversamente proporzionali, quindi la strategia prevede iterativamente di incrementare il valore di *lb[i]* e di ricalcolare *f(lb[i], t[i])* finchè tale valore non diventi minore di *t[i+1]*.

Segue lo pseudo codice dell'algoritmo della soluzione descritta:
![compute-bounds]
![fix]

Tramite ognuna delle fasi descritte è possibile ottenere una soluzione al problema: una partizione per ogni dimensione dello spazio dei dati, ottenuta cercando nello spazio di ricerca, calcolato a partire dalla strong fuzzy partition a slope costante, una partizione che minimizzi una data funzione obiettivo.

[seq-diagram]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/seq-diagram.jpg
[comp-diagram]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/comp-diagram.jpg
[series]: http://mathurl.com/y6uk9okq.png
[series-constr]: http://mathurl.com/y8erfuub.png
[min-constr]: http://mathurl.com/y9smuzhb.png
[max-constr]: http://mathurl.com/ybpbg2br.png
[output-format]: http://mathurl.com/y79eol9j.png
[fb]: http://mathurl.com/ycm3y8m3.png
[slope]: http://mathurl.com/yd3ejuxo.png
[limit-slope]: http://mathurl.com/yak3gcmk.png
[fixed-slope]: http://mathurl.com/y7qdzaxt.png
[compute-bounds]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/compute_bounds_algorithm.jpeg
[fix]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/fix_algorithm.jpeg
[arctan-codom]: http://mathurl.com/yar547zx.png
[abs-arctan-codom]: http://mathurl.com/ya58a2co.png