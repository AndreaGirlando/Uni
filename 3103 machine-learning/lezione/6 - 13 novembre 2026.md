### Reti neurali
Un singolo percettrone decide la classe confrontando una combinazione lineare delle feature con una soglia. La frontiera di decisione è quindi una retta in due dimensioni e un iperpiano in dimensione maggiore. Quando le classi non sono separabili in questo modo, non basta cambiare i pesi del percettrone: bisogna trasformare la rappresentazione degli input prima di prendere la decisione.
Una *rete neurale* realizza questa trasformazione componendo più strati di neuroni. Ogni strato riceve i valori prodotti dal precedente e li trasforma prima di passarli al successivo. Gli strati nascosti permettono di apprendere dai dati una rappresentazione utile per il compito, invece di fissare a mano tutte le feature da fornire al classificatore.

#### Neurone artificiale e funzione di attivazione
Un neurone riceve un vettore di input $\mathbf x=(x_1,\ldots,x_d)^\top$. Prima calcola una somma pesata a cui aggiunge un termine costante, detto *bias*: $$z=\mathbf w^\top\mathbf x+b=\sum_{j=1}^d w_jx_j+b$$
I pesi stabiliscono il contributo dei singoli input, mentre il bias permette di traslare la risposta del neurone. La quantità $z$ è la *pre-attivazione*. L'uscita del neurone si ottiene applicando una *funzione di attivazione* $f$: $$a=f(z)$$
In una rete con più strati, l'uscita di un neurone diventa uno degli input dei neuroni dello strato successivo. Le attivazioni non lineari sono essenziali: se usassimo solo l'identità, la composizione di più trasformazioni affini sarebbe ancora una trasformazione affine. Per esempio, con due strati otterremmo: $$W^{(2)}(W^{(1)}\mathbf x+\mathbf b^{(1)})+\mathbf b^{(2)}=(W^{(2)}W^{(1)})\mathbf x+W^{(2)}\mathbf b^{(1)}+\mathbf b^{(2)}$$
Aumentare il numero di strati, in questo caso, non permetterebbe di rappresentare una relazione non lineare tra input e output.

#### Esempio: il problema dello XOR
Nello XOR l'uscita vale 1 se i due ingressi sono diversi e 0 altrimenti. I punti $(0,1)$ e $(1,0)$ appartengono alla classe 1, mentre $(0,0)$ e $(1,1)$ appartengono alla classe 0. Le due coppie occupano le diagonali opposte del quadrato unitario, quindi nessuna retta le separa.
Con due neuroni nascosti possiamo riconoscere separatamente le due configurazioni positive. Indicando con $\mathbf 1\{\cdot\}$ la funzione indicatrice, definiamo: $$a_1=\mathbf 1\{x_1-x_2\ge 0.5\},\qquad a_2=\mathbf 1\{x_2-x_1\ge 0.5\}$$
Il primo neurone si attiva solo per $(1,0)$ e il secondo solo per $(0,1)$. Per ottenere l'uscita basta controllare che almeno uno dei due neuroni si sia attivato: $$\widehat y=\mathbf 1\{a_1+a_2\ge 0.5\}$$
Nel nuovo spazio $(a_1,a_2)$ entrambi gli esempi negativi sono rappresentati da $(0,0)$, mentre quelli positivi sono rappresentati da $(1,0)$ e $(0,1)$. Una singola soglia lineare è quindi sufficiente *dopo* la trasformazione. Lo strato nascosto non fornisce direttamente la classe: costruisce le feature con cui lo strato di uscita prende la decisione.

#### Multi-Layer Perceptron
Il *Multi-Layer Perceptron* (MLP) è una rete *feed-forward* completamente connessa: l'informazione procede dall'ingresso all'uscita senza cicli e ogni neurone di uno strato riceve le attivazioni di tutti i neuroni dello strato precedente. Distinguiamo:
- *Strato di input*: contiene le feature dell'osservazione.
- *Strati nascosti*: trasformano le feature iniziali in rappresentazioni intermedie. Strati diversi possono avere numeri diversi di neuroni.
- *Strato di output*: usa l'ultima rappresentazione per produrre una probabilità, una distribuzione sulle classi o una previsione numerica, a seconda del compito.

Numeriamo gli strati da $1$ a $L$, con $\mathbf a^{(1)}=\mathbf x$. Indichiamo con $d_\ell$ il numero di unità dello strato $\ell$ e con $W^{(\ell)}$ la matrice dei pesi che collega lo strato $\ell-1$ allo strato $\ell$. Il peso $W^{(\ell)}_{ji}$ collega l'unità $i$ di partenza all'unità $j$ di arrivo. La pre-attivazione di quest'ultima è: $$z_j^{(\ell)}=b_j^{(\ell)}+\sum_{i=1}^{d_{\ell-1}}W_{ji}^{(\ell)}a_i^{(\ell-1)}$$
Per l'intero strato scriviamo: $$\mathbf z^{(\ell)}=W^{(\ell)}\mathbf a^{(\ell-1)}+\mathbf b^{(\ell)},\qquad \mathbf a^{(\ell)}=f_\ell(\mathbf z^{(\ell)})$$
Negli strati nascosti $f_\ell$ si applica elemento per elemento. Il vettore $\mathbf b^{(\ell)}$ contiene un bias per ogni unità di arrivo; equivalentemente, ciascun bias è il peso associato a un ingresso costante uguale a 1. Ogni strato completamente connesso ha quindi $d_\ell(d_{\ell-1}+1)$ parametri. Con $d$ feature, $h$ neuroni nascosti e un'unica uscita, il totale è $h(d+1)+(h+1)$.

#### Funzioni di attivazione
La discesa del gradiente richiede di calcolare come cambia l'uscita di un neurone al variare della sua pre-attivazione. Il gradino binario separa nettamente due casi, ma ha derivata nulla fuori dalla soglia e non è derivabile nella soglia: non fornisce quindi un gradiente utile per addestrare gli strati nascosti.

| Funzione | Espressione $f(z)$ | Derivata $f'(z)$ |
| --- | --- | --- |
| Identità | $z$ | $1$ |
| Sigmoide logistica | $\dfrac{1}{1+e^{-z}}$ | $f(z)(1-f(z))$ |
| Tangente iperbolica | $\tanh(z)=\dfrac{2}{1+e^{-2z}}-1$ | $1-f(z)^2$ |
| Arcotangente | $\arctan(z)$ | $\dfrac{1}{1+z^2}$ |
| ReLU | $\max(0,z)$ | $0$ per $z<0$, $1$ per $z>0$ |
| PReLU | $\alpha z$ per $z<0$, $z$ altrimenti | $\alpha$ per $z<0$, $1$ per $z>0$ |
| ELU | $\alpha(e^z-1)$ per $z<0$, $z$ altrimenti | $\alpha e^z$ per $z<0$, $1$ per $z>0$ |
| Softplus | $\log(1+e^z)$ | $\dfrac{1}{1+e^{-z}}$ |

La sigmoide e la tangente iperbolica si avvicinano ai valori estremi del proprio intervallo di uscita quando $z$ ha modulo grande; in quelle zone la derivata tende a zero. La ReLU annulla le pre-attivazioni negative e lascia invariate quelle positive; in $z=0$ le due pendenze non coincidono. La softplus realizza una transizione liscia tra un tratto quasi piatto e uno quasi lineare.

#### Approssimazione universale
Una rete *feed-forward* con un solo strato nascosto, un numero finito ma sufficientemente grande di neuroni e un'attivazione adatta, come la sigmoide, può approssimare una funzione continua su un insieme compatto. Data una funzione continua $g:\mathcal K\subset\mathbb R^d\to\mathbb R$ e fissato $\varepsilon>0$, esiste una rete che realizza una funzione $\widehat g$ tale che: $$\sup_{\mathbf x\in\mathcal K}\lvert g(\mathbf x)-\widehat g(\mathbf x)\rvert<\varepsilon$$
Per esempio, combinando sigmoidi traslate e scalate si può approssimare $g(x)=\sin x$ su $[0,2\pi]$. Il risultato riguarda la *capacità di rappresentazione*: non stabilisce quanti neuroni servano, non indica come trovare i pesi e non garantisce la generalizzazione. Uno strato nascosto può dover essere molto largo; più strati permettono spesso di rappresentare la stessa funzione in modo più compatto.

#### Strato di uscita e funzione di costo
Gli strati nascosti costruiscono la rappresentazione $\mathbf a^{(L-1)}$. Lo strato finale calcola i punteggi $\mathbf z^{(L)}$ a partire da questa rappresentazione. La trasformazione dei punteggi e la funzione di costo dipendono dalla risposta da prevedere.

| Compito | Strato di uscita | Funzione di costo |
| --- | --- | --- |
| Classificazione binaria | Un'unità con sigmoide, che restituisce $P(Y=1\mid\mathbf x)$ | Entropia incrociata binaria |
| Classificazione multiclasse | $K$ punteggi, uno per classe, normalizzati con la softmax | Entropia incrociata multiclasse |
| Regressione | Un'uscita lineare per ogni risposta quantitativa | Errore quadratico medio |

##### Classificazione multiclasse
Con $K$ classi, i punteggi $z_c^{(L)}$ sono i *logit*: non sono ancora probabilità. La *softmax* applica l'esponenziale a ogni punteggio e divide per la somma degli esponenziali: $$\widehat p_c=a_c^{(L)}=\frac{\exp(z_c^{(L)})}{\sum_{k=1}^K\exp(z_k^{(L)})},\qquad c=1,\ldots,K$$
Le probabilità sono positive e sommano a 1. La classe predetta è quella a cui la rete assegna la probabilità maggiore. La classe osservata $y^{(i)}$ dell'esempio $i$ si può rappresentare con un vettore *one-hot* $\mathbf y^{(i)}$, la cui componente $y_c^{(i)}=\mathbf 1\{y^{(i)}=c\}$ vale 1 solo in corrispondenza della classe corretta.
Indicando con $\Theta$ l'insieme di tutti i pesi e i bias, l'*entropia incrociata* media sui $n$ esempi di addestramento è: $$J(\Theta)=-\frac1n\sum_{i=1}^n\sum_{c=1}^K y_c^{(i)}\log\widehat p_c^{(i)}=-\frac1n\sum_{i=1}^n\log\widehat p_{y^{(i)}}^{(i)}$$
Per ogni esempio rimane un solo termine, quello della classe osservata. Il costo è piccolo quando la rete assegna a quella classe una probabilità vicina a 1 e cresce quando la probabilità assegnata è bassa. Con una sola uscita sigmoide e risposta $y\in\{0,1\}$, lo stesso principio dà la perdita binaria: $$\mathcal L(y,\widehat p)=-y\log\widehat p-(1-y)\log(1-\widehat p)$$

##### Regressione
Per una risposta quantitativa non serve normalizzare le uscite in probabilità. Si usa l'identità nello strato finale, quindi $\widehat{\mathbf y}=\mathbf z^{(L)}$. Ogni unità di uscita è un regressore lineare sulle *feature apprese*; la relazione con gli input iniziali può essere non lineare grazie agli strati nascosti.
Con una o più risposte quantitative si sommano gli errori quadratici delle componenti e si fa la media sugli esempi. Il fattore $1/2$ semplifica la derivazione: $$J(\Theta)=\frac1{2n}\sum_{i=1}^n\lVert\widehat{\mathbf y}^{(i)}-\mathbf y^{(i)}\rVert^2$$

#### Addestramento, backpropagation e inferenza
Fissata l'architettura, l'obiettivo dell'addestramento è trovare i parametri che minimizzano il costo: $$\widehat\Theta=\operatorname*{arg\,min}_{\Theta}J(\Theta)$$
I pesi vengono inizializzati con piccoli valori casuali, per esempio nell'intervallo $[-\varepsilon,\varepsilon]$. Se neuroni dello stesso strato partissero con gli stessi parametri e ricevessero gli stessi gradienti, continuerebbero a produrre la stessa trasformazione. L'inizializzazione casuale serve a *rompere la simmetria* e permette a neuroni diversi di apprendere feature diverse.

Nella *propagazione in avanti* (*forward pass*) si calcolano pre-attivazioni e attivazioni dall'ingresso all'uscita. La perdita confronta l'uscita con il valore reale, ma il dataset non fornisce un valore desiderato per ciascun neurone nascosto. Per aggiornare un peso interno bisogna quindi risalire dalla perdita ai calcoli che l'hanno determinata. Nel *grafo computazionale* i nodi rappresentano gli ingressi e le operazioni, mentre le frecce indicano quali valori vengono usati in ogni calcolo. La *backpropagation* percorre il grafo in senso inverso e applica la regola della catena.

##### Gradiente dell'ultimo strato
Per un singolo esempio indichiamo con $\mathcal L$ la perdita e con $\boldsymbol\delta^{(\ell)}=\partial\mathcal L/\partial\mathbf z^{(\ell)}$ il gradiente rispetto alle pre-attivazioni dello strato $\ell$. Con softmax ed entropia incrociata possiamo scrivere la perdita come: $$\mathcal L=-\sum_{c=1}^K y_c z_c^{(L)}+\log\!\left(\sum_{k=1}^K e^{z_k^{(L)}}\right)$$
Il primo termine deriva dal logaritmo del numeratore della softmax; il secondo dal denominatore comune, perché $\sum_c y_c=1$. Derivando rispetto al logit della classe $c$ otteniamo: $$\delta_c^{(L)}=-y_c+\frac{e^{z_c^{(L)}}}{\sum_{k=1}^K e^{z_k^{(L)}}}=\widehat p_c-y_c$$
Anche con sigmoide ed entropia incrociata binaria si ottiene $\delta^{(L)}=\widehat p-y$. Nel caso di uscita lineare e perdita $\tfrac12\lVert\widehat{\mathbf y}-\mathbf y\rVert^2$, il gradiente di uscita è $\boldsymbol\delta^{(L)}=\widehat{\mathbf y}-\mathbf y$.

##### Gradiente degli strati nascosti
L'attivazione $a_j^{(\ell)}$ contribuisce a tutte le pre-attivazioni dello strato successivo a cui è collegata. Per calcolare il suo contributo alla perdita si sommano i gradienti provenienti da quelle unità, pesandoli per le connessioni. Si moltiplica poi per la derivata dell'attivazione locale: $$\delta_j^{(\ell)}=f_\ell'(z_j^{(\ell)})\sum_{k=1}^{d_{\ell+1}}W_{kj}^{(\ell+1)}\delta_k^{(\ell+1)}$$
In forma vettoriale, indicando con $\odot$ il prodotto elemento per elemento, otteniamo: $$\boldsymbol\delta^{(\ell)}=\bigl((W^{(\ell+1)})^\top\boldsymbol\delta^{(\ell+1)}\bigr)\odot f_\ell'(\mathbf z^{(\ell)})$$
Poiché $W_{ji}^{(\ell)}$ compare in $z_j^{(\ell)}$ moltiplicato per $a_i^{(\ell-1)}$, il gradiente del peso è il prodotto tra il gradiente dell'unità di arrivo e l'attivazione dell'unità di partenza: $$\frac{\partial\mathcal L}{\partial W_{ji}^{(\ell)}}=\delta_j^{(\ell)}a_i^{(\ell-1)},\qquad \frac{\partial\mathcal L}{\partial b_j^{(\ell)}}=\delta_j^{(\ell)}$$
Mediando i gradienti dei singoli esempi si ottengono quelli del costo $J$. La *backpropagation* calcola i gradienti; la *discesa del gradiente* li usa per aggiornare i parametri con un *learning rate* $\eta>0$: $$W^{(\ell)}\leftarrow W^{(\ell)}-\eta\frac{\partial J}{\partial W^{(\ell)}},\qquad \mathbf b^{(\ell)}\leftarrow\mathbf b^{(\ell)}-\eta\frac{\partial J}{\partial\mathbf b^{(\ell)}}$$
Si ripetono propagazione in avanti, calcolo dei gradienti e aggiornamento finché il costo si stabilizza o si raggiunge il numero massimo di iterazioni. In *inferenza* i parametri restano fissi: per un nuovo input si esegue soltanto la propagazione in avanti.

#### Capacità della rete e generalizzazione
| Architettura | Effetto sull'adattamento | Costo computazionale |
| --- | --- | --- |
| Rete piccola | Può non rappresentare i pattern dei dati e commettere errori elevati già sul training set (*underfitting*) | Minore |
| Rete grande | Può adattarsi molto bene al training set, compreso il rumore, e peggiorare sui dati nuovi (*overfitting*) | Maggiore |

Il numero di strati e il numero di neuroni per strato controllano la capacità del modello. In una rete grande si può aggiungere alla funzione di costo un termine di *regolarizzazione*, la cui importanza è controllata da $\lambda$, per limitare l'adattamento eccessivo ai dati di addestramento.

### Alberi decisionali
Un *albero decisionale* è un modello supervisionato che organizza la previsione in una gerarchia di test. Invece di usare un'unica regola su tutto lo spazio degli input, suddivide lo spazio in regioni e assegna una previsione a ciascuna regione. La struttura non è fissata a priori: rami e foglie vengono costruiti durante l'addestramento. In questo senso l'albero è un modello *non parametrico*.
- La *radice* è il punto di partenza e durante l'addestramento riceve tutti gli esempi.
- Un *nodo interno* applica una funzione di test $f_m(\mathbf x)$; ciascun esito corrisponde a un ramo.
- Una *foglia* termina il percorso. In classificazione restituisce un'etichetta o una distribuzione sulle classi; in regressione restituisce una stima numerica.

Per prevedere l'uscita di un nuovo esempio si parte dalla radice, si segue il ramo corrispondente all'esito di ogni test e si restituisce il valore della foglia raggiunta. Le condizioni incontrate lungo il cammino definiscono la regione associata alla foglia. Questa è la strategia *divide and conquer*: ogni test restringe il problema alla parte di spazio che contiene l'esempio.

#### Alberi univariati e divisione dello spazio
In un albero *univariato* ogni nodo testa un solo attributo alla volta. La forma del test dipende dal tipo di attributo:
- *Numerico*: il confronto $x_j>\tau$ crea due rami, uno per $x_j>\tau$ e uno per $x_j\le\tau$. Il confine è perpendicolare all'asse $x_j$.
- *Discreto*: un attributo con più valori può generare un ramo per ciascun valore. Per esempio, un attributo colore con valori rosso, blu e verde genera tre rami.

Consideriamo due feature, $x_1$ e $x_2$. Alla radice testiamo $x_1>\tau_1$. Se il test è falso, raggiungiamo una foglia di classe $C_1$; se è vero, testiamo $x_2>\tau_2$. Quest'ultimo test assegna la classe $C_2$ se è vero e $C_1$ altrimenti. La soglia su $x_2$ agisce quindi *solo* nella regione $x_1>\tau_1$. Anche se ogni test numerico usa un solo asse, più test in sequenza possono costruire una frontiera di decisione a tratti. Con input numerici le regioni associate alle singole foglie sono iperrettangoli.

#### Alberi di classificazione
##### Proporzioni di classe e impurità
Indichiamo con $N_m$ il numero di esempi di addestramento che raggiungono il nodo $m$ e con $N_{m,c}$ il numero di quelli appartenenti alla classe $C_c$. Alla radice $N_m=N$, cioè il numero totale di esempi. La proporzione di classe nel nodo stima la probabilità di appartenenza a $C_c$ per un esempio che raggiunge quel nodo: $$p_{m,c}=\frac{N_{m,c}}{N_m},\qquad \sum_{c=1}^K p_{m,c}=1$$
Un nodo è *puro* se tutti i suoi esempi appartengono alla stessa classe: una delle proporzioni vale 1 e tutte le altre valgono 0. Se il nodo contiene esempi di più classi, serve una misura che distingua una miscela quasi pura da una in cui le classi sono ben bilanciate. Una misura di impurità è l'*entropia di Shannon*: $$H_m=-\sum_{c=1}^K p_{m,c}\log_2p_{m,c},\qquad 0\log_2 0:=0$$
Nel caso binario, indicando con $p$ la proporzione della prima classe, l'entropia diventa: $$H(p)=-p\log_2p-(1-p)\log_2(1-p)$$
Se $p=0$ o $p=1$, l'entropia è zero perché raggiungere quel nodo basta a determinare la classe. Se $p=1/2$, l'entropia è massima e vale 1 bit. Con $K$ classi il massimo è $\log_2 K$ e si ottiene quando tutte hanno proporzione $1/K$. Altre misure usate per lo stesso scopo sono l'*indice di Gini*, che nel caso binario vale $2p(1-p)$, e l'*errore di classificazione*, che vale $1-\max(p,1-p)$.

##### Scelta dello split
Una divisione candidata del nodo $m$ genera $B$ figli. Nel figlio $j$ arrivano $N_{mj}$ esempi, di cui $N_{mj,c}$ appartengono alla classe $C_c$. La distribuzione di classe del figlio è quindi: $$p_{mj,c}=\frac{N_{mj,c}}{N_{mj}}$$
Per confrontare gli split non basta calcolare l'entropia di ciascun figlio: l'impurità di un ramo che riceve molti esempi deve incidere più di quella di un ramo che ne riceve pochi. L'impurità dopo uno split $s$ è la media pesata delle entropie dei figli: $$H'_m(s)=\sum_{j=1}^B\frac{N_{mj}}{N_m}H_{mj}=-\sum_{j=1}^B\frac{N_{mj}}{N_m}\sum_{c=1}^K p_{mj,c}\log_2p_{mj,c}$$
Il *guadagno di informazione* è la diminuzione di entropia prodotta dallo split: $$\Delta H_m(s)=H_m-H'_m(s)$$
Per un dato nodo $H_m$ è lo stesso per tutti gli split candidati. Massimizzare il guadagno equivale quindi a minimizzare $H'_m(s)$.

Per un attributo discreto si possono formare direttamente i gruppi corrispondenti ai diversi valori. Per un attributo numerico si ordinano i valori osservati nel nodo e si provano soglie intermedie tra valori distinti consecutivi. Non serve provare tutte le soglie reali: due soglie tra gli stessi valori consecutivi producono la stessa divisione degli esempi di addestramento.

Il guadagno di informazione può favorire gli attributi con molti valori distinti. Se ogni esempio avesse un identificativo diverso, uno split su quell'attributo produrrebbe un figlio puro per ogni esempio e annullerebbe l'entropia. I rami memorizzerebbero i dati di addestramento e non aiuterebbero a classificare un nuovo identificativo. Nella scelta dello split possiamo quindi tenere conto anche del numero di rami ottenuti.

##### Costruzione ricorsiva
L'apprendimento è *greedy*: in ciascun nodo si sceglie la miglior divisione per gli esempi che lo raggiungono, senza cercare contemporaneamente tutte le possibili strutture dell'albero. Una scelta ottima nel singolo nodo non garantisce l'albero globalmente più piccolo. Possiamo fermarci quando l'impurità è già sufficientemente bassa, cioè quando $H_m<\theta_I$ per una soglia $\theta_I$ fissata.
```text
GeneraAlbero(S):
    se S è puro o soddisfa un criterio di arresto:
        restituisci una foglia con le proporzioni delle classi in S

    miglior_split ← nessuno
    entropia_minima ← +∞
    per ogni attributo candidato:
        per ogni split ammissibile dell'attributo:
            suddividi S nei gruppi corrispondenti ai rami
            calcola l'entropia pesata dei gruppi
            se l'entropia è minore di entropia_minima:
                aggiorna entropia_minima e miglior_split

    se miglior_split è nessuno:
        restituisci una foglia con le proporzioni delle classi in S
    associa miglior_split al nodo
    per ogni ramo:
        costruisci il figlio con GeneraAlbero(esempi del ramo)
    restituisci il nodo
```
Se serve una sola etichetta, la foglia restituisce la classe con proporzione maggiore. Conservare le proporzioni permette invece di distinguere una foglia quasi pura da una in cui la classe maggioritaria prevale di poco. L'induzione ricorsiva basata sulla qualità dello split è alla base di algoritmi come CART, ID3 e C4.5.

##### Esempio: dataset *weather*
Il dataset contiene 14 esempi, descritti da `Outlook`, `Temperature`, `Humidity` e `Windy`, con due classi, `P` e `N`. Alla radice ci sono 9 positivi e 5 negativi. Dividendo per `Outlook` otteniamo:

| Valore di `Outlook` | Esempi `P` | Esempi `N` | Decisione successiva |
| --- | ---: | ---: | --- |
| `sunny` | 2 | 3 | `Humidity`: `high` → `N`, `normal` → `P` |
| `overcast` | 4 | 0 | Foglia `P` |
| `rain` | 3 | 2 | `Windy`: `true` → `N`, `false` → `P` |

Prima dello split l'entropia è $H(9/14)\approx0.940$. Il ramo `overcast` ha entropia zero; `sunny` e `rain` hanno la stessa entropia perché le proporzioni delle due classi sono invertite. L'impurità dopo la divisione e il guadagno risultano: $$H'_{\mathrm{radice}}=\frac5{14}H\!\left(\frac25\right)+\frac4{14}\cdot0+\frac5{14}H\!\left(\frac35\right)\approx0.694,\qquad \Delta H_{\mathrm{radice}}\approx0.247$$
La costruzione si ferma subito nel ramo puro `overcast`. Negli altri due rami si prosegue separatamente: il test su `Humidity` riguarda solo gli esempi `sunny`, mentre quello su `Windy` riguarda solo gli esempi `rain`. `Temperature` non compare nell'albero finale.

#### Alberi di regressione
Quando la risposta $y$ è quantitativa non possiamo valutare uno split contando le classi. Cerchiamo invece gruppi in cui le risposte osservate siano vicine tra loro, così che un solo valore possa rappresentare bene gli esempi di ciascun gruppo.
Sia $S_m$ l'insieme degli indici degli esempi che raggiungono il nodo $m$, con $N_m=\lvert S_m\rvert$. Se al nodo associamo una previsione costante $g$, l'errore quadratico medio nel nodo è: $$E_m(g)=\frac1{N_m}\sum_{i\in S_m}(y^{(i)}-g)^2$$
La costante migliore è la media delle risposte. Si ottiene annullando la derivata rispetto a $g$: $$\frac{dE_m(g)}{dg}=\frac2{N_m}\sum_{i\in S_m}(g-y^{(i)})=0\quad\Longrightarrow\quad g_m=\frac1{N_m}\sum_{i\in S_m}y^{(i)}$$
Indichiamo con $E_m=E_m(g_m)$ l'errore ottenuto usando questa media. Con l'indicatrice $b_m(\mathbf x)$, che vale 1 se $\mathbf x$ raggiunge $m$ e 0 altrimenti, possiamo calcolare lo stesso errore sommando su tutto il training set: $$E_m=\frac1{N_m}\sum_{i=1}^N (y^{(i)}-g_m)^2 b_m(\mathbf x^{(i)})$$

##### Valutazione di una divisione
Uno split divide $S_m$ nei gruppi $S_{mj}$. Ogni figlio $j$ usa la propria media $g_{mj}=\frac1{N_{mj}}\sum_{i\in S_{mj}}y^{(i)}$. L'errore dopo lo split si calcola confrontando ogni risposta con la media del *figlio in cui cade*: $$E'_m(s)=\frac1{N_m}\sum_{j=1}^B\sum_{i\in S_{mj}}(y^{(i)}-g_{mj})^2=\sum_{j=1}^B\frac{N_{mj}}{N_m}E_{mj}$$
Si sceglie l'attributo, e la soglia se l'attributo è numerico, che minimizza $E'_m(s)$ o, equivalentemente, massimizza la riduzione $E_m-E'_m(s)$. La procedura è la stessa della classificazione, ma si sostituisce l'entropia con l'errore quadratico e si memorizza una stima numerica anziché una distribuzione di classi.

Se vogliamo limitare l'errore peggiore sui dati osservati, possiamo confrontare gli split usando il massimo scarto assoluto: $$\max_{1\leq j\leq B}\max_{i\in S_{mj}}\lvert y^{(i)}-g_{mj}\rvert$$
In questo caso scegliamo la divisione che rende più piccolo questo massimo.

Se l'errore del nodo è inferiore a una soglia $\theta_r$, si può arrestare la crescita e memorizzare $g_m$ nella foglia. Con una sola feature, assegnare una media a ogni foglia produce una funzione *a gradini*: la previsione è costante dentro ogni intervallo e può cambiare al passaggio da un intervallo al successivo. Per esempio, con $\theta_r=0.5$ si ottiene un albero con tre regioni: $x<1.36$ con previsione $1.37$, $1.36\le x<3.16$ con previsione $-1.35$, e $x\ge3.16$ con previsione $1.86$. Riducendo $\theta_r$ a $0.2$ e poi a $0.05$, più nodi superano la soglia d'errore e vengono divisi. La funzione segue più da vicino gli esempi di addestramento, ma aumenta il rischio di adattarsi al rumore.
Una foglia può anche contenere un *modello locale*, per esempio una regressione lineare $g_m(\mathbf x)=\mathbf w_m^\top\mathbf x+b_m$, stimata sugli esempi che la raggiungono. In questo caso la previsione può variare anche all'interno della stessa regione.

#### Pruning e scelta della complessità
Un albero può continuare a dividere esempi fino a creare foglie quasi pure o con errore di regressione molto basso. Questo riduce l'errore di addestramento, ma le decisioni basate su pochi esempi sono sensibili alle variazioni del campione. Il *pruning* limita la complessità dell'albero per ridurne la varianza e migliorare la generalizzazione.

| Strategia | Quando interviene | Criterio |
| --- | --- | --- |
| *Pre-pruning* | Durante la crescita | Si rende terminale un nodo, per esempio quando contiene pochi esempi, l'impurità o l'errore è già abbastanza basso, oppure si è raggiunta la profondità massima. |
| *Post-pruning* | Dopo aver fatto crescere l'albero | Si sostituisce un sottoalbero con una foglia candidata e si confrontano le prestazioni su un insieme separato, il *pruning set*. |

Nel *post-pruning* la classe maggioritaria o la media della foglia candidata si calcola sugli esempi di addestramento che raggiungono la radice del sottoalbero. Il *pruning set*, non usato per far crescere l'albero, serve a decidere se la sostituzione conviene: se la foglia non peggiora la prestazione, si può eliminare il sottoalbero. Il *pre-pruning* è più rapido perché evita di costruire i rami che si vogliono escludere; il *post-pruning* permette di valutare l'utilità di un intero sottoalbero già costruito e in genere produce alberi più accurati.

#### Estrazione di regole da un albero
Ogni percorso dalla radice a una foglia corrisponde a una regola `IF–THEN`. La parte `IF` è la congiunzione dei test incontrati lungo il percorso; la parte `THEN` è l'uscita della foglia. Le regole ricavate dall'albero sono *esaustive* e *mutuamente esclusive*: ogni osservazione raggiunge una sola foglia. Se più foglie assegnano la stessa classe, le condizioni dei rispettivi cammini si possono riunire con un `OR`.

Consideriamo un albero di regressione che usa l'età alla radice. Sopra i $38.5$ anni la previsione dipende dagli anni trascorsi nel lavoro, mentre fino a $38.5$ anni dipende dal tipo di lavoro:

| Condizioni del percorso (`IF`) | Previsione (`THEN`) |
| --- | ---: |
| Età $>38.5$ e anni nel lavoro $>2.5$ | $0.8$ |
| Età $>38.5$ e anni nel lavoro $\le 2.5$ | $0.6$ |
| Età $\le38.5$ e tipo di lavoro `A` | $0.4$ |
| Età $\le38.5$ e tipo di lavoro `B` | $0.3$ |
| Età $\le38.5$ e tipo di lavoro `C` | $0.2$ |

Il genere è disponibile tra gli attributi ma non è usato. L'albero rende quindi esplicito non solo *quali* feature entrano nelle previsioni, ma anche *in quali regioni* vengono usate. Una regola *copre* un esempio se tutte le sue condizioni sono vere per quell'esempio; la frazione di esempi di addestramento coperti costituisce il suo *supporto*.
Si possono potare anche le singole regole. Per esempio, se per il tipo di lavoro `A` si ottengono risposte vicine a $0.4$ indipendentemente dall'età, si può valutare l'eliminazione del vincolo sull'età dalla relativa regola. Semplificare una regola da sola non equivale a potare un sottoalbero, perché i test dell'albero sono condivisi da più percorsi. Dopo la semplificazione le regole possono non essere più riconducibili a un unico albero.

#### Apprendimento diretto delle regole
Nella *rule induction* si apprendono le regole direttamente dai dati. L'induzione dell'albero sceglie un test comune a tutti i percorsi che passano per il nodo, poi sviluppa i vari rami. L'induzione delle regole sviluppa invece un percorso alla volta: aggiunge condizioni a una regola finché questa è sufficientemente specifica, prima di passare alla successiva.
Per un problema binario, la procedura di *sequential covering* è:
1. Partire da una regola senza condizioni e aggiungere un test alla volta, scegliendo quelli che migliorano la separazione tra esempi positivi e negativi.
2. Potare le condizioni non necessarie e aggiungere la regola all'insieme delle regole apprese.
3. Rimuovere dagli esempi ancora da trattare quelli coperti dalla regola, sia positivi sia negativi.
4. Ripetere sugli esempi rimasti finché i positivi sono coperti o non si ottengono altre regole utili. Gli esempi a cui non si applica alcuna regola vengono classificati come negativi.

##### RIPPER
*RIPPER* (*Repeated Incremental Pruning to Produce Error Reduction*) applica la copertura sequenziale e poi ottimizza l'insieme delle regole. Gli esempi ancora da trattare vengono divisi in un *growing set*, usato per aggiungere condizioni, e un *pruning set*, usato per valutare quali condizioni togliere. Nel far crescere una regola $R$, valuta l'aggiunta di una condizione confrontando la quota di positivi coperti prima e dopo. Se $R'$ è la regola candidata, $N,N'$ sono le rispettive coperture, $N_+,N'_+$ i positivi coperti e $s$ il numero di positivi che rimangono coperti dopo l'aggiunta, il guadagno è: $$\operatorname{Gain}(R',R)=s\left[\log_2\!\left(\frac{N'_+}{N'}\right)-\log_2\!\left(\frac{N_+}{N}\right)\right]$$
Una condizione è utile se concentra i positivi tra gli esempi coperti senza perderne troppi. Dopo la crescita, RIPPER valuta la rimozione delle condizioni in ordine inverso. Sul set di potatura, se la regola copre $p$ positivi e $q$ negativi, la misura usata per confrontare le versioni della regola è: $$\operatorname{rvm}(R)=\frac{p-q}{p+q}$$
Per valutare l'intero insieme di regole si usa la *lunghezza di descrizione*: il costo di descrivere le regole più quello di descrivere gli esempi non spiegati dalle regole. RIPPER arresta l'aggiunta di regole quando la lunghezza supera di oltre 64 bit il miglior valore incontrato. Nella potatura dell'insieme, esamina le regole in ordine inverso ed elimina quelle la cui rimozione riduce la lunghezza. Nei passaggi di ottimizzazione confronta poi ogni regola con due alternative: una costruita da zero (*sostituzione*) e una ottenuta sviluppando e potando la regola esistente (*revisione*). Mantiene la soluzione con la lunghezza di descrizione minore. L'ottimizzazione dell'insieme può essere ripetuta per $k$ passaggi.

Nel caso multiclasse, RIPPER ordina le classi per frequenza crescente. Per la classe meno frequente, considera positivi gli esempi di quella classe e negativi quelli delle classi rimanenti. Apprese le sue regole, rimuove gli esempi di quella classe e ripete il procedimento per la successiva. In previsione le regole vengono provate nello stesso ordine. Se nessuna regola si applica, viene assegnata la classe più frequente.

#### Alberi multivariati
Un nodo *multivariato* può combinare più attributi nello stesso test. Con feature numeriche, un test lineare binario ha la forma: $$\mathbf w_m^\top\mathbf x+w_{m0}>0$$
Il confine $\mathbf w_m^\top\mathbf x+w_{m0}=0$ è un iperpiano che può avere orientamento arbitrario. Un test a soglia su una sola variabile è un caso particolare, in cui un solo coefficiente di $\mathbf w_m$ è diverso da zero. Gli attributi discreti possono entrare nella somma mediante variabili indicatrici $0/1$.
Se due classi sono separate da una retta obliqua, un nodo multivariato lineare può separarle con un unico test, mentre un albero univariato deve approssimare la retta con più tagli allineati agli assi. Combinando iperpiani lungo un percorso si ottengono regioni poliedriche. Per rappresentare confini curvi si può usare un test non lineare, per esempio quadratico: $$\mathbf x^\top Q_m\mathbf x+\mathbf w_m^\top\mathbf x+w_{m0}>0$$
Nodi più flessibili possono ridurre il numero di divisioni necessarie, ma rendono più complessa la ricerca dello split e meno immediata l'interpretazione. Inoltre, nei nodi più profondi arrivano meno esempi, quindi stimare un test complesso aumenta il rischio di overfitting.

### Alberi randomizzati e random forest
#### Decision stump e combinazione di modelli
Un *decision stump* è un albero con un solo nodo di decisione: applica un test e restituisce la previsione della foglia corrispondente. Può usare una soglia su una feature o una combinazione di più feature. È un esempio di *weak learner*, cioè di modello semplice che può essere combinato con altri modelli per ottenere un predittore più efficace.

| Strategia | Come si combinano i modelli |
| --- | --- |
| *Gerarchia ad albero* | I test sono concatenati: l'esito di un test determina quale test eseguire dopo. |
| *Bagging* | Si addestrano modelli separati su campioni diversi del training set e poi si aggregano le previsioni con una media o un voto. |
| *Boosting* | Si addestrano i modelli in sequenza e si usa ogni nuovo modello per correggere gli errori dei precedenti. |

Nel *bagging* (*bootstrap aggregating*) i campioni si ottengono estraendo esempi con ripetizione dal training set. Lo stesso esempio può comparire più volte in un campione e campioni diversi possono sovrapporsi. Dato che l'addestramento di ciascun modello non dipende dall'esito degli altri, può procedere in parallelo. L'aggregazione ha lo scopo di ridurre la variabilità della previsione.

#### Alberi randomizzati
Un albero decisionale può essere instabile: una piccola variazione del training set può cambiare lo split scelto in un nodo vicino alla radice e, di conseguenza, molti dei nodi successivi. Negli *alberi randomizzati* si introduce casualità nella generazione dei test candidati. Il criterio di scelta resta il guadagno di informazione: si sceglie il test migliore *tra quelli provati*, anziché esplorare tutte le combinazioni di feature e soglie.

Indichiamo con $I_m$ gli indici degli esempi che raggiungono il nodo $m$ e con $\mathbf v_i$ il vettore delle feature dell'esempio $i$. Un test è definito da una funzione $f$ scelta da un insieme di funzioni candidate $\mathcal F$ e da una soglia $\tau$. Le soglie candidate si scelgono tra il minimo e il massimo dei valori $f(\mathbf v_i)$ nel nodo. Ogni coppia $(f,\tau)$ produce due sottoinsiemi: $$I_{\mathrm{sx}}=\{i\in I_m:f(\mathbf v_i)<\tau\},\qquad I_{\mathrm{dx}}=I_m\setminus I_{\mathrm{sx}}$$
Il guadagno è l'entropia del padre meno la media pesata delle entropie dei due figli: $$\Delta H=H(I_m)-\frac{\lvert I_{\mathrm{sx}}\rvert}{\lvert I_m\rvert}H(I_{\mathrm{sx}})-\frac{\lvert I_{\mathrm{dx}}\rvert}{\lvert I_m\rvert}H(I_{\mathrm{dx}})$$
Scelta la coppia con guadagno maggiore, si ripete la stessa procedura nei figli usando soltanto gli esempi che raggiungono ciascuno di essi. La crescita si può arrestare quando il nodo è puro, contiene pochi esempi, raggiunge la profondità massima oppure nessun candidato raggiunge il guadagno minimo richiesto. Nella foglia $m$ si conserva l'*istogramma normalizzato* delle classi: $$P_m(c)=\frac{\#\{i\in I_m:y^{(i)}=c\}}{\lvert I_m\rvert}$$
Il numero di test provati per nodo controlla il grado di randomizzazione. Con una sola coppia candidata non c'è confronto tra split e la scelta è *estremamente randomizzata*. Con pochi candidati l'addestramento è più rapido, ma aumenta il rischio di scegliere un taglio poco informativo. Con molti candidati la ricerca è più lenta e può adattarsi maggiormente alle particolarità del campione.

##### Esempio: separazione di quattro classi nel piano
Consideriamo punti di quattro classi, viola, blu, rossa e verde, descritti dalle coordinate $\mathbf v=(x,y)^\top$. Una funzione candidata è $f(\mathbf v)=ax+by$; il confine dello split è la retta: $$ax+by=\tau$$
I coefficienti $a,b$ determinano l'orientamento della retta e la soglia $\tau$ ne determina la posizione. Alla radice si generano più rette casuali e si conserva quella che riduce di più l'entropia delle classi. Nei due figli si cercano nuove rette, ciascuna valutata solo sui punti della propria regione. Il primo taglio non deve separare tutte e quattro le classi: può distinguere due gruppi di colori, lasciando agli split successivi il compito di separarli ulteriormente.

![[3103 ML - 13 novembre 2026 - alberi randomizzati.png|center|400]]
*La retta rossa è lo split scelto alla radice. Le rette tratteggiate sono candidate per il figlio di sinistra.*

#### Random forest
Una *random forest* è un insieme di $T$ alberi le cui previsioni vengono aggregate. La randomizzazione fa sì che gli alberi non ripetano tutti le stesse decisioni: differenze nei campioni di addestramento e nelle feature candidate riducono la correlazione tra gli alberi. La media è più utile quando gli errori dei singoli modelli non si ripetono sistematicamente sugli stessi esempi.

Per addestrare la foresta:
1. Si associa a ogni albero $t$ un campione di addestramento $D_t$. I campioni possono essere estratti a caso oppure scelti a mano e possono sovrapporsi. Si può variare anche l'insieme delle feature candidate.
2. Si addestra ciascun albero sul proprio campione, usando la procedura ricorsiva di scelta degli split. Gli alberi possono essere costruiti in parallelo.
3. Per classificare un nuovo vettore $\mathbf v$, lo si fa passare in tutti gli alberi. Ciascun albero restituisce la distribuzione $P_t(c\mid\mathbf v)$ memorizzata nella foglia raggiunta.

Lavorare su sottoinsiemi più piccoli può ridurre la memoria e il tempo richiesti per addestrare ciascun albero.

La distribuzione finale si ottiene facendo la media delle probabilità *classe per classe*: $$\widehat P(c\mid\mathbf v)=\frac1T\sum_{t=1}^T P_t(c\mid\mathbf v),\qquad \widehat c=\operatorname*{arg\,max}_c\widehat P(c\mid\mathbf v)$$
In questo modo una foglia quasi pura e una foglia con classi quasi bilanciate non contribuiscono allo stesso modo alla scelta della classe, anche se hanno la stessa classe maggioritaria. In regressione ciascun albero fornisce una stima numerica e la foresta restituisce la media delle stime: $$\widehat y(\mathbf v)=\frac1T\sum_{t=1}^T\widehat y_t(\mathbf v)$$

#### Random ferns
Una *random fern* usa un numero fisso di test binari. Rispetto a un albero, in cui la risposta a un test determina quale test verrà eseguito dopo, in una fern si applica lo stesso insieme di test a ogni esempio. La combinazione delle risposte identifica il gruppo di appartenenza e permette di stimare una distribuzione sulle classi. Combinando più ferns si ottiene una previsione complessiva. La struttura piatta rende rapida la valutazione, per esempio nel riconoscimento di immagini.

##### Modello probabilistico delle random ferns
Per riconoscere un *keypoint* consideriamo una *patch*, cioè una piccola regione dell'immagine centrata sul punto. A ciascun keypoint di riferimento associamo una classe $c$; riconoscere il punto in una nuova immagine significa assegnare la sua patch alla classe più probabile. Per descrivere la patch scegliamo casualmente coppie di posizioni e confrontiamo le intensità dei pixel. Il test $j$ restituisce: $$f_j=\mathbf 1_{\{I(p_{j,1})<I(p_{j,2})\}}$$
Qui $I(p)$ è l'intensità alla posizione $p$ nella patch. Le coppie di posizioni vengono fissate e riusate su tutte le patch.

Indichiamo con $\mathbf f=(f_1,\ldots,f_N)$ gli esiti dei test. Per il teorema di Bayes: $$P(c\mid\mathbf f)=\frac{P(\mathbf f\mid c)P(c)}{P(\mathbf f)}$$
Scegliamo la classe che massimizza la probabilità a posteriori. Il denominatore è uguale per tutte le classi e, se le probabilità a priori $P(c)$ sono uniformi, basta massimizzare $P(\mathbf f\mid c)$. Stimare direttamente questa distribuzione richiederebbe di considerare $2^N$ configurazioni per classe.

L'approccio *Semi-Naive Bayes* divide i test in $M$ ferns di $S$ test ciascuna. In una fern $F_k$ trattiamo gli $S$ esiti come un'unica configurazione binaria, senza assumere che i test siano indipendenti. Assumiamo invece che le ferns siano indipendenti *data la classe*. Indicando con $r_k$ la configurazione osservata nella fern $k$, otteniamo: $$P(\mathbf f\mid c)\approx\prod_{k=1}^{M}P(F_k=r_k\mid c),\qquad \widehat c=\operatorname*{arg\,max}_c P(c)\prod_{k=1}^{M}P(F_k=r_k\mid c)$$
Basta così stimare una distribuzione su $2^S$ configurazioni per ogni fern e per ogni classe.

Indichiamo con $N_{k,r,c}$ il numero di patch di training di classe $c$ che producono la configurazione $r$ nella fern $k$ e con $N_c$ il numero totale di patch della classe. La stima da conteggi è $N_{k,r,c}/N_c$. Una configurazione mai osservata avrebbe probabilità zero e annullerebbe il prodotto per quella classe. Con lo *smoothing additivo* aggiungiamo $\alpha>0$ al conteggio di ciascuna delle $2^S$ configurazioni: $$\widehat P(F_k=r\mid c)=\frac{N_{k,r,c}+\alpha}{N_c+2^S\alpha}$$

#### Foreste randomizzate per raggruppare descrittori
Nel riconoscimento di immagini si può rappresentare un'immagine mediante un istogramma di *parole visive*, cioè gruppi di descrittori locali come SIFT o risposte di banchi di filtri. Invece di costruire i gruppi con *k-means*, si possono usare le foglie di una foresta: due descrittori che raggiungono la stessa foglia di un albero appartengono allo stesso gruppo per quell'albero.
Per ogni immagine si fanno passare i suoi descrittori attraverso gli alberi e, per ciascun albero, si contano quelli che arrivano in ogni foglia. Concatenando gli istogrammi delle foglie si ottiene una rappresentazione utilizzabile per confrontare o riconoscere le immagini. Qui si aggregano *conteggi di descrittori per foglia*, non le probabilità di classe usate nella previsione della foresta. I gruppi sono costruiti in modo supervisionato perché le etichette di classe guidano la scelta degli split.
