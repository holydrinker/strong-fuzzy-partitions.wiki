> Manca la bibliografia!

## Design of Strong Fuzzy Partition
La logica fuzzy è una logica in grado di attribuire a ciascuna proposizione un grado di verità compresa fra 0 e 1. Questo porta alla nascita di nuove strutture matematiche basate su questo tipo di logica, come gli insiemi fuzzy. La funzione che determina l'appartrenenza di un elemento ad un insieme fuzzy non è di tipo booleano come nella teoeria dell'insiemistica classica, bensì ha un codominio compreso fra 0 e 1 (esterni inclusi). Questo tipo di strutture permettono una modellazione della realtà più autentica e ugualmente formale rispetto alle strutture dell'insiemistica classica. 

Questo lavoro parte dallo studio delle _Strong Fuzzy Partition_ (SFP), una tecnica che permette di rappresentare delle partizioni di uno spazio vettoriale come degli insiemi fuzzy, privandoli della proprietà della mutua esclusione.
> Piuttosto impreciso. (i) Le SFP non sono una tecnica; (ii) non ci interessa la struttura di spazio vettoriale; (iii) non c'è bisogno di privare gli insiemi fuzzy della mutua esclusione

 Dato uno spazio ![s] e due sue partizioni ![s1] e ![s2], un elemento ![x] può appartenere all'insieme fuzzy corrispondente alla partizione ![s1] con probabilità ![p1] e al'insieme fuzzy corrispondente alla partizione ![s2] con probabilità ![p2].
> Impreciso. Gli insiemi fuzzy *non* modellizzano la probabilità.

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

> Occorre sottolineare (direi nell'introduzione) che la generazione di una SFP trapezoidale non è unica dati i vincoli (cut e limiti), quindi si può pensare a un problema di ottimizzazione della SFP rispetto a un obiettivo. Questo giustifica l'adozione del PSO.

## Particle Swarm Optimization
La *Particle Swarm Optimization (PSO)* è una metodo di ottimizzazione per funzioni continue e non lineari che rientra nell'ambito della *Swarm Intelligence (SI)*. La SI è una branca dell'intelligenza artificiale che prende in considerazione lo studio di sistemi organizzati, in cui le azioni intraprese dai singoli componenti dipendono dai comportamenti di tutti gli altri elementi del sistema, dando vita al concetto di intelligenza collettiva. Questi concetti hanno le radici nelle metodologie su cui si basano gli algoritmi genetici e il calcolo evolutivo, in cui l'obiettivo è quello di partire da una insieme di dati (popolazione) e di simularne l'evoluzione nel corso di alcune epoche, con l'obiettivo di migliorare gli elementi della popolazione secondo certe misure prestabilite. Un algoritmo di ottimizzazione fa esattamente la stessa cosa, muovendosi all'interno di uno spazio di ricerca e finchè non si è raggiunta una istanza che rappresenta un minimo globale per una certa funzione di riferimento (funzione di costo).

Il PSO è ispirata al volo degli stormi. Uno stormo svolge in maniera concreta il task che si è appena descritto in maniera astratta. Uno stormo che si muove all'interno di uno spazio di ricerca durante una fase di caccia può essere visto come una istanza multidimensionale dello spazio, che cerca di raggiungere nel modo più efficiente possibile la sua destinazione, ad esempio un campo di mais da cui cibarsi. Gli aspetti che portano un singolo componente di uno stormo a modificare la sua traiettoria di volo si basano fortemente sulla distanza inter-individuale con gli altri uccelli, sulla esperienza di ogni componente del sistema e sulla conoscenza condivisa.

Mantenendo la terminologia uilizzata finora per far riferimento alla metafora dello stormo, è possibile spiegare in maniera generale la procedura che muove quest'ultimo verso il campo di mais. Ogni uccello si muove attraverso lo spazio, valutando in ogni momento quanto è distante dalla sua destinazione secondo alcuni parametri. In ogni momento della ricerca, ogni uccello ricorda la miglior posizione di spazio visitata, e lo fa sapere a tutti gli altri elementi dello stormo. In questo modo è possibile sfruttare sia la "memoria autobiografica" di ogni uccello sia la "conoscenza condivisa" all'interno dello stormo, in quanto tutti conoscono la miglior posizione trovata da ciascun membro del sistema. Si assuma che gli elementi dello stormo cambino posizione simultaneamente, e si identifichi ogni movimento collettivo con il nome "epoca". Dopo ogni epoca, ogni elemento aggiorna la propria memoria autobiografica e si controlla qual'è la miglior posizione trovata nell'epoca corrente. Se la miglior posizione trovata in questa epoca è migliore di quella trovata nell'epoca precedente, la conoscenza condivisa viene aggiornata. Nell'epoca successiva, ogni elemento dello stormo attingerà sia alla propria memoria autobiografica sia alla conoscenza condivisa per sapere verso dove indirizzare il volo, e ripeterà il procedimento appena spiegato fino al raggiungere la propria destinazione.

Per una prima formalizzazione del problema si considera per semplicità una spazio bidimensionale.
Sia ![pbest] il vettore in cui viene memorizzato il miglior valore di ricerca trovato da ciascun elemento del sistema. 
Siano i vettori ![pbestx] e ![pbesty], della stessa lunghezza di ![pbest], i vettori in cui vengono salvate le posizioni relative agli elementi di ![pbest]. Sia *f* una funzione di costo, che prende in input la posizione dell'agente e ne restituisce un valore numerico che indica la distanza dall'obiettivo. L'obiettivo del sistema è quello di minimizzare la funzione di costo, e il miglior valore della funzione trovato per l'i-esimo agente viene memorizzato in ![pbesti], e le coordinate della posizione in cui è stato trovato tale valore sono salvate in ![pbestxi] e ![pbestyi]. 
Il sistema tiene conto di una variabile intera ![gbest], che dopo ogni iterazione viene aggiornata alla posizione del vettore ![pbest] in cui è presente il miglior valore in base alla funzione *f*.

Dopo ogni iterazione, ogni agente si trova in una nuova posizione in coordinate ![presentx] e ![presenty], e modifica la propria velocità su ogni dimensione ![vx] e ![vy] tenendo conto della versione aggiornata di ![pbest] e ![gbest].

Estendendo il problema ad un contesto multidimensionale, il sistema sostituisce i vettori utilizzate finora con delle matrici di dimensioni D x N, dove D è il numero di dimensioni ed N il numero di agenti. A questo punto è possibile enunciare come avviene l'aggiornamento della velocità di spostamento di ogni agente all'interno dello spazio:
![matrix-formula]

Come in tutti gli algoritmi evolutivi, l'interazione continua finchè un criterio di stop non è raggiunto.
I criteri di stop che dopo ogni iterazioni vengono valutati sono i seguenti:
* numero massimo di iterazioni raggiunto (stabilito dall'utente)
* il valore della funzione f all'epoca corrente differisce dal valore di f all'epoca precedente sotto una certa soglia

[pbest]: http://mathurl.com/yc9w4ksu.png
[pbestx]: http://mathurl.com/ybvzfo4x.png
[pbesty]: http://mathurl.com/y8cwltwy.png
[pbesti]: http://mathurl.com/ycekzygm.png
[pbestxi]: http://mathurl.com/ycukddmp.png
[pbestyi]: http://mathurl.com/yccnpdyh.png
[gbest]: http://mathurl.com/yatmyfxq.png
[presentx]: http://mathurl.com/yaez8agr.png
[presenty]: http://mathurl.com/y7bcklfh.png
[vx]: http://mathurl.com/y8ejwnlz.png
[vy]: http://mathurl.com/ya4spty6.png
[matrix-formula]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/pso_update.jpeg