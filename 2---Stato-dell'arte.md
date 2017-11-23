## Design of Strong Fuzzy Partition
La logica fuzzy è una logica in grado di attribuire a ciascuna proposizione un grado di verità compresa fra 0 e 1. Questo porta alla nascita di nuove strutture matematiche basate su questo tipo di logica, come gli insiemi fuzzy. La funzione che determina l'appartrenenza di un elemento ad un insieme fuzzy non è di tipo booleano come nella teoeria dell'insiemistica classica, bensì ha un codominio compreso fra 0 e 1 (estremi inclusi). Questo tipo di strutture permettono una modellazione della realtà più autentica e ugualmente formale rispetto alle strutture dell'insiemistica classica. 

Questo lavoro parte dallo studio delle _Strong Fuzzy Partition_ (SFP), un rappresentazione per la discretizzazione di un insieme di valori continui tramite un serie di insiemi fuzzy.
In letteratura sono presenti più tipi di SFP, e le più utilizzate sono le SFP triangolari e le SFP trapezoidali. La differenza fondamentale fra questi due tipi di SFP sta nel fatto che in una SFP triangolare esiste un solo punto dello spazio in cui le istanze posso avere un grado di appartenenza all'insieme uguale ad 1. In questo studio ci si concentra sullo studio delle SFP trapezoidali. 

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

Dati i valori di minimo e massimo e un insieme di tagli su una dimensione, non esiste alcun modo per determinare una SFP in maniera univoca. Esistono potenzialmente infiniti modi per determinare una SFP dati i vincoli descritti.
La sezione successiva illustra un algoritmo per la generazione di una SFP su una dimensione, a partire da un insieme di tagli, un valore minimo e un valore massimo.

### Constant Slope
Il *constant slope* è un algoritmo che consente di generare una SFP trapezoidale associata ad una dimensione, a partire da un insieme di tagli, da un valore minimo e da un valore massimo. Tutti i trapezi avranno lo stesso slope (in valore assoluto).
Dato un insieme di tagli ![cuts], un valore minimo *m* e uno massimo *M* è possibile generare una SFP a slope constante 

![trap-sfp]

tale che per ![trap-idx] si ha:

* ![trap-sfp-r1]
* ![trap-sfp-r2]
* ![trap-sfp-r3]
* ![trap-sfp-r4]
* ![trap-sfp-r5]

La generazione avviene tramite il seguente algoritmo:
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

Come già anticipato, l'algoritmo descritto si occupa di generare una e una sola SFP in base ai vincoli definiti. In base a ciò è possibile pensare ad un problema di ottimizzazione che, a partire dalla SFP a constant slope,  si occupi di determinare nuove SFP per la discretizzazione, che continuino a rispettare i vincoli iniziali.
La sezione precedente illustra l'algoritmo utilizzato per l'ottimizzazione.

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

[trap-idx]: http://mathurl.com/ybq23rdl.png
[trap-sfp]: http://mathurl.com/ybws4syv.png
[trap-sfp-r1]: http://mathurl.com/ycr97bqb.png
[trap-sfp-r2]: http://mathurl.com/yathh68g.png
[trap-sfp-r3]: http://mathurl.com/yc658lsn.png
[trap-sfp-r4]: http://mathurl.com/y8qluwms.png
[trap-sfp-r5]: http://mathurl.com/ya249zza.png

## Particle Swarm Optimization
La *Particle Swarm Optimization (PSO)* è una tecnica di ottimizzazione per funzioni continue e non lineari che rientra nell'ambito della *Swarm Intelligence (SI)*. La SI è una branca dell'intelligenza artificiale che prende in considerazione lo studio di sistemi organizzati, in cui le azioni intraprese dai singoli componenti dipendono dai comportamenti di tutti gli altri elementi del sistema, dando vita al concetto di intelligenza collettiva. Questi concetti hanno le radici nelle metodologie su cui si basano gli algoritmi genetici e il calcolo evolutivo, in cui l'obiettivo è quello di partire da un insieme di dati (popolazione) e di simularne l'evoluzione nel corso di alcune epoche, con l'obiettivo di migliorare gli elementi della popolazione secondo certe misure prestabilite. Un algoritmo di ottimizzazione fa esattamente la stessa cosa, muovendosi all'interno di uno spazio di ricerca e finchè non si è raggiunta una istanza che rappresenta un minimo globale per una certa funzione di riferimento, detta _funzione di costo_ o _funzione obiettivo_.

La PSO è ispirata al volo degli stormi. Uno stormo svolge in maniera concreta il task che si è appena descritto in maniera astratta. Uno stormo che si muove all'interno di uno spazio di ricerca durante una fase di caccia può essere visto come una istanza multidimensionale dello spazio delle istanze, che cerca di raggiungere nel modo più efficiente possibile la sua destinazione, ad esempio un campo di mais da cui cibarsi. Gli aspetti che portano un singolo componente di uno stormo a modificare la sua traiettoria di volo si basano fortemente sulla distanza inter-individuale con gli altri uccelli, sulla propria esperienza (acquisita durante tutta la fase di volo) e sulla conoscenza condivisa.

Mantenendo la terminologia uilizzata finora per far riferimento alla metafora dello stormo, è possibile spiegare in maniera generale la procedura che muove quest'ultimo verso il campo di mais. Ogni uccello si muove attraverso lo spazio di ricerca, valutando in ogni momento quanto è distante dalla sua destinazione secondo alcuni parametri. In ogni momento della ricerca, ogni uccello ricorda la miglior posizione all'interno dello spazio da lui visitata, e lo fa sapere a tutti gli altri elementi dello stormo. In questo modo è possibile sfruttare sia la "memoria autobiografica" di ogni uccello sia la "conoscenza condivisa" all'interno dello stormo, in quanto tutti conoscono la miglior posizione trovata da ciascun membro del sistema. Si assuma che gli elementi dello stormo cambino posizione simultaneamente, e si identifichi ogni movimento collettivo con il nome "epoca". Dopo ogni epoca, ogni elemento aggiorna la propria memoria autobiografica e si controlla qual'è la miglior posizione trovata nell'epoca corrente. Se la miglior posizione trovata in questa epoca è migliore di quella trovata nell'epoca precedente, la conoscenza condivisa viene aggiornata. Nell'epoca successiva, ogni elemento dello stormo attingerà sia alla propria memoria autobiografica sia alla conoscenza condivisa per sapere verso dove indirizzare il volo, e ripeterà il procedimento appena spiegato fino al raggiungere la propria destinazione.

#### Formalizzazione del problema in un contesto bidimensionale
Per una prima formalizzazione del problema si considera per semplicità una spazio bidimensionale.
* Sia *f* la funzione obiettivo che data una posizione nello spazio di ricerca restituisce un valore numerico per indicare la qualità di tale posizione. Più è basso il valore *v* di *f(x, y)* più *(x, y)* rappresenta una buona soluzione al problema.
* Ogni agente memorizza sia il miglior valore in base ad f(x, y), sia la posizione (x, y) ad esso associata
* Sia *n* il numero di agenti all'interno del sistema.
* Siano *pbest[]*, *pbestx[]* e *pbesty* dei vettore di *n* posizioni, in cui per *i = 1, 2,...n* si ha che *pbest[i]* è il valore *v* associato alla miglior posizione mai visitato dal i-esimo agente all'interno dello spazio di ricerca. La posizione associata al valore *v* è memorizzata in *pbestx[i]* e *pbesty[i]*. In sintesi *f(pbestx[i], pbesty[i]) = pbest[i]*
* Sia *gbest* un valore intero compreso fra 1 ed n, che indica la posizione all'interno del vettore pbest in cui si trova il miglior valore trovato in un dato momento
* Siano *presentx[]*, *presenty[]*, *vx[]* e *vy[]*, dei vettori di *n* posizioni. In ogni momento, l'i-esimo agente è dotato di una posizione *(presentx[i], presenty[i])* e di una velocità associata ad ogni dimensione dello spazio. In questo esempio bidimensionale, vx[i] rappresenta la velocità sull'asse x dell'i-esimo agente (se vx[i] > 0 l'agente si sta spostando verso destra, verso sinistra altrimenti) e vy[i] la velocità sull'asse y dell'i-esimo agente (se vy[i] > 0 l'agente si sta spostando verso l'alto, verso il basso altrimenti).

In ogni epoca vanno aggiornati pbest[] e gbest calcolando i nuovi valori dando in input alla funzione obiettivo f la posizione attuale di ogni agente. Dopo questa fase, l'obiettivo è quello di modificare la velocità di ogni agente confrontandone la posizione attuale con pbest[] e gbest. Intuitivamente, se presentx[i] > pbest[i], significa che l'obiettivo valutato in base alla memoria autobiografica dell'i-esimo agente si trova alla sinistra dell'agente, e quindi la sua velocità va aggiornata facendole assumere un valore negativo per cambiare direzione. Stessa cosa si può fare tenendo conto della conoscenza condivisa piuttosto che della memoria autobiografica. La stessa valutazione va fatta anche sull'asse y.

Si utilizzano un parametro di sistema e una componente stocastica per determinare quantitativamente la variazione di velocità su ogni dimensione.

Siano:
* _p-increment_ un parametro di sistema per pesare l'incremento di velocità quando si considera la componente locale (pbest[])
* _g-increment_ un parametro di sistema per pesare l'incremento di velocità quando si considera la componente globale (gbest)
* _rand()_ la componente stocastica

A questo punto è facile aggiornare la velocità di ogni agente in base all'aspetto di cui si è deciso di tenere conto.

Aspetto locale:
* se _presentx[] > pbestx[]_ allora _vx[] = vx[] - rand() * p-increment_
* se _presentx[] < pbestx[]_ allora _vx[] = vx[] + rand() * p-increment_
* se _presenty[] > pbesty[]_ allora _vy[] = vy[] - rand() * p-increment_
* se _presenty[] < pbesty[]_ allora _vy[] = vy[] + rand() * p-increment_

Aspetto globale
* sia g = gbest
* se _presentx[] > pbestx[g]_ allora _vx[] = vx[] - rand() * g-increment_
* se _presentx[] < pbestx[g]_ allora _vx[] = vx[] + rand() * g-increment_
* se _presenty[] > pbesty[g]_ allora _vy[] = vy[] - rand() * g-increment_
* se _presenty[] < pbesty[g]_ allora _vy[] = vy[] + rand() * g-increment_

### Formalizzazione del problema in un contesto multidimensionale
Estendendo il problema ad un contesto multidimensionale, occorre sostituire ogni vettore con una matrice *D x N*, dove *D* sono le dimensioni dello spazio di ricerca ed *N* è il numero degli agenti. Non occorre più quindi tenere traccia ad esempio del vettore *vx[]* e del vettore *vy[]*, ma esclusivamente della matrice delle velocità *v[][]* (lo stesso accade per i vettori *pbestx[]*, *pbesty[]*, *presentx[]*, *presenty[]*.

Nel paragrafo precedente si è visto come è possibile aggiornare i valori relativi ad una dimensione tenendo conto dell'aspetto locale piuttosto che dell'aspetto globale. L'obiettivo è quello di aggiornare la matrice delle velocità tenendo conto sia dell'aspetto locale sia di quello globale.

La matrice è aggiornata sommando le due componenti, come segue:

_v[][] = v[][] +_

_p-increment * rand() * (pbest[][] - present[][]) +_

_g-increment * rand() * (pbest[][g]) - present[][]_

È possibile notare che le disequazioni enunciate alla fine del paragrafo precedente sono state sostituite con una sottrazione più generale, che cattura tutti i casi delle disequazioni producendone lo stesso effetto. Alcuni esperimenti presenti in letteratura hanno affermato che i risultati migliori si ottengono settando p-increment e di g-increment allo stesso valore. Il valore che porta ai risultati migliori si è visto essere 2.
La formula finale per l'aggiornamento della matrice risulta quindi essere la seguente: 

_v[][] = v[][] +_

_2 * rand() * (pbest[][] - present[][]) +_

_2 * rand() * (pbest[][g]) - present[][]_

Come in tutti gli algoritmi evolutivi, la procedura iterativa di aggiornamento della matrice continua finchè un criterio di stop non è raggiunto.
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

[trap-sfp]: http://mathurl.com/ybws4syv.png