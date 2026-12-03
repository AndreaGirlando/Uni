### Ensemble Learning
L’*ensemble learning* combina le previsioni di più modelli per costruire un unico classificatore o regressore. Indichiamo con $h_1,\ldots,h_L$ gli $L$ modelli base (*base learners*): dato un input $x$, ciascun modello produce una previsione $h_i(x)$, mentre l’ensemble restituisce la previsione finale $H(x)$.

I modelli base possono essere anche modelli semplici, detti *weak learners*. L’idea è che non debbano risolvere ciascuno l’intero problema: se commettono errori su esempi diversi, le previsioni corrette di alcuni modelli possono compensare gli errori degli altri. Per costruire l’ensemble distinguiamo quindi due passaggi: ottenere modelli che si completano a vicenda e stabilire come combinare le loro uscite.
#### Averaging
Nell’*averaging* tutti i modelli contribuiscono allo stesso modo. In regressione le previsioni sono valori numerici sulla stessa scala, quindi possiamo calcolarne direttamente la media: $$H(x)=\frac{1}{L}\sum_{i=1}^{L}h_i(x)$$
In classificazione, se i modelli restituiscono direttamente una classe, combiniamo le uscite attraverso un *voto*: ogni modello assegna un voto alla classe che prevede e l’ensemble sceglie la classe che raccoglie più voti. In questo modo non facciamo la media dei codici numerici delle etichette.
#### Weighted averaging
Se i modelli non hanno tutti la stessa affidabilità, possiamo attribuire un peso maggiore a quelli che prevedono meglio. Nel *weighted averaging* associamo al modello $h_i$ un peso $w_i\geq 0$, con almeno un peso positivo, e dividiamo la somma pesata per la somma dei pesi: $$H(x)=\frac{\sum_{i=1}^{L}w_i h_i(x)}{\sum_{i=1}^{L}w_i}$$
Dividere per la somma dei pesi equivale a normalizzarli prima di combinarli: $$\bar w_i=\frac{w_i}{\sum_{j=1}^{L}w_j},\qquad \sum_{i=1}^{L}\bar w_i=1,\qquad H(x)=\sum_{i=1}^{L}\bar w_i h_i(x)$$
Se i pesi sommano già a 1, non serve un’ulteriore normalizzazione. Se tutti i pesi normalizzati valgono $1/L$, ritroviamo l’averaging. Con un voto pesato sommiamo invece i pesi dei modelli che votano per ciascuna classe.
#### Gating
Nel weighted averaging i pesi sono gli stessi per qualsiasi input. Se i modelli sono specializzati in regioni diverse dello spazio delle caratteristiche, conviene che sia l’input $x$ a determinare quale modello usare. Una *gating function* $g$ riceve $x$ e restituisce l’indice del modello a cui affidare la previsione: $$g(x)\in\{1,\ldots,L\},\qquad H(x)=h_{g(x)}(x)$$
Per associare a ciascun modello un peso che dipende da $x$, il modello di gating può produrre dei punteggi $s_1(x),\ldots,s_L(x)$ e trasformarli con la *softmax*: $$p_i(x)=\frac{e^{s_i(x)}}{\sum_{j=1}^{L}e^{s_j(x)}},\qquad \sum_{i=1}^{L}p_i(x)=1$$
Questi pesi possono essere usati per una media pesata che varia con l’input, $H(x)=\sum_{i=1}^{L}p_i(x)h_i(x)$. Nella selezione di un solo modello, $g(x)$ è l’indice del peso più grande e la previsione è quella del solo modello selezionato.
#### Stacking
Nello *stacking* non fissiamo a priori una regola di combinazione. Usiamo le previsioni dei modelli base come caratteristiche per un modello di livello superiore, detto *meta-learner* e indicato con $C$. L’addestramento avviene in due fasi:
1. Addestriamo i modelli base sul training set. Per ogni esempio $x$ del validation set raccogliamo le loro uscite nel vettore $(h_1(x),\ldots,h_L(x))$.
2. Addestriamo $C$ sui vettori così ottenuti, usando le risposte osservate del validation set come obiettivi.

Per prevedere la risposta di un nuovo input $x$, calcoliamo prima le uscite dei modelli base e poi le passiamo a $C$: $$H(x)=C\bigl(h_1(x),\ldots,h_L(x)\bigr)$$
Il validation set permette a $C$ di apprendere come combinare le previsioni su esempi che i modelli base non hanno usato per il proprio addestramento.
### Tecniche di manipolazione dei dati
Per ottenere modelli base che commettano errori diversi, possiamo variare i dati che ricevono durante l’addestramento. Nel *bagging* ogni modello vede una replica diversa del training set; nel *boosting* l’addestramento di ciascun modello dipende dagli errori commessi nei passi precedenti.
#### Bootstrap replication
Dato un training set $D$ di $n$ osservazioni, costruiamo una *replica bootstrap* estraendo uniformemente da $D$ per $n$ volte con reinserimento. La replica ha la stessa dimensione di $D$, ma può contenere più copie di alcune osservazioni e non contenerne altre. Ripetendo il procedimento otteniamo $L$ repliche $D_1,\ldots,D_L$ e possiamo addestrare ogni modello base $h_i$ su $D_i$.

A ogni estrazione, la probabilità di non selezionare una determinata osservazione è $1-1/n$. Poiché le $n$ estrazioni con reinserimento sono indipendenti, la probabilità che l’osservazione non compaia mai nella replica è: $$\left(1-\frac{1}{n}\right)^n\xrightarrow[n\to\infty]{}e^{-1}\approx 0.368$$
Per $n$ sufficientemente grande, in ciascuna replica rimane quindi escluso in media circa il $36{,}8\%$ delle osservazioni originali.
#### Bagging
Il *bagging* (*bootstrap aggregating*) usa le repliche bootstrap per addestrare più modelli e ne aggrega le previsioni:
1. Generiamo $L$ repliche bootstrap a partire dal training set.
2. Addestriamo un modello base su ciascuna replica, senza usare gli errori di un modello per addestrare il successivo.
3. Per ciascun esempio del test set, combiniamo le previsioni dei modelli mediante averaging o weighted averaging per ottenere una sola previsione. Confrontiamo le previsioni dell’ensemble con le risposte osservate per valutarne le prestazioni.

Se un modello è sensibile al campione su cui viene addestrato, repliche diverse possono produrre previsioni diverse. L’aggregazione attenua le variazioni delle singole previsioni e riduce la *varianza*, rendendo l’ensemble più stabile rispetto ai modelli base.
#### Boosting
Il *boosting* costruisce un modello forte combinando una sequenza di modelli deboli. I modelli non sono addestrati separatamente come nel bagging: gli errori rilevati a un passo orientano l’addestramento al passo successivo. Nel caso di AdaBoost, questo avviene dando più importanza agli esempi misclassificati.

| Aspetto                  | Bagging                                                   | Boosting                                                                                       |
| ------------------------ | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Dati di addestramento    | Repliche ottenute campionando con reinserimento           | Gli errori di un passo determinano quali esempi contano di più al passo successivo             |
| Addestramento            | I modelli base sono addestrati separatamente              | I modelli base sono addestrati in sequenza                                                     |
| Scopo della combinazione | Rendere più stabili le previsioni riducendone la varianza | Costruire un modello forte aggiungendo modelli che cercano di correggere gli errori precedenti |
### AdaBoost
*AdaBoost* (*Adaptive Boosting*) costruisce un classificatore binario come combinazione pesata di $T$ classificatori deboli. Consideriamo il training set $\{(x_i,y_i)\}_{i=1}^{n}$, con $y_i\in\{-1,+1\}$. Al passo $t$ addestriamo un classificatore $h_t$ che restituisce a sua volta un’etichetta in $\{-1,+1\}$.

Nell’algoritmo compaiono due tipi di pesi:
- $w_{t,i}$ è il peso dell’esempio $i$ nel training al passo $t$. Il vettore $w_t=(w_{t,1},\ldots,w_{t,n})$ è una distribuzione sugli esempi, quindi i pesi sommano a 1.
- $\alpha_t$ è il peso del classificatore $h_t$ nel voto finale. Dipende da quanto bene $h_t$ classifica gli esempi secondo la distribuzione $w_t$.
#### Addestramento e aggiornamento dei pesi
Inizializziamo la distribuzione in modo uniforme, così da dare la stessa importanza a tutti gli esempi: $$w_{1,i}=\frac{1}{n},\qquad i=1,\ldots,n$$
Per $t=1,\ldots,T$ eseguiamo i seguenti passaggi:
1. *Addestriamo $h_t$ con i pesi $w_t$.* Un esempio con un peso maggiore influenza di più l’addestramento: sbagliarlo conta di più nella scelta del classificatore.
2. *Calcoliamo l’errore pesato.* Sommiamo i pesi degli esempi misclassificati da $h_t$: $$\varepsilon_t=\sum_{i:\,y_i\neq h_t(x_i)}w_{t,i}$$ È la probabilità di estrarre, secondo $w_t$, un esempio che $h_t$ classifica male. Al primo passo, poiché ogni esempio pesa $1/n$, otteniamo la frazione di esempi misclassificati. Per proseguire con l’aggiornamento usiamo un classificatore con $0<\varepsilon_t<1/2$. Se $\varepsilon_t=1/2$, il suo voto ha peso zero. Se $\varepsilon_t>1/2$, occorre un classificatore migliore sulla distribuzione corrente. Se $\varepsilon_t=0$, $h_t$ classifica correttamente tutti gli esempi con peso positivo. In questo caso il logaritmo del passo successivo diverge e possiamo fermarci e usare $h_t$ come classificatore.
3. *Assegniamo un peso al classificatore.* Il peso è metà del logaritmo del rapporto tra il peso totale degli esempi classificati correttamente e quello degli esempi classificati male: $$\alpha_t=\frac{1}{2}\ln\left(\frac{1-\varepsilon_t}{\varepsilon_t}\right)$$ Più piccolo è $\varepsilon_t$, più grande è $\alpha_t$ e più il voto di $h_t$ conta nell’ensemble. Per $0<\varepsilon_t<1/2$ il peso è positivo; quando l’errore si avvicina a $1/2$, il peso tende a zero.
4. *Aggiorniamo i pesi non ancora normalizzati degli esempi.* Il prodotto $y_i h_t(x_i)$ vale $+1$ se la previsione è corretta e $-1$ se è errata: $$\widetilde w_{t+1,i}=w_{t,i}\exp\bigl(-\alpha_t y_i h_t(x_i)\bigr)=\begin{cases}w_{t,i}e^{-\alpha_t} & \text{se }y_i=h_t(x_i),\\w_{t,i}e^{+\alpha_t} & \text{se }y_i\neq h_t(x_i).\end{cases}$$ Per $\alpha_t>0$, prima della normalizzazione i pesi dei corretti diminuiscono e quelli degli errati aumentano.
5. *Normalizziamo i pesi.* Dividiamo tutti i pesi aggiornati per la loro somma: $$Z_t=\sum_{j=1}^{n}\widetilde w_{t+1,j},\qquad w_{t+1,i}=\frac{\widetilde w_{t+1,i}}{Z_t}$$ La normalizzazione riporta la somma dei pesi a 1 senza alterarne i rapporti. Usiamo la nuova distribuzione $w_{t+1}$ per addestrare il modello successivo.

Per vedere l’effetto dell’aggiornamento quando $0<\varepsilon_t<1/2$, separiamo gli esempi in base all’esito della previsione di $h_t$. Prima dell’aggiornamento il totale dei pesi è $1-\varepsilon_t$ per i corretti ed $\varepsilon_t$ per gli errati. Sostituendo l’espressione di $\alpha_t$, i due totali non ancora normalizzati diventano: $$(1-\varepsilon_t)e^{-\alpha_t}=\sqrt{\varepsilon_t(1-\varepsilon_t)},\qquad \varepsilon_t e^{+\alpha_t}=\sqrt{\varepsilon_t(1-\varepsilon_t)}$$
Dopo la normalizzazione i due gruppi pesano quindi $1/2$ ciascuno. Se $h_t$ ha un errore pesato inferiore a $1/2$, gli esempi che ha sbagliato ricevono nel complesso più peso di quanto ne avessero prima. Il modello successivo viene così addestrato dando più importanza proprio a quegli esempi.
#### Voto pesato
Se completiamo i $T$ passi, l’ensemble contiene i classificatori $h_1,\ldots,h_T$ e i loro pesi $\alpha_1,\ldots,\alpha_T$. Per un nuovo input $x$ sommiamo le previsioni pesate e prendiamo il segno del punteggio ottenuto: $$F_T(x)=\sum_{t=1}^{T}\alpha_t h_t(x),\qquad H(x)=\operatorname{sign}\bigl(F_T(x)\bigr)$$
Ogni classificatore che prevede $+1$ aggiunge il proprio peso al punteggio, mentre ogni classificatore che prevede $-1$ lo sottrae. Il segno indica quale delle due classi prevale nel voto pesato. I pesi degli esempi $w_{t,i}$ servono soltanto durante l’addestramento: nel voto finale entrano i pesi dei classificatori $\alpha_t$.
#### Caso studio: Two Moons
Il dataset sintetico *Two Moons* contiene due classi disposte lungo mezzalune intrecciate. Una sola retta non riesce a separare le due forme. Come modelli base usiamo *decision stumps*, cioè alberi di decisione con una sola divisione: ciascuno applica una soglia a una sola caratteristica e produce una frontiera rettilinea.

Dopo $t$ iterazioni la previsione dipende dal segno della somma dei primi $t$ voti pesati: $$F_t(x)=F_{t-1}(x)+\alpha_t h_t(x),\qquad F_0(x)=0$$
Un nuovo stump aggiunge il suo contributo al punteggio già ottenuto. Nelle regioni in cui questo contributo fa cambiare segno alla somma, cambia la classe prevista. La frontiera dell’ensemble, cioè il confine tra le regioni assegnate alle due classi, può quindi essere formata da più tratti invece che da una sola retta.
![[AdaBoost - frontiera di decisione Two Moons.png|center|640]]
1. Dopo la prima iterazione ($t=1$) la frontiera è quella del primo stump: una retta orizzontale.
2. Dopo $12$ iterazioni la frontiera presenta già più tratti orizzontali e verticali.
3. A $t=25$ e a $t=50$ la frontiera ha una struttura a gradini che segue meglio la disposizione delle due classi. L’ensemble combina così soglie semplici per approssimare una separazione non lineare.
