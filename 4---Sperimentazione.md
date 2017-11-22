In questo capitolo vengono mostrati e discussi i risultati ottenuti implementando la soluzione proposta, partendo dalle configurazioni con cui sono stati impostati gli esperimenti.

Gli esperimenti sono stati impostati su uno spazio bidimensionale, per fare in modo di poter plottare in maniera comprensibile i risultati ottenuti e avere gli strumenti necessari per farne una valutazione qualitativa.
Per uno spazio bidimensionale sono richiesti in input:
* due liste di tagli
* due liste di coppie minimo - massimo

#### Dati di input
```
cuts_list = [[3, 8, 15, 23], [4, 7, 10]]
minmax_list = [[2, 25], [3, 15]]
```

#### Generazione della partizione a constant slope
La strong fuzzy partition a constant slope costituisce il punto di partenza dello studio. Con i dati di input appena specificati viene generata con successo la seguente partizione (in versione, estesa, non compatta):
```
[[2, 2, 2.75, 3.25, 7.75, 8.25, 14.75, 15.25, 22.75, 23.25, 25, 25], [3, 3, 3.75, 4.25, 6.75, 7.25, 9.75, 10.25, 15, 15]]
```
Graficamente, la partizione si mostra esattamente come ci si aspettava. I lati obliqui di tutti i trapezi hanno di fatto la stessa inclinazione, per entrambe le dimensioni:

![constant-slope]

#### Dal constant slope allo spazio di ricerca
A partire dalle partizioni appena calcolate, e possibile seguire la procedura descritta nel capitolo della progettazione per calcolare lo spazio di ricerca, necessario per procedere alla fase di ottimizzazione.
In primo luogo, è necessario rappresentare le partizioni in maniera compatta:
```
[2.75, 7.75, 14.75, 22.75, 3.75, 6.75, 9.75]
```
Conoscendo gli estremi di ogni dimensione ed i tagli associati, e possibile calcolare lo spazio di ricerca a partire dalla rappresentazione compatta delle partizioni ottenute con il constant slope con l'algoritmo *COMPUTE_BOUNDS*.
I range di variabilità associati ad ogni partizione sono i seguenti, e rispettano i requisiti descritti nel capitolo precedente:
```
lb: [2, 4, 12, 21.00000000000047, 3, 5, 9]
ub: [3, 8, 15, 23, 4, 7, 10]
```

Nel capitolo precedente era stato introdotto un parametro opzionale messo a disposizione da pyswarm per customizzare il processo di ottimizzazione. Il parametro in questione riguarda il numero massimo di iterazioni che l'algoritmo deve effettuare per cercare la miglior soluzione possibile all'interno dello spazio di ricerca. Il parametro è impostato di default al valore 100. Tuttavia, con tale configurazione il calcolatore su cui sono state effettuate le sperimentazioni non è riuscito a terminare le computazioni, provocando addirittura lo shut-down della macchina, dovuto all'eccesso di memoria utilizzata. 
Per questo motivo è stato deciso di utilizzare 10 come numero di iterazioni per il confronto fra le due funzioni obiettivo
```
max_iter = 10
```
A questo punto, l'ultimo elemento che manca per innescare il meccanismo di ottimizzazione è la funzione da minimizzare. Come spiegato nel capitolo 3, le funzioni previste per questo studio sono due, e le sperimentazioni sono state effettuate coinvolgendole chiaramente entrambe.

#### Risultati
La cosa più interessante dei risultati ottenuti è che questi si comportano in maniera consona alle aspettative nonostante il basso numero di iterazioni, obbligato da problemi computazionali e 10 volte più basso del numero di iterazioni previste dalla configurazione di default di pyswarm.

Seguono i risultati ottenuti selezionando come funzione obiettivo la minimizzazione della deviazione standard degli slope:
```
Stopping search: maximum iterations reached --> 10
Best fitnessfunc's output found: 0.00453474582971
Best fiting data: [  2.32218624   7.30287079   14.33270244   22.26897241   3.55186005   6.5514936    9.55144312]
optimal series: [[2, 2, 2.3221862439457874, 3.6778137560542126, 7.3028707866118259, 8.6971292133881732, 14.332702444795702, 15.667297555204298, 22.268972412044008, 23.731027587955992, 25, 25], [3, 3, 3.5518600492454082, 4.4481399507545918, 6.551493604405378, 7.448506395594622, 9.551443118272628, 10.448556881727372, 15, 15]]
```
Il plot della serie ottimale ottenuta:

![minstd-10]

Se i risultati attesi prevedevano che le partizioni candidate più favorite dall'algoritmo sarebbero state quelle con slope costante, i risultati ottenuti appaiono in linea con le aspettative, sia quantitavamente (la *best fitnessfunc's output found* è molto vicina allo zero), sia qualitativamente (osservando il grafico).

Seguono ora i risultati ottenuti utilizzando la seconda funzione obiettivo, con lo scopo di minimizzare la somma degli slope:
```
Stopping search: maximum iterations reached --> 10
Best fitnessfunc's output found: -5.49778714378
Best fiting data: [  3.   8.  15.  23.   4.   7.  10.]
optimal series: [[2, 2, 3.0, 3.0, 8.0, 8.0, 15.0, 15.0, 23.0, 23.0, 25, 25], [3, 3, 4.0, 4.0, 7.0, 7.0, 10.0, 10.0, 15, 15]]
Done in 2.72133368254 minutes
```
Il plot della serie ottimale ottenuta:

![minsum-10]

Il risultato di questo esperimento risulta interessante, perchè la serie trovata è la miglior serie che si possa trovare per quello che è il compito della funzione obiettivo. Minimizzare la somma di tutti gli slope significa avere come serie ottima una serie di rettangoli, piuttosto che di trapezi. Nelle 10 iterazioni a disposizione, la serie trovata è esattamente una serie di rettangoli.

Purtroppo non è possibile controllare la funzione di minimizzazione importata da pyswarm per evitare la formazione di una serie di rettangoli piuttosto che di trapezi. Quello che si può fare, però, è penalizzare tutte le serie calcolate dalla funzione di minimizzazione che abbiano al loro interno almeno un rettangolo. Questo artificio è stato implementata all'interno della funzione di minimizzazione della somma.
```
Stopping search: maximum iterations reached --> 10
Best fitnessfunc's output found: -5.43751850809
Best fiting data: [  2.78725161   7.98115303  14.99713983  22.98072029   3.98223004   7.   9.96964814]
optimal series: [[2, 2, 2.7872516073058318, 3.2127483926941682, 7.981153027407891, 8.0188469725921081, 14.997139831175222, 15.002860168824778, 22.980720292074473, 23.019279707925527, 25, 25], [3, 3, 3.9822300405271136, 4.0177699594728864, 7.0, 7.0, 9.969648144667234, 10.030351855332766, 15, 15]]
Done in 4.95612236659 minutes
```
Il grafico:

![1-minsum-fixed-10]

I risultati sono interessanti: si presenteno comunque buoni, ottenendo una serie di trapezi con i lati obliqui quasi perpendicolari alle basi, ad eccezione di uno. Questo risultato può essere interpretato come la scoperta di un minimo locale piuttosto che di un minimo globale. Aumentando il numero di iterazioni si prevede un miglioramento del risultato, ---che per questioni computazionale non è possibile effettuare. I risultati sono comunque utili ai fini di questo studio, in quanto è interessante osservare il comportamento della funzione di minimizzazione con gli stessi dati in input ma con funzioni obiettivo diverse.---

Dato che con 100 iterazioni si sono riscontrati problemi computazionali e con 10 è stato ottenuto il minimo locale, si è deciso di ripetere le sperimentazioni, cercando di aumentare di 10 i 10 il numero di iterazioni finchè la potenza computazionale della macchina la consente.
Seguono la lista dei risultati ottenuti con ogni configurazione:

#### max_iter = 20
*Mimizzazione della deviazione standard*
```
Stopping search: maximum iterations reached --> 20
Best fitnessfunc's output found: 0.000286309401844
Best fiting data: [  2.02775524   7.02825577  14.02649738  22.02583391   3.35491951 6.35526771   9.35546406]
optimal series: [[2, 2, 2.0277552407135508, 3.9722447592864492, 7.0282557694781529, 8.9717442305218462, 14.026497381830627, 15.973502618169373, 22.025833911991676, 23.974166088008324, 25, 25], [3, 3, 3.3549195086126162, 4.6450804913873842, 6.3552677062052894, 7.6447322937947106, 9.355464062031956, 10.644535937968044, 15, 15]]
Done in 9.20381944974 minutes
```

![20-std]

*Minimizzazione della somma*
```
Stopping search: maximum iterations reached --> 20
Best fitnessfunc's output found: -5.49497224934
Best fiting data: [  2.99900798   8.          14.99960734  22.99966382   3.99980987 6.99998133   9.99911476]
optimal series: [[2, 2, 2.9990079828163148, 3.0009920171836852, 8.0, 8.0, 14.999607337043942, 15.000392662956058, 22.999663817755874, 23.000336182244126, 25, 25], [3, 3, 3.9998098749658779, 4.0001901250341216, 6.999981334978794, 7.000018665021206, 9.9991147556256106, 10.000885244374389, 15, 15]]
Done in 8.4340080142 minutes
```

![20-fixed-sum]

#### max_iter = 30
*Mimizzazione della deviazione standard*
```
Stopping search: maximum iterations reached --> 30
Best fitnessfunc's output found: 1.07958002773e-05
Best fiting data: [  2.           7.00006609  14.00007479  22.0001522    4.           7.          10.        ]
optimal series: [[2, 2, 2.0, 4.0, 7.0000660928536398, 8.9999339071463602, 14.000074794875781, 15.999925205124219, 22.000152198521704, 23.999847801478296, 25, 25], [3, 3, 4.0, 4.0, 7.0, 7.0, 10.0, 10.0, 15, 15]]
Done in 8.57938894828 minutes
```

![30-std]

*Minimizzazione della somma*
```
Stopping search: maximum iterations reached --> 30
Best fitnessfunc's output found: -4.91760513205
Best fiting data: [  2.99995844   7.9999083   14.99994842  23.           4.           5.85258996     9.99992478]
optimal series: [[2, 2, 2.999958444295058, 3.000041555704942, 7.9999082960262911, 8.0000917039737089, 14.999948418457386, 15.000051581542614, 23.0, 23.0, 25, 25], [3, 3, 4.0, 4.0, 5.8525899620775359, 8.1474100379224641, 9.9999247826396545, 10.000075217360346, 15, 15]]
Done in 12.6049890161 minutes
```

![30-fixed-sum]

#### max_iter = 40
*Mimizzazione della deviazione standard*
```
Stopping search: maximum iterations reached --> 40
Best fitnessfunc's output found: 0.0356954949096
Best fiting data: [  2.           6.66775238  13.64917102  21.13521303   3.41858119 6.41857675   9.41857039]
optimal series: [[2, 2, 2.0, 4.0, 6.667752383190118, 9.332247616809882, 13.649171016594641, 16.350828983405357, 21.135213027735407, 24.864786972264593, 25, 25], [3, 3, 3.4185811916776343, 4.5814188083223657, 6.4185767493712618, 7.5814232506287382, 9.4185703910337768, 10.581429608966223, 15, 15]]
Done in 16.9768114487 minutes
```

![40-std]

*Minimizzazione della somma*
```
Stopping search: maximum iterations reached --> 40
Best fitnessfunc's output found: -4.84398249192
Best fiting data: [  2.99998145   8.          14.99996004  21.14634838   3.99999949   6.9999997    9.99991909]
optimal series: [[2, 2, 2.9999814529860198, 3.0000185470139802, 8.0, 8.0, 14.999960036850659, 15.000039963149341, 21.146348384836006, 24.853651615163994, 25, 25], [3, 3, 3.9999994932319534, 4.0000005067680462, 6.9999997005571837, 7.0000002994428163, 9.9999190879536517, 10.000080912046348, 15, 15]]
Done in 16.3891426524 minutes
```

![40-fixed-sum]

#### max_iter = 50
*Mimizzazione della deviazione standard*

non terminato

*Minimizzazione della somma*
```
Stopping search: Swarm best objective change less than 1e-08
Best fitnessfunc's output found: -5.49778447658
Best fiting data: [  2.99999996   7.99999992  15.          22.99999752   4.           7.      9.99999994]
optimal series: [[2, 2, 2.9999999579668364, 3.0000000420331636, 7.999999922305296, 8.000000077694704, 15.0, 15.0, 22.999997515888424, 23.000002484111576, 25, 25], [3, 3, 3.9999999983949315, 4.0000000016050681, 7.0, 7.0, 9.999999938243727, 10.000000061756273, 15, 15]]
Done in 18.3779511491 minutes
```

![50-fixed-sum]




[constant-slope]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/constant-slope.png
[minstd-10]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/minstd_iter_10.png
[minsum-10]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/minsum_iter_10.png
[1-minsum-fixed-10]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/1minsum-fixed_iter_10.png
[20-std]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/20-std.png
[20-fixed-sum]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/20-fixedsum.png
[30-std]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/30-std.png
[30-fixed-sum]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/30-fixedsum.png
[40-std]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/40-std.png
[40-fixed-sum]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/40-fixedsum.png
[50-fixed-sum]: https://github.com/holydrinker/strong-fuzzy-partitions/blob/master/wiki-img/50-fixedsum.png