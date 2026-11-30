## 1 - 5 ottobre 2026

9 lezioni di teoria 
9 di pratica (non con Farinella ma con Leonardi) + prende presenza per eventuali punti bonus al lab

codice teams: j8rls3j

sito: https://www.dmi.unict.it/farinella/ML/

2 prove in itinere (18 Dicembre 2026, 11 Gennaio 2026)
credenziali: 
- username: studente
- pw: corsoml


## 2 - 12 ottobre 2026

###### Definizioni iniziali
**A. Samuel nel 1959** definì il machine learning come il campo di studi che permette ai computer di imparare senza essere esplicitamente programmati per risolvere un determinato problema.

Prendiamo un set di *dati* e li usiamo  per risolvere un *task*

- Di solito abbiamo: dati → programma che risolve un task → output.
- Con il machine learning abbiamo: dati → learning algorithm → modello che risolve uno specifico task. Nel caso supervisionato, durante l'apprendimento forniamo anche gli *output attesi*.

Durante la *fase di learning* il modello apprende dai dati, modificando i propri parametri. Durante la *fase di inferenza* usiamo il modello per produrre output su nuovi dati. Se conosciamo anche gli output corretti, possiamo confrontarli con le predizioni e valutare il modello: è quello che facciamo nel *testing*.

Molti problemi affrontati con il ML presentano un certo grado di *incertezza*: i dati possono essere variabili, incompleti o rumorosi e non conosciamo tutte le situazioni possibili. L'obiettivo non è solo risolvere i casi già visti, ma *generalizzare* a nuovi esempi.

**Esempi di problema**:
- riconoscere una mail spam o non spam
	- input: testo della mail
	- output: etichetta "spam" (0) o "non spam" (1); l'insieme delle etichette possibili è detto *insieme delle classi*
	- l'associazione tra numeri e classi è una convenzione, basta mantenerla coerente
- colorazione di un'immagine

**Mitchell** ha dato una definizione di machine learning basata su tre elementi:
"un computer impara dall'*esperienza E* rispetto a un *task T* e a una *misura di performance P* se le performance sul task T, misurate mediante P, migliorano con l'esperienza E"

Nel caso delle mail abbiamo:
- *T*: distinguere spam e non spam
- *E*: un insieme di mail già etichettate
- *P*: per esempio, la percentuale di classificazioni corrette

Durante il processo di apprendimento è importante poter misurare le performance, altrimenti non possiamo capire se il modello sta veramente apprendendo. Possiamo distinguere:
- $P_t$: performance sui dati di training
- $P_I$: performance su dati non visti, misurabile se abbiamo gli output corretti con cui confrontare le predizioni

Il modello è una funzione matematica parametrizzata, che indichiamo con $h_\theta$; i suoi parametri si indicano con $\theta$. Dato un input, produce una predizione:
$$\hat{y}^{(i)} = h_\theta(x^{(i)})$$
$y^{(i)}$ è l'output corretto, mentre $\hat{y}^{(i)}$ è quello *previsto* dal modello: non è detto che coincidano.

###### Dati e rappresentazione
Nel supervised learning i dati, che costituiscono l'esperienza, possiamo indicarli con:
$$D = \{(x^{(i)}, y^{(i)})\}_{i=1}^{m}$$
dove $m$ è il numero di esempi, $x^{(i)}$ è l'input dell'esempio i-esimo e $y^{(i)}$ è l'output associato.

Prima di usare un dato grezzo, come il testo di una mail, dobbiamo rappresentarlo in una forma adatta al modello. Una funzione di rappresentazione può trasformarlo in un *vettore di feature*:
$$\phi(x^{(i)}) = \overline{x^{(i)}} \in \mathbb{R}^d$$
Le rappresentazioni possono essere *costruite a mano* oppure *apprese*. Le feature devono mettere in evidenza caratteristiche utili per il task: non esiste una rappresentazione universale adatta a ogni problema.

Una volta effettuata la rappresentazione, per semplicità indichiamo direttamente con $x^{(i)}$ il vettore di feature:
$$x^{(i)} = (x^{(i)}_1, \dots, x^{(i)}_d) \in \mathbb{R}^d$$
- l'apice $(i)$ indica il campione, per esempio il numero della mail
- il pedice $j$ indica la specifica feature
- $x^{(i)}_j$ è il valore della feature j-esima nel campione i-esimo, quindi in questa rappresentazione è uno *scalare*

Le feature descrivono i dati e **non sono i parametri del modello**.

Con tutti i campioni possiamo creare una matrice, detta *design matrix*:
$$X =
\begin{pmatrix}
x^{(1)}_1 & \cdots & x^{(1)}_d \\
\vdots & \ddots & \vdots \\
x^{(m)}_1 & \cdots & x^{(m)}_d
\end{pmatrix}
\in \mathbb{R}^{m \times d}$$
- ogni **riga** rappresenta un campione
- ogni **colonna** rappresenta una feature

Per esempio, rappresentiamo ogni mail con due feature: numero di errori ortografici e numero di occorrenze di alcune parole chiave. Con 1000 mail avremo $X \in \mathbb{R}^{1000 \times 2}$, mentre le etichette saranno in un vettore separato $Y \in \{0,1\}^{1000}$.

##### Tipologie di task
Il *task* è il problema che vogliamo risolvere. Due task principali sono la **classificazione** e la **regressione**: in entrambi i casi partiamo da un input rappresentato mediante un vettore di feature, ma cambia il tipo di output che vogliamo ottenere.

###### Classificazione

Nella classificazione chiediamo al modello di stabilire **a quale categoria appartiene un input**, scegliendo tra un insieme di classi definito in anticipo.

Per esempio, vogliamo riconoscere se una mail è spam oppure no:
- *input*: il vettore di feature della mail, come il numero di errori ortografici e le occorrenze di parole chiave
- *output*: una delle due etichette possibili, "spam" o "non spam"

Durante il training forniamo al modello esempi $x^{(i)}$ insieme alle rispettive etichette corrette $y^{(i)}$. Se abbiamo *k classi*, possiamo rappresentare le etichette con:
$$y^{(i)} \in \{1, \dots, k\}$$
Il classificatore realizza quindi una funzione del tipo:
$$h_\theta : \mathbb{R}^d \to \{1, \dots, k\}$$
cioè prende un vettore di $d$ feature e restituisce la classe prevista $\hat{y}^{(i)} = h_\theta(x^{(i)})$.

Possiamo distinguere:
- *Classificazione binaria*: abbiamo due sole classi, spesso codificate con $\{0,1\}$. Nel nostro esempio manteniamo $0 =$ spam e $1 =$ non spam.
- *Classificazione multiclasse*: abbiamo più di due classi, per esempio riconoscere se un'immagine rappresenta un cane, un gatto o un cavallo.

Alcuni modelli producono una *probabilità per ciascuna classe*, invece di restituire direttamente un'etichetta. Per esempio, una mail potrebbe ricevere probabilità $0.9$ per spam e $0.1$ per non spam. Possiamo poi scegliere la classe con probabilità maggiore: l'obiettivo finale resta assegnare una categoria all'input.

###### Regressione

Nella regressione chiediamo al modello di **prevedere una quantità numerica**, non di scegliere una categoria.

Per esempio, vogliamo prevedere il prezzo di una casa:
- *input*: caratteristiche come metratura, età dell'immobile e zona
- *output*: il prezzo stimato della casa

Anche in questo caso, durante il training abbiamo esempi $x^{(i)}$ e output corretti $y^{(i)}$, ma questi ultimi sono valori numerici, per esempio i prezzi delle case osservate. Nel caso di un singolo valore da prevedere scriviamo:
$$y^{(i)} \in \mathbb{R}, \qquad h_\theta : \mathbb{R}^d \to \mathbb{R}$$
Il modello cerca di apprendere una relazione tra le feature e il valore da prevedere, così da stimarlo anche per nuovi input. Se usiamo solo la metratura, abbiamo una sola feature e quindi $d=1$; se aggiungiamo altre caratteristiche, il vettore di input avrà più componenti.

A differenza dei codici delle classi, qui le differenze tra i valori hanno un significato: prevedere un prezzo di 201.000 euro quando quello corretto è 200.000 euro è un errore più piccolo rispetto a prevedere 300.000 euro.

La distinzione dipende quindi da **cosa vogliamo prevedere**, non dall'oggetto che stiamo analizzando: per una casa, prevedere il prezzo è un task di *regressione*, mentre assegnarla a una delle categorie "economica", "media" o "di lusso" è un task di *classificazione*.

###### Feature
Le feature possono essere di due tipi principali:
- **Categoriche**: assumono valori appartenenti a un insieme finito di categorie
	- *Ordinali*: esiste un ordine significativo, per esempio bassa, media, alta
	- *Nominali* o *non ordinali*: non esiste un ordine naturale, per esempio i colori
- **Continue**: assumono valori numerici su un intervallo, per esempio altezza o temperatura

Un conteggio, come il numero di errori ortografici, è invece una quantità numerica *discreta*, anche se spesso viene trattato come una feature numerica insieme a quelle continue.

##### Tipologie di apprendimento
###### Supervised learning
Il nostro algoritmo ha a disposizione sia i dati in input $x^{(i)} \in \mathbb{R}^d$ sia gli output desiderati $y^{(i)}$. Il dataset deve quindi essere *etichettato*.

L'obiettivo è imparare la relazione tra input e output, in modo da fare predizioni anche su dati non visti. Ottenere le etichette può essere costoso, perché spesso richiede annotazioni manuali.

###### Unsupervised learning
Abbiamo a disposizione solo i dati in input, senza etichette:
$$D = \{x^{(i)}\}_{i=1}^{m}$$
Agli algoritmi chiediamo di scoprire in autonomia la struttura, i pattern e le associazioni presenti nei dati.

Un esempio è il *clustering*: raggruppiamo campioni simili senza conoscere in anticipo le loro etichette. Il clustering è un esempio di unsupervised learning, non l'unico approccio possibile.

Questi metodi li vedremo poco.

###### Reinforcement learning
Prendiamo l'esempio di un topo in un labirinto che può fare quattro tipi di movimenti: up, down, sx e dx. Il topo è l'*agente*, il labirinto è l'*ambiente*.

L'agente prova delle azioni e riceve delle ricompense (*reward*), per esempio:
- un *positive reward* se raggiunge l'uscita o il cibo
- un *negative reward* se incontra un pericolo

L'esperienza deriva dall'interazione con l'ambiente: stato attuale → azione → ricompensa → nuovo stato.

L'agente apprende per *trial and error*, sfruttando **sia le ricompense positive sia quelle negative**, non solo i casi positivi. L'obiettivo è apprendere una *policy* $\pi$, cioè una strategia per scegliere le azioni, che massimizzi la ricompensa cumulativa attesa. Conta quindi anche l'effetto delle sequenze di azioni, non solo il risultato immediato.

##### Altre definizioni
###### Misure di performance

Nei problemi di classificazione una misura di performance molto usata è l'**accuracy**, cioè la frazione di esempi classificati correttamente.

Le etichette che indicano il risultato corretto sono dette *etichette ground truth* (GT). Per calcolare l'accuracy confrontiamo:
- le etichette GT, $y^{(i)}$
- le etichette generate dal modello, $\hat{y}^{(i)}$

$$\operatorname{accuracy} = \frac{\text{numero di predizioni corrette}}{\text{numero totale di esempi}}$$
Per esempio, se il modello classifica correttamente 4 mail su 5, l'accuracy è $4/5 = 0.8$, cioè l'80%. Il *tasso di errore* è:
$$\operatorname{error\ rate} = 1 - \operatorname{accuracy}$$
Quindi, nell'esempio, è $0.2$, cioè il 20%. La formula $1-P$ **non vale per qualsiasi misura di performance**. Per altri task usiamo altre misure: nella regressione, per esempio, possiamo misurare l'errore quadratico medio (*mean squared error*), che vogliamo minimizzare.

###### Parametri e iperparametri
I modelli, oltre ai parametri $\theta$ appresi durante il training, hanno degli **iperparametri**: scelte che fissiamo al di fuori della procedura di training e che ne influenzano il comportamento. Possiamo sceglierli manualmente oppure tramite una ricerca automatica, valutandoli su dati di *validazione*.

###### Training e testing
Dividiamo il dataset in insiemi separati:
- *Training set*: usato per apprendere i parametri del modello
- *Validation set*: usato per scegliere gli iperparametri e confrontare le configurazioni
- *Test set*: usato per la valutazione finale su dati mai usati per addestrare o scegliere il modello

Il test set **non va usato per scegliere parametri o iperparametri**, altrimenti la valutazione non è più indipendente. In particolare:
$$D_{\text{train}} \cap D_{\text{test}} = \varnothing$$
La suddivisione è generalmente *casuale*. Nella classificazione possiamo usare una suddivisione *stratificata*, che mantiene approssimativamente le proporzioni delle classi nei diversi insiemi: per esempio, prendere l'80% per il training significa prendere circa l'80% dei campioni di ciascuna classe.

È importante controllare anche lo *sbilanciamento delle classi*. Se l'80% dei campioni appartiene a una classe, un modello che predice sempre quella classe ottiene già l'80% di accuracy, pur sbagliando tutti i casi dell'altra. Quindi un'accuracy alta non basta a dire che il modello funziona bene su tutte le classi.

Mantenere le proporzioni nello split non significa rendere le classi ugualmente numerose: dobbiamo distinguere tra *stratificazione* e *bilanciamento* e assicurarci che i dati di valutazione rappresentino il problema reale.




## 3 - 16 ottobre 2026

###### Ingredienti del machine learning
Per impostare un problema di machine learning abbiamo bisogno di:
- **Task**: il problema che vogliamo risolvere
- **Modello**: una funzione parametrizzata che associa un output a un input
- **Algoritmo di learning**: il metodo con cui impariamo i parametri del modello
- **Funzione di loss**: misura quanto le predizioni si discostano dai risultati attesi e guida l'apprendimento
- **Misure di valutazione**: ci permettono di misurare le performance del modello su dati di validation/test
- **Dataset**: i dati da cui imparare; nel supervised learning abbiamo coppie $(x^{(i)}, y^{(i)})$

##### I primi modelli di machine learning

Le reti neurali sono un insieme di neuroni artificiali collegati tra loro. L'idea dei primi modelli era simulare in modo semplificato il funzionamento di un neurone biologico: i *dendriti* ricevono i segnali, il *corpo cellulare* li elabora e l'*assone* trasmette il segnale ad altri neuroni.

###### Neurone di McCulloch e Pitts
Abbiamo degli input binari e una soglia $v$. Gli input possono essere *eccitatori* oppure *inibitori*, sommiamo gli input: se la somma è maggiore o uguale alla soglia, l'output è 1, altrimenti è 0.

Con $n$ input eccitatori riusciamo a costruire delle porte logiche:
- *AND*: impostiamo $v = n$, quindi tutti gli input devono valere 1
- *OR*: impostiamo $v = 1$, quindi basta che un input valga 1

Le limitazioni principali sono che gli input sono binari, hanno tutti lo stesso peso e la soglia va impostata manualmente: non abbiamo ancora una procedura automatica di training. Un singolo neurone di questo tipo non riesce a rappresentare lo XOR.
![[16 ottobre 2026-1.png]]
 
###### Percettrone di Rosenblatt
Abbiamo $n$ feature in input, ciascuna con un peso $w_j$. Attraverso una *funzione a gradino* classifichiamo gli input in due classi, infatti l'output è 0 oppure 1:
$$h_w(x) = \begin{cases}
1 & \text{se } \displaystyle\sum_{j=1}^{n} w_j x_j \ge v \\
0 & \text{altrimenti}
\end{cases}$$
![[16 ottobre 2026-2.png|center|360]]
Possiamo incorporare la soglia introducendo un *bias* $w_0 = -v$ e una feature costante $x_0 = 1$. La condizione diventa: $$w_0 + \sum_{j=1}^{n} w_j x_j \ge 0$$
Graficamente il confine che divide le due classi viene chiamato *decision boundary*. Con due feature è una retta: $$w_0 + w_1x_1 + w_2x_2 = 0$$
![[16 ottobre 2026-3.png|center|406]]
Un singolo percettrone può separare correttamente le classi solo se i dati sono *linearmente separabili*.
###### Training del percettrone
Durante il training:
- inizializziamo i pesi
- per ogni campione $x^{(i)}$ calcoliamo la predizione $\hat y^{(i)} = h_w(x^{(i)})$
- confrontiamo la predizione con l'etichetta corretta $y^{(i)}$
- se la predizione è sbagliata, aggiorniamo i pesi
La regola di aggiornamento, includendo il bias tramite $x_0^{(i)} = 1$, è:

$$w_j \leftarrow w_j + \alpha\bigl(y^{(i)} - \hat y^{(i)}\bigr)x_j^{(i)}, \qquad j = 0, \dots, n$$

$\alpha > 0$ è il *learning rate*; nella regola standard possiamo porlo uguale a 1. Se il risultato è corretto, la differenza è 0 e i pesi non cambiano. Modificando i pesi spostiamo anche la decision boundary.
###### XOR network
Lo XOR restituisce 1 se i due input binari sono diversi, 0 se sono uguali:
- $(0,0) \to 0$
- $(0,1) \to 1$
- $(1,0) \to 1$
- $(1,1) \to 0$

Non possiamo dividere queste due classi con una sola retta: il problema **non è linearmente separabile**, quindi un singolo percettrone non basta.

La soluzione è usare una *rete di percettroni*: uno **strato nascosto** trasforma gli input in una nuova rappresentazione, poi un neurone di uscita combina i risultati. Ad esempio:
- un neurone riconosce il caso $(1,0)$ con la condizione $x_1 - x_2 \ge 0.5$
- un altro riconosce il caso $(0,1)$ con la condizione $x_2 - x_1 \ge 0.5$
- il neurone finale fa l'OR delle due uscite
![[16 ottobre 2026-5.png|center|259]]
Quindi non stiamo solo trasformando un input binario in un altro: stiamo cambiando la rappresentazione dei dati in modo da rendere le classi separabili nello spazio trasformato. La regola di training del singolo percettrone non si applica direttamente a tutta una rete multistrato.

##### Regressione
A differenza della classificazione, nella regressione vogliamo predire un valore reale, o un vettore di valori reali, invece di un'etichetta di classe.

###### Tipi di regressione
Possiamo distinguere:
- *Single regression*: $h_w: \mathbb{R} \to \mathbb{R}$, un input e un output (dato il metraggio di una casa ti do il suo valore)
- *Multiple regression*: $h_w: \mathbb{R}^n \to \mathbb{R}$, più feature in input e un solo output (metraggio, numero di stanze, ecc. per predire il valore della casa)
- *Multivariate regression*: $h_w: \mathbb{R}^n \to \mathbb{R}^m$, più feature in input e più valori in output

###### Regressione lineare semplice
Nella regressione lineare semplice cerchiamo una retta che approssimi la relazione tra input e output:

$$h_w(x) = w_0 + w_1x$$

$w_0$ è l'intercetta, $w_1$ è la pendenza. Imparare significa trovare i valori di questi parametri che rendono le predizioni vicine ai valori reali: non è necessario che la retta passi esattamente per tutti i punti.

###### Regressione lineare multipla
Nella regressione lineare multipla abbiamo un peso per ciascuna feature, più il bias:
$$h_w(x) = w_0 + w_1x_1 + \dots + w_nx_n$$
Ponendo $x_0 = 1$ possiamo scrivere $$h_w(x) = \sum_{j=0}^{n} w_jx_j = w^\top x$$Rispetto al percettrone non applichiamo la funzione a gradino: l'output resta un valore continuo. Addestrare il regressore significa trovare valori adeguati per i parametri $w$.

> [!INFO] Perché usiamo $w^T x$
> Questa equivalenza deriva direttamente dalla **regola di moltiplicazione riga per colonna** dell'algebra lineare.
>
> Quando si moltiplica un vettore riga di dimensione $1 \times (n+1)$ per un vettore colonna di dimensione $(n+1) \times 1$, la regola stabilisce di:
>
> 1. Moltiplicare tra loro i primi elementi ($w_0 \cdot x_0$).
>
> 2. Moltiplicare tra loro i secondi elementi ($w_1 \cdot x_1$), i terzi, e così via fino all'ultimo ($w_n \cdot x_n$).
>
> 3. **Sommare tutti i prodotti parziali ottenuti**.
>
> Sviluppando esplicitamente il prodotto matriciale $w^\top x$:
>
> $$w^\top x = \begin{bmatrix} w_0 & w_1 & \cdots & w_n \end{bmatrix} \begin{bmatrix} x_0 \\ x_1 \\ \vdots \\ x_n \end{bmatrix}$$
>
> Applicando la regola riga per colonna:
>
> $$w^\top x = (w_0 \cdot x_0) + (w_1 \cdot x_1) + \dots + (w_n \cdot x_n)$$
> Che è esattamente quello che fa a fare la sommatoria

###### Funzione di loss
Ci concetreremo sopratutto sulla regressione lineare e lineare multipla: $$f_\Theta(x) = \theta_0 + \theta_1x \quad \text{ regressione lineare } \\ f_{\Theta}(x) = \theta_0 + \theta_1x_1 + \dots + \theta_nx_n \quad \text{ regressione lineare multipla } \\ \\ \\\text{ dove $f_{\Theta}(x)$ indica che la funzione $f$ dipende dai parametri $\theta$}$$
*Addestrare il modello sulla regressione significa trovare i valori ottimali dei parametri $\theta$ in modo da minimizzare l'errore.* 

Per misurare l'errore usiamo il *Mean Square Error* (moltiplicato per $\frac{1}{2}$ per semplificare le derivate fatte dall'algoritmo di discesa del gradiente, possiamo fare questa cosa perché stiamo semplicemente spostando la scala) con $N$ campioni nel dataset di test abbiamo:
$$J(\theta) = \frac{1}{2N}\sum_{i=1}^{N}\bigl(f_\theta(x^{(i)}) - y^{(i)}\bigr)^2$$
un ottima scelta per $\Theta$ è quella che idealmente porta ad avere $J(\theta)$ quanto più possibile vicino a 0, quindi il problema di ottimizzazione da risolvere si esprime matematicamente in questo modo:
$$ \boldsymbol{\theta}^* = \arg\min_{\boldsymbol{\theta}} J(\boldsymbol{\theta}) \\ \text{ $\boldsymbol{\theta}^*$ è l'insieme dei parametri che minimizza la funzione di errore $J(\boldsymbol{\theta})$ del modello.}$$
##### Discesa del gradiente
Per minimizzare la funzione di loss potremmo semplicemente computare tutti i possibli valori di $J(\theta)$ cercando il valore minore, questo non è un approccio fattibile in quanto $J(\theta)$ può assumere infiniti valori, quindi abbiamo bisogno di un approccio che riduca il numero di iterazioni da fare, ne esistono diversi, in questo caso vediamo un'algoritmo che si chiama *discesa del gradiente* che si basa sul seguente concetto: 

*Per una funzione differenziabile, l'opposto della sua derivata prima, indica il verso di massima decrescita della curva.* 

> [!INFO] Ricordiamo le derivate
La derivata $f'(x)$ è la pendenza della retta tangente al grafico in un punto.
>
> - **$f'(x) > 0$** $\rightarrow$ La funzione **sale** (crescente).
>
> - **$f'(x) < 0$** $\rightarrow$ La funzione **scende** (decrescente).
>
> - **$f'(x) = 0$** $\rightarrow$ Tangente orizzontale (possibile **minimo** o massimo).
> 
> Una funzione si dice differenziabile quando in un punto se esiste ed è finito il limite che tende a 0 del rapporto incrementale, se una funzione è differenziabile in un punto allora è continua in quel punto

L'algoritmo quindi fa la derivata prima di $J(\theta)$ e aggiorna il parametro $\theta$ in questo modo:
$$\theta^1 = \theta^0 - y J'(\theta^0) \text{ con y fattore moltiplicativo }$$
le iterazioni terminano quando: 
- il numero massimo di iterazioni viene raggiunto
- il valore di $J'(\theta^0)$ (la derivata di $j(\theta)$) è sotto un threshold

> [!EXAMPLE]
> Di seguito un esempio grafico:
> ![[4 - 16 ottobre 2026-1.png|center|588]]
> Come possiamo vedere facciamo la derivata e ci spostiamo sempre più a destra e abbiamo trovato che: $$\arg\min_{\boldsymbol{\theta}} J(\boldsymbol{\theta}) = \theta^3$$
> 

###### Singolo parametro
Sostanzialmente fino ad adesso abbiamo visto il caso in cui la nostra *regressione dipende da un singolo parametro* (regressione lineare), questa cosa non è sempre vera anzì la maggior parte delle volte avremo diversi parametri, per adesso riassumiamo gli step della "discesa del gradiente" nel caso di un solo parametro $\theta$:
- Scegliamo un valore casuale per $\theta_{0}$
- Facciamo la prima derivata della funzione $J$ nel punto $\theta_{0}$
- Aggiorniamo la posizione di $\theta$ usando la formula: $\theta^1 = \theta^0 - y J'(\theta^0)$
- Ripetiamo $n$ volte

###### Multiparametro
Questo algoritmo può essere generalizzato anche nel caso in cui la *regressione dipende da più parametri* (regressione lineare multipla) in questo caso però quello che ci indica quello che ci indica la massima discesa della curva sarà il *gradiente*.

> [!INFO] Che cosa è il gradiente
> Il gradiente è la generalizzazione della derivata per funzioni a più variabili. È un vettore che raccoglie contemporaneamente la pendenza (derivata) della funzione lungo ogni singola dimensione.
> Per una funzione $J(\boldsymbol{\theta})$ dipendente da $n$ parametri $\boldsymbol{\theta} = (\theta_1, \theta_2, \dots, \theta_n)$, il gradiente si indica con il simbolo nabla ($\nabla$):
> 
> $$\nabla J(\boldsymbol{\theta}) = \begin{bmatrix} \frac{\partial J}{\partial \theta_1} \\ \frac{\partial J}{\partial \theta_2} \\ \vdots \\ \frac{\partial J}{\partial \theta_n} \end{bmatrix}$$
> 
> Ogni derivata parziale $\frac{\partial J}{\partial \theta_i}$ calcola la variazione dell'errore muovendo **solo** il parametro $\theta_i$ e tenendo fissi gli altri.
> - $\nabla J(\boldsymbol{\theta})$ (Gradiente): punta nella direzione di *massima crescita*.
> - $-\nabla J(\boldsymbol{\theta})$ (Gradiente opposto): punta nella direzione di *massima decrescita*.

sostanzialmente il concetto resta lo stesso ma viene applicato ad ogni parametro, di seguito si cerca di riassumere gli step fatti da questo algoritmo nel caso di più parametri:
- Scegli valori casuali per il vettore dei parametri: $\boldsymbol{\theta} = (\theta_0, \theta_1, \dots, \theta_n)$
- Per ciascun parametro $\theta_i$ (con $i = 0, 1, \dots, n$):
    - Calcola la derivata parziale nel punto corrente $\boldsymbol{\theta}$: $\frac{\partial J(\boldsymbol{\theta})}{\partial \theta_i}$
    - Aggiorna il parametro applicando la regola: $\theta_i \leftarrow \theta_i - \gamma \cdot \frac{\partial J(\boldsymbol{\theta})}{\partial \theta_i}$
- Ripeti il punto 2 finché non viene soddisfatto un criterio di terminazione
![[4 - 16 ottobre 2026-2.png|center|307]]
###### Learning rate
Il *learning rate* ($\alpha$ o $\gamma$) è un iperparametro che controlla l'ampiezza del passo:
- se è troppo piccolo, l'apprendimento è lento
- se è troppo grande, possiamo oltrepassare il minimo, oscillare o divergere

###### Feature scaling
Se le feature hanno scale molto diverse, la discesa del gradiente può essere lenta. Per questo le portiamo su scale simili, ad esempio con:
- *Standardizzazione (z-score)*: $x_j \leftarrow \frac{x_j - \mu_j}{\sigma_j}$
- *Min-max*: $x_j \leftarrow \frac{x_j - x_j^{\min}}{x_j^{\max} - x_j^{\min}}$





## 4 - 23 ottobre 2026

### Regressione polinomiale
#### Trasformazione delle feature
Con una sola feature, la regressione lineare descrive la relazione tra input e risposta mediante una retta. Se la risposta varia in modo curvo, una retta può non essere sufficiente. La *regressione polinomiale* permette di modellare questa relazione senza cambiare la struttura del regressore: al posto delle sole feature originali, usiamo anche loro potenze e prodotti.

Indichiamo con $\phi$ la trasformazione delle feature. Con una sola feature, una trasformazione di secondo grado è: $$\phi(x_1)=(x_1,x_1^2)$$
Il regressore applicato alle feature trasformate dà quindi: $$f_{\boldsymbol\theta}(x_1)=\theta_0+\theta_1x_1+\theta_2x_1^2$$
La previsione non è più lineare rispetto a $x_1$, ma rimane *lineare rispetto ai coefficienti*: ciascun parametro moltiplica una feature il cui valore è già determinato dall'input.

Con due feature possiamo includere, oltre ai quadrati, anche il termine misto $x_1x_2$. La trasformazione porta da due a cinque feature: $$\phi(\mathbf x)=(x_1,x_2,x_1^2,x_2^2,x_1x_2)$$
Il modello risultante è: $$f_{\boldsymbol\theta}(\mathbf x)=\theta_0+\theta_1x_1+\theta_2x_2+\theta_3x_1^2+\theta_4x_2^2+\theta_5x_1x_2$$
In generale, se la trasformazione produce $D$ feature, indichiamo con $\widetilde{\mathbf x}=(1,\phi_1(\mathbf x),\ldots,\phi_D(\mathbf x))^\top$ il vettore trasformato con la componente costante per l'intercetta. La previsione mantiene la forma del prodotto scalare: $$f_{\boldsymbol\theta}(\mathbf x)=\boldsymbol\theta^\top\widetilde{\mathbf x}$$

#### Underfitting e overfitting
Aumentare il grado del polinomio permette al modello di rappresentare andamenti più complessi. La scelta del grado incide quindi sulle prestazioni sia in addestramento sia su dati non usati per stimare i coefficienti.

| Situazione | Prestazioni in training e validation | Interpretazione |
| --- | --- | --- |
| *Underfitting* | L'errore è alto già sul training set e rimane alto sul validation set. | Il modello non è abbastanza flessibile per descrivere l'andamento dei dati. |
| *Overfitting* | L'errore è basso sul training set, ma più alto sul validation set. | Il modello si adatta anche a particolarità dei dati di addestramento che non si ripresentano su dati nuovi. |

#### Regolarizzazione $L_2$
Quando il modello è troppo flessibile, minimizzare soltanto l'errore di addestramento può favorire coefficienti grandi e un adattamento eccessivo. La *regolarizzazione $L_2$* aggiunge al costo una penalità proporzionale alla somma dei quadrati dei coefficienti. Su $m$ esempi di addestramento il costo diventa: $$J_\lambda(\boldsymbol\theta)=\frac{1}{2m}\sum_{i=1}^{m}\left(f_{\boldsymbol\theta}(\mathbf x^{(i)})-y^{(i)}\right)^2+\frac{\lambda}{2m}\sum_{j=1}^{D}\theta_j^2$$
Il primo termine misura l'adattamento ai dati; il secondo rende costoso usare coefficienti di grande valore assoluto. L'intercetta $\theta_0$ non viene penalizzata. Se una feature riduce poco l'errore ma richiede un peso grande, il beneficio sul primo termine può non compensare l'aumento del secondo. La minimizzazione tende così a ridurre il contributo di quella feature, senza doverla rimuovere dal modello.

Il parametro $\lambda$ controlla l'intensità della penalizzazione:
- Se $\lambda=0$, si minimizza soltanto l'errore quadratico.
- Aumentando $\lambda$, si favoriscono coefficienti più piccoli. La regolarizzazione $L_2$ li spinge verso zero senza imporre che siano esattamente nulli.
- Se $\lambda$ è troppo grande, la penalizzazione può prevalere sull'adattamento e produrre *underfitting*.

#### Discesa del gradiente per il regressore polinomiale
La trasformazione modifica i valori delle feature, ma non il modo in cui entrano i parametri. Posto $\hat y^{(i)}=f_{\boldsymbol\theta}(\mathbf x^{(i)})$, la derivata della previsione rispetto a $\theta_j$ è $\widetilde x_j^{(i)}$. Perciò la derivata del termine quadratico è la media degli scarti $\hat y^{(i)}-y^{(i)}$ pesati per la feature corrispondente. Per $j\geq 1$ si aggiunge la derivata della penalità: $$\frac{\partial J_\lambda}{\partial\theta_j}=\frac{1}{m}\sum_{i=1}^{m}\bigl(\hat y^{(i)}-y^{(i)}\bigr)\widetilde x_j^{(i)}+\frac{\lambda}{m}\theta_j,\qquad j=1,\ldots,D$$
Per l'intercetta rimane soltanto la media degli scarti, perché $\widetilde x_0^{(i)}=1$ e $\theta_0$ non compare nella penalità: $$\frac{\partial J_\lambda}{\partial\theta_0}=\frac{1}{m}\sum_{i=1}^{m}\bigl(\hat y^{(i)}-y^{(i)}\bigr)$$
L'aggiornamento resta quello della *discesa del gradiente*, con passo $\alpha>0$: $$\theta_j^{\mathrm{new}}=\theta_j^{\mathrm{old}}-\alpha\frac{\partial J_\lambda}{\partial\theta_j}\bigl(\boldsymbol\theta^{\mathrm{old}}\bigr)$$
Per $j\geq 1$, il solo contributo della penalità all'aggiornamento è $-\alpha\lambda\theta_j^{\mathrm{old}}/m$: ha segno opposto al coefficiente e lo spinge verso zero.

### Valutazione della regressione
Per valutare la capacità predittiva del modello, calcoliamo gli errori sul *test set*, separato dai dati usati per l'addestramento e la validazione. Indichiamo con $n$ il numero di esempi di test e con $r_i=y^{(i)}-\hat y^{(i)}$ il residuo dell'esempio $i$.

#### MSE, RMSE e MAE
Le tre metriche riassumono gli errori in modi diversi:

| Metrica | Formula | Significato |
| --- | --- | --- |
| *Mean Squared Error* (MSE) | $\displaystyle \frac{1}{n}\sum_{i=1}^{n}r_i^2$ | Media degli errori al quadrato. Gli errori grandi incidono più che proporzionalmente e il risultato è espresso in unità al quadrato. |
| *Root Mean Squared Error* (RMSE) | $\displaystyle \sqrt{\frac{1}{n}\sum_{i=1}^{n}r_i^2}$ | Radice dell'MSE. Mantiene il peso dato agli errori grandi, ma riporta il risultato nelle stesse unità della risposta. |
| *Mean Absolute Error* (MAE) | $\displaystyle \frac{1}{n}\sum_{i=1}^{n}\lvert r_i\rvert$ | Media degli errori in valore assoluto. Ogni errore contribuisce in proporzione alla sua entità e il risultato è nelle stesse unità della risposta. |

L'RMSE non misura la dispersione dei residui attorno alla loro media: la radice si applica  alla media dei quadrati degli scarti tra valori osservati e previsti.

#### Curva REC
Una metrica aggregata riassume l'errore in un solo numero. La *curva REC* (*Regression Error Characteristic*) mostra invece quale frazione di previsioni rispetta una tolleranza $\varepsilon$.

La costruzione avviene in tre passaggi:
1. Calcoliamo gli errori assoluti $e_i=\lvert y^{(i)}-\hat y^{(i)}\rvert$ e li ordiniamo in senso crescente.
2. Per ogni tolleranza $\varepsilon\geq 0$, calcoliamo la frazione di esempi con errore non superiore alla soglia: $$F_n(\varepsilon)=\frac{\#\{i:e_i\leq\varepsilon\}}{n}$$
3. Rappresentiamo $\varepsilon$ sull'asse orizzontale e $F_n(\varepsilon)$ su quello verticale.

![[4 - 23 ottobre 2026-1.png|center|309]]

La REC è quindi la *funzione di distribuzione cumulativa empirica degli errori assoluti*. A parità di tolleranza, un valore più alto indica che più previsioni rispettano il margine d'errore. Una curva che cresce più rapidamente si avvicina a $1$ già per tolleranze piccole. Sullo stesso intervallo di tolleranze: 
- un'area sotto la curva (AUC - Area Under Curve) maggiore indica in genere prestazioni migliori.
- un'area sopra la curva (Area Over Curve) maggiore indica errori più elevati.

In pratica mi indica la percentuale di predizioni (asse y) che hanno un valore di errore minore della soglia (asse x)
 
### Classificazione
Nella regressione il target è un valore numerico; nella *classificazione* è un'etichetta tra un insieme di classi prestabilite. Ogni esempio di addestramento è una coppia $(\mathbf x^{(i)},y^{(i)})$, in cui $\mathbf x^{(i)}\in\mathbb R^d$ contiene le feature e $y^{(i)}$ indica la classe osservata.

- Nella *classificazione binaria* ci sono due classi, codificate con $y\in\{0,1\}$. Per esempio, un'e-mail può essere classificata come spam ($1$) o non spam ($0$).
- Nella *classificazione multiclasse* ci sono $K$ classi, codificate con $y\in\{0,\ldots,K-1\}$. Un modello probabilistico può restituire un vettore con una probabilità per ciascuna classe, da cui si ricava l'etichetta predetta.

Per costruire un classificatore definiamo un *modello parametrico*, una *funzione di costo* che misura la qualità delle previsioni, un *algoritmo di apprendimento* che stima i parametri e un criterio per valutare le prestazioni su dati non usati per l'addestramento. La classificazione binaria è anche alla base degli approcci *one-vs-all* e *one-vs-one*, nei quali un problema multiclasse viene scomposto in più problemi binari e le loro previsioni vengono combinate.

### Regressione logistica
#### Limiti della regressione lineare per la classificazione binaria
Consideriamo un problema in cui vogliamo distinguere lesioni maligne ($y=1$) e non maligne ($y=0$) a partire dalla loro dimensione. Un primo tentativo consiste nello stimare una retta sui dati con target $0$ e $1$, quindi assegnare la classe $1$ quando il valore previsto è almeno $0{,}5$ e la classe $0$ altrimenti.

La soglia produce una decisione binaria, ma non risolve due problemi del modello. Innanzitutto, aggiungere un esempio lontano dagli altri può modificare la retta e spostare il punto in cui attraversa la soglia, cambiando così l'etichetta assegnata ad altri esempi. Inoltre, l'uscita della retta può essere minore di $0$ o maggiore di $1$ e quindi non può essere interpretata come probabilità.

#### Funzione sigmoide e probabilità condizionata
La *regressione logistica* conserva un punteggio lineare, ma lo trasforma prima di interpretarlo come probabilità. Aggiungendo la componente $x_0=1$ al vettore delle feature, scriviamo il punteggio come: $$z=\boldsymbol\theta^\top\widetilde{\mathbf x}=\theta_0+\theta_1x_1+\cdots+\theta_dx_d$$
Al punteggio applichiamo la *funzione sigmoide*, o *funzione logistica*: $$h_{\boldsymbol\theta}(\mathbf x)=\sigma(z),\qquad \sigma(z)=\frac{1}{1+e^{-z}}$$
La sigmoide è crescente e differenziabile. Per ogni $z$ finito restituisce un valore strettamente compreso tra $0$ e $1$ e soddisfa: $$\lim_{z\to-\infty}\sigma(z)=0,\qquad \sigma(0)=\frac12,\qquad \lim_{z\to+\infty}\sigma(z)=1$$
La sua derivata si esprime in funzione dell'uscita stessa, proprietà utile nell'addestramento: $$\sigma'(z)=\frac{e^{-z}}{(1+e^{-z})^2}=\sigma(z)\bigl(1-\sigma(z)\bigr)$$
Interpretiamo l'uscita come la probabilità stimata della classe $1$. Poiché le classi sono due, la probabilità della classe $0$ è il complemento: $$P_{\boldsymbol\theta}(Y=1\mid\mathbf x)=h_{\boldsymbol\theta}(\mathbf x),\qquad P_{\boldsymbol\theta}(Y=0\mid\mathbf x)=1-h_{\boldsymbol\theta}(\mathbf x)=\sigma(-z)$$
Per esempio, se $h_{\boldsymbol\theta}(\mathbf x)=0{,}7$, il modello assegna all'input una probabilità del $70\%$ per la classe $1$ e del $30\%$ per la classe $0$.

#### Frontiera di decisione lineare
Per passare dalle probabilità all'etichetta, assegniamo la classe $1$ quando $h_{\boldsymbol\theta}(\mathbf x)\geq 0{,}5$ e la classe $0$ altrimenti. Poiché la sigmoide è crescente e $\sigma(0)=0{,}5$, confrontare la probabilità con $0{,}5$ equivale a confrontare il punteggio con zero: $$h_{\boldsymbol\theta}(\mathbf x)\geq 0{,}5\iff\boldsymbol\theta^\top\widetilde{\mathbf x}\geq 0$$
La *frontiera di decisione* (*decision boundary*) è l'insieme dei punti in cui le due classi hanno la stessa probabilità: $$h_{\boldsymbol\theta}(\mathbf x)=0{,}5\iff\theta_0+\theta_1x_1+\cdots+\theta_dx_d=0$$
La probabilità non è lineare rispetto alle feature, ma la frontiera lo è: con due feature è una retta, con più feature è un iperpiano. Per esempio, con $\boldsymbol\theta=(-3,1,1)^\top$ la frontiera è $x_1+x_2=3$. Si predice la classe $1$ se $x_1+x_2\geq 3$ e la classe $0$ se $x_1+x_2<3$.

Questa equivalenza distingue il costo dell'*addestramento* da quello della *predizione*. Una volta stimati i coefficienti, per classificare un nuovo input basta conservarli, calcolare il prodotto scalare e verificarne il segno. Non occorre conservare il training set né calcolare la sigmoide, a meno che non serva anche la probabilità stimata.

#### Frontiera di decisione non lineare
Quando le classi non sono separabili da una retta nello spazio originale, possiamo usare la stessa trasformazione polinomiale introdotta per la regressione. Il punteggio rimane una combinazione lineare delle feature trasformate, ma la condizione $z=0$ può descrivere una curva nelle coordinate originali.

Per esempio, includendo $x_1^2$ e $x_2^2$ possiamo ottenere il modello: $$h_{\boldsymbol\theta}(\mathbf x)=\sigma(-1+x_1^2+x_2^2)$$
La frontiera è la circonferenza $x_1^2+x_2^2=1$. All'interno il punteggio è negativo e si predice la classe $0$; all'esterno è positivo e si predice la classe $1$. Sulla circonferenza, entrambe le probabilità valgono $0{,}5$.

### Funzione di costo della regressione logistica
#### Loss di un singolo esempio
Per stimare i coefficienti dobbiamo misurare quanto la probabilità prevista è coerente con l'etichetta osservata. Vogliamo un costo basso quando il modello assegna una probabilità alta alla classe corretta e un costo alto quando le assegna una probabilità vicina a zero. Posto $p=h_{\boldsymbol\theta}(\mathbf x)$, usiamo il logaritmo negativo della probabilità attribuita alla classe osservata: $$\ell(p,y)=\begin{cases}-\ln p & \text{se }y=1,\\ -\ln(1-p) & \text{se }y=0.\end{cases}$$
- Se $y=1$, il costo tende a $0$ per $p\to 1$ e cresce senza limite per $p\to 0$.
- Se $y=0$, il costo tende a $0$ per $p\to 0$ e cresce senza limite per $p\to 1$.

È la *probabilità prevista* a essere limitata tra $0$ e $1$, non la loss. Poiché $y$ è binaria, possiamo raccogliere i due casi in un'unica espressione: $$\ell(p,y)=-y\ln p-(1-y)\ln(1-p)$$
Se $y=1$ rimane solo il primo termine; se $y=0$ rimane solo il secondo.

#### Costo sul training set
Indicando con $p_i=h_{\boldsymbol\theta}(\mathbf x^{(i)})$ la probabilità stimata per l'esempio $i$, la *binary cross-entropy* è la media delle loss sul training set: $$J(\boldsymbol\theta)=-\frac{1}{m}\sum_{i=1}^{m}\left[y^{(i)}\ln p_i+(1-y^{(i)})\ln(1-p_i)\right]$$
L'obiettivo dell'addestramento è minimizzare $J$ rispetto ai coefficienti. Applicare l'errore quadratico all'uscita della sigmoide non conserva in generale la convessità del costo della regressione lineare. Con la *binary cross-entropy* e un punteggio lineare nei parametri, invece, $J$ è differenziabile e convessa rispetto a $\boldsymbol\theta$.

#### Entropia e interpretazione della cross-entropy
L'*entropia* misura l'incertezza associata alla distribuzione di una variabile discreta. Se $P=(P_0,\ldots,P_{K-1})$ è una distribuzione su $K$ classi, l'entropia in bit è: $$H(P)=-\sum_{k=0}^{K-1}P_k\log_2 P_k$$
Un termine con $P_k=0$ contribuisce zero, per il limite $\lim_{t\to0^+}t\log_2 t=0$. L'entropia è minima quando tutta la probabilità è concentrata su una sola classe ed è massima quando le classi sono equiprobabili. Nel caso binario:

| Distribuzione $P$ | Entropia |
| --- | --- |
| $(1,0)$ oppure $(0,1)$ | $0$ bit |
| $(0{,}75,\ 0{,}25)$ | $-0{,}75\log_2(0{,}75)-0{,}25\log_2(0{,}25)\approx 0{,}811$ bit |
| $(0{,}5,\ 0{,}5)$ | $1$ bit |

La *cross-entropy* usa due distribuzioni sulle stesse classi: quella di riferimento $P$ stabilisce il peso di ogni termine, mentre quella prevista $Q$ fornisce la probabilità di cui prendiamo il logaritmo. Usando il logaritmo naturale, come nella funzione di costo, otteniamo: $$H(P,Q)=-\sum_{k=0}^{K-1}P_k\ln Q_k$$
Per un singolo esempio binario, la distribuzione di riferimento assegna probabilità $1$ all'etichetta osservata e $0$ all'altra. Nell'ordine delle classi $(0,1)$, le due distribuzioni sono: $$P=(1-y,\ y),\qquad Q=(1-p,\ p)$$
Sostituendole nella definizione si ritrova la loss binaria: $$H(P,Q)=-(1-y)\ln(1-p)-y\ln p=\ell(p,y)$$
La cross-entropy confronta quindi, per ciascun esempio, la distribuzione delle *etichette osservate* con quella *predetta dal modello*, non la probabilità della classe $0$ con quella della classe $1$. Minimizzare la media di questi costi significa favorire i coefficienti che assegnano probabilità alte alle classi corrette.

#### Gradiente e aggiornamento dei coefficienti
Per calcolare il gradiente, partiamo dalla loss di un singolo esempio. Derivando rispetto alla probabilità $p$ otteniamo: $$\frac{\partial\ell}{\partial p}=-\frac{y}{p}+\frac{1-y}{1-p}=\frac{p-y}{p(1-p)}$$
Poiché $p=\sigma(z)$, la derivata rispetto a $z$ si ottiene moltiplicando per $\sigma'(z)=p(1-p)$. Il denominatore si semplifica: $$\frac{\partial\ell}{\partial z}=\frac{\partial\ell}{\partial p}\,\sigma'(z)=p-y$$
Infine, $z=\boldsymbol\theta^\top\widetilde{\mathbf x}$ implica $\partial z/\partial\theta_j=\widetilde x_j$. Applicando la regola della catena e facendo la media sugli esempi si ottiene: $$\frac{\partial J}{\partial\theta_j}=\frac{1}{m}\sum_{i=1}^{m}\left(h_{\boldsymbol\theta}(\mathbf x^{(i)})-y^{(i)}\right)\widetilde x_j^{(i)},\qquad j=0,\ldots,d$$
La derivata ha la stessa struttura di quella della regressione lineare: somma gli scarti tra previsioni e target, pesati per la feature corrispondente. Qui, però, la previsione che entra nello scarto è la probabilità ottenuta *dopo* la sigmoide.

La procedura di addestramento rimane la discesa del gradiente:
1. Inizializziamo il vettore dei coefficienti.
2. Calcoliamo le probabilità previste sul training set e le derivate parziali usando i coefficienti correnti.
3. Aggiorniamo simultaneamente tutti i coefficienti: $$\theta_j^{\mathrm{new}}=\theta_j^{\mathrm{old}}-\alpha\frac{\partial J}{\partial\theta_j}\bigl(\boldsymbol\theta^{\mathrm{old}}\bigr)$$
4. Ripetiamo il calcolo e l'aggiornamento fino al criterio di arresto.

#### Regolarizzazione del classificatore
Anche nella classificazione, le feature polinomiali possono rendere la frontiera troppo flessibile e causare *overfitting*. Come nella regressione, possiamo penalizzare i pesi grandi aggiungendo alla cross-entropy il termine $L_2$. Con $D$ feature dopo la trasformazione, il costo diventa: $$J_\lambda(\boldsymbol\theta)=J(\boldsymbol\theta)+\frac{\lambda}{2m}\sum_{j=1}^{D}\theta_j^2$$
Nella discesa del gradiente questo aggiunge $\lambda\theta_j/m$ alla derivata per ogni $j\geq 1$, mentre l'aggiornamento dell'intercetta rimane invariato. L'effetto è contenere il contributo delle feature che rendono la frontiera più complessa senza migliorare abbastanza la capacità di classificare nuovi esempi.



## 5 - 26 ottobre 2026

### Classificazione binaria e regione di rifiuto
Un classificatore binario può restituire la probabilità stimata che un’osservazione $\mathbf x$ appartenga alla classe positiva: $$p(\mathbf x)=h_{\boldsymbol\theta}(\mathbf x)=\sigma(\boldsymbol\theta^\top\mathbf x),\qquad \sigma(z)=\frac{1}{1+e^{-z}}$$
La probabilità stimata per la classe negativa è $1-p(\mathbf x)$. Per passare dalla probabilità all’etichetta fissiamo una *soglia di decisione*: con soglia $0.5$ assegniamo la classe $1$ se $p(\mathbf x)\geq 0.5$ e la classe $0$ altrimenti.
Questa regola assegna sempre un’etichetta, anche quando le due probabilità sono quasi uguali. Se vogliamo classificare soltanto quando una delle due classi è abbastanza probabile, fissiamo una soglia di confidenza $\tau>0.5$ e introduciamo una *regione di rifiuto*: $$\widehat y=\begin{cases}1 & \text{se } p(\mathbf x)\geq\tau,\\0 & \text{se } 1-p(\mathbf x)\geq\tau,\\\text{nessuna classificazione} & \text{se } 1-\tau<p(\mathbf x)<\tau.\end{cases}$$
La regione di rifiuto è quindi l’insieme degli input per i quali *nessuna delle due probabilità raggiunge la soglia di confidenza*. Non è una terza classe: è una decisione di non assegnare l’osservazione a nessuna delle due.
### Classificazione multiclasse con classificatori binari
In un problema multiclasse ogni osservazione appartiene a una tra $K$ classi. Possiamo affrontare il problema scomponendolo in più classificazioni binarie. Le strategie *One vs All* e *One vs One* differiscono per il modo in cui costruiscono questi problemi e combinano le risposte.
#### One vs All
Nel metodo *One vs All*, o *One vs Rest*, addestriamo un classificatore binario per ciascuna classe. Per addestrare il classificatore della classe $c$, usiamo tutti gli esempi di training e assegniamo l’etichetta $1$ agli esempi di $c$ e $0$ a tutti gli altri. Il classificatore stima quindi: $$h_c(\mathbf x)\approx P(Y=c\mid \mathbf x),\qquad c=1,\ldots,K$$
Con tre classi $A$, $B$ e $C$ otteniamo tre problemi binari:
- $A$ contro $\{B,C\}$.
- $B$ contro $\{A,C\}$.
- $C$ contro $\{A,B\}$.
Su una nuova osservazione calcoliamo tutte le uscite e, se dobbiamo assegnare un’etichetta, scegliamo *la classe corrispondente al valore più alto*: $$\widehat c=\operatorname*{arg\,max}_{c=1,\ldots,K}h_c(\mathbf x^{\mathrm{new}})$$
Per esempio, se le uscite per $A$, $B$ e $C$ sono rispettivamente $0.1$, $0.7$ e $0.8$, assegniamo l’osservazione a $C$. I tre modelli sono però addestrati separatamente: le loro uscite non sono vincolate a sommare a $1$. Nell’esempio la somma vale $1.6$, quindi le uscite non formano una distribuzione di probabilità sulle tre classi.
Può anche accadere che tutte le uscite siano inferiori a $0.5$. Se il massimo è $0.4$ per $A$, la regola dell’$\arg\max$ sceglie $A$, benché il classificatore di $A$ ritenga più probabile l’insieme delle altre classi. Il massimo individua la classe con l’uscita più alta, ma non garantisce che l’uscita sia abbastanza alta per prendere una decisione. Anche uscite uguali o molto vicine rendono la scelta incerta. Le zone segnate con `?` corrispondono a regioni in cui le decisioni binarie non individuano direttamente una classe.
![[7 - 26 ottobre 2026-1.png|200]]
#### One vs One
Nel metodo *One vs One* addestriamo un classificatore per ogni coppia di classi. Durante l’addestramento di una coppia usiamo soltanto gli esempi appartenenti a quelle due classi. Il numero di classificatori coincide con il numero di coppie distinte: $$\binom K2=\frac{K(K-1)}2$$
In predizione, ciascun classificatore vota per una delle due classi che distingue. Assegniamo l’osservazione alla classe con più voti. Per esempio:
- $A$ contro $B$: un voto per $A$.
- $B$ contro $C$: un voto per $C$.
- $A$ contro $C$: un voto per $A$.
La classe $A$ ottiene due voti, $C$ ne ottiene uno e $B$ nessuno. La previsione è quindi $A$.

| Metodo     | Numero di classificatori | Dati usati da ciascun classificatore                             | Regola di decisione     |
| ---------- | ------------------------ | ---------------------------------------------------------------- | ----------------------- |
| One vs All | $K$                      | Tutti gli esempi, rietichettati come classe di interesse o resto | Uscita più alta         |
| One vs One | $K(K-1)/2$               | Soltanto gli esempi delle due classi della coppia                | Numero di voti più alto |

Nel *One vs One* ogni confronto termina con un voto per una delle due classi: non si presenta quindi la situazione del *One vs All* in cui tutti i classificatori rispondono «resto». Il numero di modelli da addestrare, però, cresce quadraticamente con $K$.
### Regressione softmax
Con il *softmax* passiamo da classificatori binari indipendenti a un unico modello che produce una distribuzione di probabilità sulle $K$ classi. Come nella regressione logistica, partiamo da combinazioni lineari delle feature. In questo caso calcoliamo un punteggio, detto *logit*, per ciascuna classe: $$z_c=\boldsymbol\theta_c^\top\mathbf x,\qquad c=1,\ldots,K$$
Includiamo l’intercetta ponendo $x_0=1$, così che $\theta_{c,0}$ sia l’intercetta della classe $c$. Ogni classe ha quindi il proprio vettore di parametri. Trasformiamo i punteggi in probabilità applicando l’esponenziale e dividendo per la somma degli esponenziali di *tutti* i punteggi: $$p_c(\mathbf x)=P_{\Theta}(Y=c\mid\mathbf x)=\frac{e^{z_c}}{\sum_{k=1}^K e^{z_k}},\qquad \sum_{c=1}^K p_c(\mathbf x)=1$$
Il denominatore è comune a tutte le classi. Di conseguenza, aumentare un logit aumenta la probabilità della classe corrispondente e riduce quelle delle altre. Per trovare l’etichetta basta confrontare i logit: l’esponenziale è crescente e la normalizzazione non cambia l’ordine delle uscite. La regola di decisione è quindi: $$\widehat c=\operatorname*{arg\,max}_{c}p_c(\mathbf x)=\operatorname*{arg\,max}_{c}z_c$$
#### Entropia incrociata e stima dei parametri
Per confrontare le probabilità previste con la classe osservata, codifichiamo l’etichetta $y^{(i)}$ con un vettore *one-hot*. La componente $c$ vale $y_c^{(i)}=\mathbf 1\{y^{(i)}=c\}$: vale $1$ soltanto nella posizione della classe osservata. La loss del singolo esempio è l’*entropia incrociata*: $$L_i=-\sum_{c=1}^K y_c^{(i)}\log p_c(\mathbf x^{(i)})=-\log p_{y^{(i)}}(\mathbf x^{(i)})$$
Nella somma resta soltanto il termine della classe corretta. Se il modello assegna a quella classe una probabilità vicina a $1$, la loss è piccola; se le assegna una probabilità vicina a $0$, la loss cresce.
Per esempio, con due feature e tre classi possiamo calcolare i logit raccogliendo i vettori dei parametri nelle righe di una matrice: $$\begin{pmatrix}z_1\\z_2\\z_3\end{pmatrix}=\begin{pmatrix}-1&1&0\\1&0.5&1\\2&1&1.5\end{pmatrix}\begin{pmatrix}1\\0.2\\0.1\end{pmatrix}=\begin{pmatrix}-0.8\\1.2\\2.35\end{pmatrix}$$
Gli esponenziali valgono circa $0.45$, $3.32$ e $10.49$. Dividendo ciascun valore per la somma otteniamo probabilità di circa $0.03$, $0.23$ e $0.74$. Il modello predice la terza classe. Se la classe osservata è la prima, il vettore one-hot è $(1,0,0)$: la loss usa la probabilità assegnata alla *prima* classe, non quella assegnata alla classe predetta. Il flusso *feature → logit → probabilità* è quello di una semplice rete neurale senza strati nascosti.
Su $m$ esempi minimizziamo la loss media. Per limitare l’overfitting possiamo aggiungere una penalità quadratica sui pesi, escludendo le intercette: $$J(\Theta)=-\frac1m\sum_{i=1}^m\sum_{c=1}^K y_c^{(i)}\log p_c(\mathbf x^{(i)})+\frac{\lambda}{2m}\sum_{c=1}^K\sum_{j=1}^d\theta_{c,j}^2$$
Per ottenere la derivata, scriviamo la loss del singolo esempio come differenza fra il logaritmo del normalizzatore e il logit della classe corretta: $$L_i=\log\left(\sum_{k=1}^K e^{z_k^{(i)}}\right)-z_{y^{(i)}}^{(i)}$$
Derivando rispetto a $z_c^{(i)}$, il primo termine restituisce $p_c(\mathbf x^{(i)})$, mentre il secondo restituisce $-y_c^{(i)}$. Poiché $\partial z_c^{(i)}/\partial\theta_{c,j}=x_j^{(i)}$, otteniamo: $$\frac{\partial J}{\partial\theta_{c,j}}=\frac1m\sum_{i=1}^m\bigl(p_c(\mathbf x^{(i)})-y_c^{(i)}\bigr)x_j^{(i)}+\begin{cases}0 & j=0,\\\dfrac{\lambda}{m}\theta_{c,j} & j\geq 1.\end{cases}$$
La discesa del gradiente aggiorna simultaneamente tutti i coefficienti: $$\theta_{c,j}^{\mathrm{new}}=\theta_{c,j}^{\mathrm{old}}-\alpha\,\frac{\partial J}{\partial\theta_{c,j}}\bigg|_{\Theta^{\mathrm{old}}}$$
#### Sovraparametrizzazione e caso binario
Se sottraiamo lo stesso vettore $\boldsymbol\psi$ da tutti i vettori $\boldsymbol\theta_c$, tutti i logit cambiano della stessa quantità $-\boldsymbol\psi^\top\mathbf x$. Nell’espressione del softmax il fattore corrispondente si semplifica: $$\frac{e^{z_c-\boldsymbol\psi^\top\mathbf x}}{\sum_{k=1}^K e^{z_k-\boldsymbol\psi^\top\mathbf x}}=\frac{e^{-\boldsymbol\psi^\top\mathbf x}e^{z_c}}{e^{-\boldsymbol\psi^\top\mathbf x}\sum_{k=1}^K e^{z_k}}=p_c(\mathbf x)$$
Il softmax è quindi *sovraparametrizzato*: vettori di parametri differenti possono produrre le stesse probabilità.
Con due classi, la probabilità della prima dipende soltanto dalla differenza tra i due vettori di parametri: $$p_1(\mathbf x)=\frac{e^{z_1}}{e^{z_1}+e^{z_2}}=\frac{1}{1+e^{-(z_1-z_2)}}=\sigma\bigl((\boldsymbol\theta_1-\boldsymbol\theta_2)^\top\mathbf x\bigr)$$
Se $u$ indica l’appartenenza alla prima classe, il vettore one-hot è $(u,1-u)$ e $p_2=1-p_1$. L’entropia incrociata diventa quindi la loss della regressione logistica binaria: $$L=-u\log p_1-(1-u)\log(1-p_1)$$
#### Confini di decisione e rappresentazione delle feature
Due classi $c$ e $k$ hanno la stessa probabilità quando hanno lo stesso logit, cioè quando: $$(\boldsymbol\theta_c-\boldsymbol\theta_k)^\top\mathbf x=0$$
Con le feature originali, i confini tra le regioni assegnate alle classi sono quindi lineari. Se questa forma non è sufficiente, possiamo trasformare gli input con una funzione $\phi(\mathbf x)$, per esempio aggiungendo termini polinomiali. Il modello rimane lineare nelle feature trasformate, ma il confine può essere non lineare nello spazio di partenza. La scelta della rappresentazione determina quindi quali separazioni il classificatore riesce a esprimere. Una rete con strati nascosti può *apprendere* la trasformazione delle feature durante l’addestramento, invece di richiedere che sia fissata a priori.
Possiamo anche mantenere i punteggi lineari e cambiare il criterio di addestramento. Nella *SVM multiclasse* la *hinge loss* usa direttamente i logit e penalizza le classi errate il cui punteggio è troppo vicino a quello della classe corretta: $$L_{\mathrm{hinge}}(\mathbf x,y)=\sum_{c\neq y}\max(0,z_c-z_y+\Delta)$$
Una classe errata non contribuisce alla loss se $z_y-z_c\geq\Delta$. La cross-entropy del softmax valuta invece la probabilità assegnata alla classe corretta dopo la normalizzazione.
### Ottimizzazione della funzione di costo
#### Discesa del gradiente e mini-batch
Nella discesa del gradiente *full-batch* ogni aggiornamento richiede di calcolare il gradiente su tutti gli $m$ esempi di training. Poiché la loss sui dati è una media, il suo gradiente è la media dei gradienti dei singoli esempi: $$\nabla J_{\mathrm{train}}(\boldsymbol\theta)=\frac1m\sum_{i=1}^m\nabla_{\boldsymbol\theta} L_i(\boldsymbol\theta)$$
Quando il training set è grande, calcolare questa somma a ogni iterazione è costoso. Nella discesa del gradiente stocastica con *mini-batch* calcoliamo invece la media su un sottoinsieme $B_t$ di $b$ esempi scelti casualmente. Al passo $t$ l’aggiornamento diventa: $$\mathbf g_t=\frac1b\sum_{i\in B_t}\nabla_{\boldsymbol\theta}L_i(\boldsymbol\theta_t),\qquad \boldsymbol\theta_{t+1}=\boldsymbol\theta_t-\alpha\,\mathbf g_t$$
Se la funzione da minimizzare è regolarizzata, a $\mathbf g_t$ si aggiunge il gradiente della penalità. Il gradiente del mini-batch è meno costoso da calcolare, ma varia a seconda degli esempi selezionati: la traiettoria verso il minimo è quindi più rumorosa. Un batch più grande fornisce una stima più vicina al gradiente sull’intero training set; con $b=m$ si torna al full-batch.
Un’*iterazione* corrisponde a un aggiornamento dei parametri; un’*epoca* corrisponde a un passaggio sull’intero training set. Se suddividiamo gli $m$ esempi in batch di dimensione $b$ e $b$ divide $m$, abbiamo $m/b$ aggiornamenti per epoca e $e\,m/b$ aggiornamenti in $e$ epoche. Ridurre $b$ riduce il lavoro *per aggiornamento*, non il numero di aggiornamenti per epoca.
Dimensione del batch e learning rate si scelgono insieme. Se moltiplichiamo $b$ per un fattore $k$, si può provare a moltiplicare anche $\alpha$ per $k$ (*linear scaling*) oppure per $\sqrt{k}$ (*square-root scaling*). Sono criteri di scelta da verificare osservando l’andamento del costo durante il training.
#### Momentum
Se i gradienti cambiano direzione da un passo all’altro, gli aggiornamenti possono oscillare e rallentare la convergenza. Il *momentum* combina il gradiente corrente $\mathbf g_t$ con una parte della direzione accumulata nei passi precedenti: $$\mathbf v_{t+1}=\beta\mathbf v_t+\mathbf g_t,\qquad \boldsymbol\theta_{t+1}=\boldsymbol\theta_t-\alpha\mathbf v_{t+1}$$
Il *learning rate* $\alpha$ controlla l’ampiezza dell’aggiornamento, mentre $\beta$ determina quanto pesa lo storico dei gradienti. Con $\beta=0$ si recupera l’aggiornamento senza momentum; un valore usato come riferimento è $\beta=0.9$. Le componenti del gradiente che mantengono la stessa direzione si rinforzano, mentre quelle che alternano segno tendono a compensarsi. In questo modo si riducono le oscillazioni e si procede più rapidamente nelle direzioni coerenti.
#### Learning rate e metodi adattivi
Un learning rate troppo piccolo produce aggiornamenti lenti; uno troppo grande può far oscillare o crescere la funzione di costo. Durante il training può essere utile partire con passi più ampi e ridurli man mano che ci si avvicina al minimo. Uno *scheduler* varia il learning rate secondo uno schema prefissato. Indicando con $\alpha_0$ il valore iniziale:

| Schema | Learning rate al passo $t$ | Andamento |
| --- | --- | --- |
| Costante | $\alpha_t=\alpha_0$ | Il passo non cambia. |
| Time-based decay | $\alpha_t=\alpha_0/(1+kt)$ | Il passo diminuisce progressivamente. |
| Step decay | $\alpha_t=\alpha_0\,2^{-\lfloor t/s\rfloor}$ | In questa forma il passo si dimezza ogni $s$ epoche, con $t$ espresso in epoche. |
| Decadimento esponenziale | $\alpha_t=\alpha_0e^{-kt}$ | Il passo diminuisce esponenzialmente. |

I *metodi adattivi* modificano invece la scala degli aggiornamenti usando le informazioni raccolte durante l’ottimizzazione:
- *AdaGrad*: adatta il passo per ciascun parametro. Le componenti che ricevono gradienti non nulli più raramente possono mantenere passi relativamente più grandi.
- *Adam*: combina il contributo dei gradienti recenti con una scala adattiva per ciascun parametro.
- *LARS* (*Layer-wise Adaptive Rate Scaling*): adatta la scala del learning rate separatamente per ciascuno strato.
### Progettazione e valutazione di un modello
#### Training, validation e test
L’obiettivo non è soltanto ottenere un errore basso sui dati di addestramento, ma costruire un modello che funzioni anche su esempi nuovi. Per separare stima, scelta della configurazione e valutazione finale, assegniamo ruoli diversi ai sottoinsiemi del dataset:

| Insieme | Ruolo |
| --- | --- |
| Training set | Stimare i parametri del modello minimizzando la funzione di costo. |
| Validation set | Confrontare modelli e scegliere gli iperparametri, come il grado di un polinomio o $\lambda$. |
| Test set | Stimare la prestazione finale dopo aver fissato la configurazione del modello. |

Indichiamo con $J_{\mathrm{train}}$, $J_{\mathrm{val}}$ e $J_{\mathrm{test}}$ la loss media calcolata sui rispettivi insiemi. Per confrontare gli errori usiamo lo stesso criterio sui tre insiemi, *senza includere la penalità di regolarizzazione*. La penalità interviene nella funzione che minimizziamo durante il training, non nella misura di quanto le previsioni si discostano dalle risposte osservate.
#### Selezione del modello e validazione incrociata
Con un validation set fisso, per ogni configurazione stimiamo i parametri sul training set e calcoliamo la loss sul validation set. Scegliamo la configurazione con la loss di validazione più bassa. Il test set non interviene in questa scelta.
La *validazione incrociata a $k$ fold* permette di confrontare le configurazioni senza dipendere da un’unica suddivisione tra training e validation. Per esempio, possiamo tenere da parte il $20\%$ dei dati per il test e dividere il restante $80\%$ in cinque fold. Per ciascuna configurazione $H$:
1. Addestriamo il modello su quattro fold e lo valutiamo sul fold lasciato fuori.
2. Ripetiamo l’operazione cambiando il fold di validazione, finché ogni fold è stato usato una volta per la valutazione.
3. Calcoliamo la media degli errori di validazione: $$\overline J_{\mathrm{val}}(H)=\frac1k\sum_{r=1}^k J_{\mathrm{val},r}\bigl(\widehat{\boldsymbol\theta}_{H,r}\bigr)$$
Nella *grid search* ripetiamo la procedura per tutte le configurazioni della griglia e scegliamo quella con $\overline J_{\mathrm{val}}$ più bassa. Fissati gli iperparametri, addestriamo il modello sull’intero insieme riservato a training e validazione e lo valutiamo sul test set.
#### Bias, varianza e complessità
Un modello può produrre un errore elevato sui dati nuovi per motivi diversi. Per distinguere i casi, confrontiamo l’errore di training con quello di validazione.

| Situazione | Errore di training | Errore di validazione | Interpretazione |
| --- | --- | --- | --- |
| *Underfitting*, bias alto | Alto | Alto e relativamente vicino a quello di training | Il modello non riesce a rappresentare la relazione nemmeno sui dati usati per stimarlo. |
| Capacità adeguata | Basso | Basso e vicino a quello di training | Il modello cattura la relazione e la usa anche su dati non visti. |
| *Overfitting*, varianza alta | Basso | Sensibilmente più alto di quello di training | Il modello è troppo sensibile al campione di addestramento e si adatta anche al suo rumore. |

Nella regressione polinomiale possiamo osservare il *compromesso tra bias e varianza* aumentando il grado del polinomio. Una retta può non riuscire a descrivere una relazione curva; un polinomio di grado intermedio può descriverla senza inseguire ogni punto; un polinomio di grado elevato può seguire molto da vicino il training set e peggiorare sui dati nuovi. Aumentando il grado, l’errore di training può continuare a diminuire anche dopo che l’errore di validazione ha ricominciato a crescere.
Lo stesso problema si presenta nella classificazione quando usiamo feature polinomiali per ottenere confini di decisione più flessibili. Nella regressione logistica binaria possiamo controllare questa flessibilità aggiungendo una penalità quadratica alla cross-entropy: $$J(\boldsymbol\theta)=-\frac1m\sum_{i=1}^m\left[y^{(i)}\log p_i+(1-y^{(i)})\log(1-p_i)\right]+\frac{\lambda}{2m}\sum_{j=1}^d\theta_j^2,\qquad p_i=h_{\boldsymbol\theta}(\mathbf x^{(i)})$$
Per ogni peso $\theta_j$ con $j\geq 1$, al gradiente della loss sui dati si aggiunge $\lambda\theta_j/m$. La penalità riduce il peso delle feature nel modello senza penalizzare l’intercetta $\theta_0$.
#### Scelta del parametro di regolarizzazione
Il valore di $\lambda$ controlla il compromesso tra adattamento ai dati e penalizzazione dei pesi:
- Con $\lambda=0$ la penalità è nulla. Se il modello è molto flessibile, può ottenere un errore di training basso ma andare in overfitting.
- Con $\lambda$ molto grande il costo penalizza fortemente i pesi. Il modello può semplificarsi fino a non rappresentare più la relazione presente nei dati.
- Un valore intermedio può ridurre l’errore di validazione senza semplificare eccessivamente il modello.
Per scegliere $\lambda$ non cerchiamo il valore che fa scendere di più l’errore di training. Per ogni valore candidato $\lambda_r$, a partire da $0$, usiamo il training set per trovare i parametri che minimizzano la funzione *regolarizzata*: $$\widehat{\boldsymbol\theta}_{r}=\operatorname*{arg\,min}_{\boldsymbol\theta}\left[J_{\mathrm{train}}(\boldsymbol\theta)+\frac{\lambda_r}{2m}\sum_{j=1}^d\theta_j^2\right]$$
Calcoliamo poi $J_{\mathrm{val}}(\widehat{\boldsymbol\theta}_r)$ per ciascun modello, senza aggiungere la penalità, e scegliamo il $\lambda_r$ con l’errore di validazione minimo. La discesa del gradiente stima dunque i *parametri* per ogni $\lambda_r$ fissato; il confronto sul validation set seleziona l’*iperparametro*. Il test interviene soltanto dopo questa scelta.
#### Curve di apprendimento e interventi sul modello
Nelle *curve di apprendimento* rappresentiamo $J_{\mathrm{train}}$ e $J_{\mathrm{val}}$ al variare del numero di esempi di training. Per ogni dimensione riaddestriamo lo stesso tipo di modello e confrontiamo l’errore sui dati usati per stimarlo con quello sul validation set. Con pochi esempi può essere facile adattarsi al training set, ma difficile generalizzare. Aumentando il numero di esempi, l’errore di training può crescere, mentre quello di validazione tende a diminuire.
- Se le due curve si avvicinano ma rimangono entrambe alte, il problema è di *bias alto*. Aggiungere campioni non cambia la capacità del modello di rappresentare la relazione.
- Se l’errore di training è basso e rimane un ampio divario con la validazione, il problema è di *varianza alta*. Aggiungere campioni può aiutare il modello a dipendere meno dagli esempi particolari del training set.
La diagnosi orienta la scelta dell’intervento:

| Problema | Interventi da provare |
| --- | --- |
| Bias alto | Aggiungere feature informative, introdurre feature polinomiali o ridurre $\lambda$. |
| Varianza alta | Aumentare gli esempi di training, ridurre il numero di feature o aumentare $\lambda$. |
### Valutazione di un classificatore
#### Errore di classificazione e matrice di confusione
La loss usata per addestrare un classificatore valuta le probabilità che il modello assegna alle classi. Dopo aver applicato la regola di decisione, possiamo valutare anche le *etichette* predette. L’*errore di classificazione* è la frazione di etichette errate su $N$ esempi: $$J_{\mathrm{err}}=\frac1N\sum_{i=1}^N\mathbf 1\{\widehat y^{(i)}\neq y^{(i)}\}=1-\mathrm{Accuracy}$$
L’accuracy indica quante previsioni sono corrette, ma non distingue i tipi di errore. In un dataset sbilanciato, prevedere sempre la classe più frequente può dare un’accuracy elevata pur non riconoscendo nessun esempio della classe minoritaria. Per capire come sono distribuiti gli errori usiamo la *matrice di confusione*.
Nell’esempio delle email consideriamo *spam* la classe positiva e *non spam* la classe negativa. Le righe della matrice corrispondono alle classi reali e le colonne alle classi predette:
![[7 - 26 ottobre 2026-2.png|center|569]]
- *Veri positivi* ($VP=40$): email di spam identificate come spam.
- *Veri negativi* ($VN=45$): email non spam identificate come non spam.
- *Falsi positivi* ($FP=5$): email non spam segnalate come spam.
- *Falsi negativi* ($FN=10$): email di spam che il modello non riconosce.
#### Accuracy, precision, recall e F1
*Precision* e *recall* usano entrambe i veri positivi al numeratore, ma rispondono a due esigenze diverse. La precision parte dalle email *segnalate* come spam e misura quante lo sono davvero; il recall parte da *tutte* le email di spam e misura quante ne abbiamo individuate.

| Metrica | Formula | Interpretazione | Valore nell’esempio |
| --- | --- | --- | --- |
| Accuracy | $\dfrac{VP+VN}{VP+VN+FP+FN}$ | Frazione di tutte le previsioni corrette. | $85/100=0.85$ |
| Precision | $P=\dfrac{VP}{VP+FP}$ | Frazione dei positivi predetti che sono positivi reali. | $40/45\approx0.889$ |
| Recall | $R=\dfrac{VP}{VP+FN}$ | Frazione dei positivi reali riconosciuti come tali. | $40/50=0.80$ |
| F1-score | $F_1=\dfrac{2PR}{P+R}$ | Media armonica di precision e recall. | $80/95\approx0.842$ |

Aumentare i falsi positivi, a parità di veri positivi, riduce la precision; aumentare i falsi negativi riduce il recall. L’F1-score penalizza uno squilibrio tra le due metriche più di quanto faccia la media aritmetica:

| Modello | Precision | Recall | Media aritmetica | F1-score |
| --- | --- | --- | --- | --- |
| 1 | $0.50$ | $0.40$ | $0.45$ | $0.444$ |
| 2 | $0.70$ | $0.10$ | $0.40$ | $0.175$ |
| 3 | $0.02$ | $1.00$ | $0.51$ | $0.039$ |

Il terzo modello riconosce tutti i positivi, ma quasi tutte le sue segnalazioni sono sbagliate. La media aritmetica gli assegna il valore più alto, mentre l’F1-score riflette il fatto che il recall elevato è accompagnato da una precision molto bassa.
#### Matrice di confusione multiclasse
Con $K$ classi la matrice ha dimensione $K\times K$. L’elemento $M_{ij}$ conta gli esempi di classe reale $i$ assegnati alla classe $j$. La diagonale raccoglie le previsioni corrette; le celle fuori diagonale mostrano quali classi vengono confuse. L’accuracy è quindi: $$\mathrm{Accuracy}=\frac{\sum_{c=1}^K M_{cc}}{\sum_{i=1}^K\sum_{j=1}^K M_{ij}}$$
Possiamo calcolare precision e recall per ciascuna classe $c$ trattandola come positiva e considerando tutte le altre come negative. La precision divide $M_{cc}$ per il totale della *colonna* $c$; il recall divide lo stesso valore per il totale della *riga* $c$.
#### Soglia, curva precision-recall e curva ROC
Le metriche del classificatore binario dipendono dalla soglia usata per trasformare la probabilità in un’etichetta. Se abbassiamo la soglia, più esempi vengono classificati come positivi: possiamo recuperare alcuni falsi negativi, aumentando il recall, ma possiamo anche introdurre nuovi falsi positivi e ridurre la precision. Alzando la soglia chiediamo invece una probabilità più alta prima di assegnare la classe positiva: possiamo ridurre le segnalazioni errate, ma rischiamo di perdere positivi reali.
Calcolando precision e recall per varie soglie otteniamo la *curva precision-recall*: il recall è sull’asse orizzontale e la precision su quello verticale. Ogni punto rappresenta una soglia e mostra il compromesso tra il numero di positivi individuati e l’affidabilità delle segnalazioni.
La *curva ROC* varia anch’essa la soglia, ma confronta due tassi diversi: $$\mathrm{TPR}=\frac{VP}{VP+FN},\qquad \mathrm{FPR}=\frac{FP}{FP+VN}$$
Sull’asse orizzontale si trova il *tasso di falsi positivi* ($\mathrm{FPR}$); su quello verticale il *tasso di veri positivi* ($\mathrm{TPR}$), che coincide con il recall. Una curva più vicina all’angolo in alto a sinistra indica che il classificatore riesce a riconoscere molti positivi mantenendo basso il tasso di falsi allarmi.
#### Curva REC nella regressione
La *curva REC* usa una tolleranza sull’errore di regressione, non una soglia di classificazione. Calcoliamo gli errori assoluti $e_i=|\widehat y^{(i)}-y^{(i)}|$ e, per ogni tolleranza $\varepsilon$, rappresentiamo la frazione di previsioni con errore non superiore a quella tolleranza: $$\mathrm{REC}(\varepsilon)=\frac1N\sum_{i=1}^N\mathbf 1\{e_i\leq\varepsilon\}$$
Sull’asse orizzontale si trova $\varepsilon$ e su quello verticale la frazione cumulativa di previsioni entro la tolleranza. Una curva che cresce rapidamente indica che molte previsioni hanno errori già contenuti a basse tolleranze.



## 6 - 13 novembre 2026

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

Nella *propagazione in avanti* (*forward pass*) si calcolano pre-attivazioni e attivazioni dall'ingresso all'uscita. La perdita confronta l'uscita con il valore reale, ma il dataset non fornisce un valore desiderato per ciascun neurone nascosto. Per aggiornare un peso interno bisogna quindi risalire dalla perdita ai calcoli che l'hanno determinata. La *backpropagation* applica la regola della catena al grafo delle operazioni della rete.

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

##### Costruzione ricorsiva
L'apprendimento è *greedy*: in ciascun nodo si sceglie la miglior divisione per gli esempi che lo raggiungono, senza cercare contemporaneamente tutte le possibili strutture dell'albero. Una scelta ottima nel singolo nodo non garantisce l'albero globalmente più piccolo.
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
*RIPPER* (*Repeated Incremental Pruning to Produce Error Reduction*) applica la copertura sequenziale e poi ottimizza l'insieme delle regole. Nel far crescere una regola $R$, valuta l'aggiunta di una condizione confrontando la quota di positivi coperti prima e dopo. Se $R'$ è la regola candidata, $N,N'$ sono le rispettive coperture, $N_+,N'_+$ i positivi coperti e $s$ il numero di positivi che rimangono coperti dopo l'aggiunta, il guadagno è: $$\operatorname{Gain}(R',R)=s\left[\log_2\!\left(\frac{N'_+}{N'}\right)-\log_2\!\left(\frac{N_+}{N}\right)\right]$$
Una condizione è utile se concentra i positivi tra gli esempi coperti senza perderne troppi. Dopo la crescita, RIPPER valuta la rimozione delle condizioni in ordine inverso. Sul set di potatura, se la regola copre $p$ positivi e $q$ negativi, la misura usata per confrontare le versioni della regola è: $$\operatorname{rvm}(R)=\frac{p-q}{p+q}$$
Per valutare l'intero insieme di regole si usa la *lunghezza di descrizione*: il costo di descrivere le regole più quello di descrivere gli esempi non spiegati dalle regole. RIPPER arresta l'aggiunta di regole quando la lunghezza supera di oltre 64 bit il miglior valore incontrato. Nella potatura dell'insieme, esamina le regole in ordine inverso ed elimina quelle la cui rimozione riduce la lunghezza. Nei passaggi di ottimizzazione confronta poi ogni regola con due alternative: una costruita da zero (*sostituzione*) e una ottenuta sviluppando e potando la regola esistente (*revisione*). Mantiene la soluzione con la lunghezza di descrizione minore.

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

#### Random forest
Una *random forest* è un insieme di $T$ alberi le cui previsioni vengono aggregate. La randomizzazione fa sì che gli alberi non ripetano tutti le stesse decisioni: differenze nei campioni di addestramento e nelle feature candidate riducono la correlazione tra gli alberi. La media è più utile quando gli errori dei singoli modelli non si ripetono sistematicamente sugli stessi esempi.

Per addestrare la foresta:
1. Si associa a ogni albero $t$ un campione di addestramento $D_t$. I campioni possono sovrapporsi; si può variare anche l'insieme delle feature candidate.
2. Si addestra ciascun albero sul proprio campione, usando la procedura ricorsiva di scelta degli split. Gli alberi possono essere costruiti in parallelo.
3. Per classificare un nuovo vettore $\mathbf v$, lo si fa passare in tutti gli alberi. Ciascun albero restituisce la distribuzione $P_t(c\mid\mathbf v)$ memorizzata nella foglia raggiunta.

La distribuzione finale si ottiene facendo la media delle probabilità *classe per classe*: $$\widehat P(c\mid\mathbf v)=\frac1T\sum_{t=1}^T P_t(c\mid\mathbf v),\qquad \widehat c=\operatorname*{arg\,max}_c\widehat P(c\mid\mathbf v)$$
In questo modo una foglia quasi pura e una foglia con classi quasi bilanciate non contribuiscono allo stesso modo alla scelta della classe, anche se hanno la stessa classe maggioritaria. In regressione ciascun albero fornisce una stima numerica e la foresta restituisce la media delle stime: $$\widehat y(\mathbf v)=\frac1T\sum_{t=1}^T\widehat y_t(\mathbf v)$$

#### Random ferns
Una *random fern* usa un numero fisso di test binari. Rispetto a un albero, in cui la risposta a un test determina quale test verrà eseguito dopo, in una fern si applica lo stesso insieme di test a ogni esempio. La combinazione delle risposte identifica il gruppo di appartenenza e permette di stimare una distribuzione sulle classi. Combinando più ferns si ottiene una previsione complessiva. La struttura piatta rende rapida la valutazione, per esempio nel riconoscimento di immagini.

#### Foreste randomizzate per raggruppare descrittori
Nel riconoscimento di immagini si può rappresentare un'immagine mediante un istogramma di *parole visive*, cioè gruppi di descrittori locali come SIFT o risposte di banchi di filtri. Invece di costruire i gruppi con *k-means*, si possono usare le foglie di una foresta: due descrittori che raggiungono la stessa foglia di un albero appartengono allo stesso gruppo per quell'albero.
Per ogni immagine si fanno passare i suoi descrittori attraverso gli alberi e, per ciascun albero, si contano quelli che arrivano in ogni foglia. Concatenando gli istogrammi delle foglie si ottiene una rappresentazione utilizzabile per confrontare o riconoscere le immagini. Qui si aggregano *conteggi di descrittori per foglia*, non le probabilità di classe usate nella previsione della foresta. I gruppi sono costruiti in modo supervisionato perché le etichette di classe guidano la scelta degli split.



## 7 - 16 novembre 2026

### Support Vector Machines
Una *Support Vector Machine* (*SVM*) è un modello supervisionato. Nel caso della classificazione binaria, rappresentiamo ogni esempio con un vettore $x_i\in\mathbb R^d$, dove $d$ è il numero di caratteristiche, e con un’etichetta $y_i\in\{-1,+1\}$. Il training set è quindi formato dalle coppie $(x_i,y_i)$, con $i=1,\ldots,N$.

Una SVM lineare divide lo spazio in due regioni mediante un iperpiano. Se i dati sono linearmente separabili, più iperpiani possono classificare correttamente tutti gli esempi di addestramento. Per scegliere tra questi separatori non basta quindi contare gli errori: cerchiamo quello che lascia la maggiore distanza possibile tra la frontiera e gli esempi più vicini. Questa distanza è il *margine*.
#### Prodotto scalare e proiezione ortogonale
Dati due vettori non nulli $u,v\in\mathbb R^d$, il loro prodotto scalare si esprime in funzione delle componenti oppure dell’angolo $\theta$ che formano: $$\langle u,v\rangle=\sum_{j=1}^d u_jv_j=\lVert u\rVert\lVert v\rVert\cos\theta$$
Il prodotto scalare dipende sia dall’orientamento dei vettori sia dalla loro lunghezza. Dividendo per il prodotto delle norme otteniamo la *similarità coseno*, che dipende soltanto dall’angolo: $$\cos\theta=\frac{\langle u,v\rangle}{\lVert u\rVert\lVert v\rVert}$$
Se entrambi i vettori hanno norma unitaria, il prodotto scalare coincide con il coseno. Se il prodotto scalare è nullo, i due vettori sono ortogonali.

Per proiettare $u$ sulla direzione di $v$, calcoliamo prima la componente con segno di $u$ lungo il versore $v/\lVert v\rVert$, cioè $\lVert u\rVert\cos\theta$. Moltiplicandola per il versore otteniamo la *proiezione ortogonale*: $$\operatorname{proj}_v(u)=\bigl(\lVert u\rVert\cos\theta\bigr)\frac{v}{\lVert v\rVert}=\frac{\langle u,v\rangle}{\langle v,v\rangle}v$$
La proiezione permette di misurare la distanza di un punto da un iperpiano lungo la direzione perpendicolare all’iperpiano stesso.
#### Funzione di decisione e iperpiano di separazione
A ogni esempio $x$ associamo un punteggio reale mediante la *funzione di decisione*: $$f(x)=\langle w,x\rangle+b,\qquad w\in\mathbb R^d,\quad w\ne 0,\quad b\in\mathbb R$$
La *frontiera di decisione* è l’insieme dei punti in cui il punteggio si annulla: $$H=\{x\in\mathbb R^d:f(x)=0\}$$
In due dimensioni la frontiera è una retta, in tre è un piano e, in generale, è un iperpiano di dimensione $d-1$. Il vettore $w$ ne determina l’orientamento, mentre l’intercetta $b$ ne determina la posizione a parità di $w$. Se $b=0$, l’iperpiano passa per l’origine.

Per vedere perché $w$ è normale all’iperpiano, prendiamo due punti $x_a,x_b\in H$. Entrambi hanno punteggio nullo, quindi: $$0=f(x_a)-f(x_b)=\bigl(\langle w,x_a\rangle+b\bigr)-\bigl(\langle w,x_b\rangle+b\bigr)=\langle w,x_a-x_b\rangle$$
Il vettore $x_a-x_b$ è una direzione dell’iperpiano. Poiché il prodotto scalare è nullo per ogni coppia di punti dell’iperpiano, $w$ è ortogonale a tutte le sue direzioni.

Il punteggio non è una probabilità: il suo segno indica da quale lato della frontiera si trova il punto. Assegniamo per convenzione alla classe $+1$ anche i punti esattamente sulla frontiera: $$\widehat y(x)=\begin{cases}+1 & \text{se }f(x)\ge 0,\\-1 & \text{se }f(x)<0.\end{cases}$$
Per confrontare il punteggio con l’etichetta osservata introduciamo il *margine funzionale*: $$t_i=y_i f(x_i)=y_i\bigl(\langle w,x_i\rangle+b\bigr)$$
- Se $t_i>0$, il punteggio e l’etichetta hanno lo stesso segno: il punto è dal lato della sua classe.
- Se $t_i<0$, i segni sono opposti: il punto è dal lato sbagliato.
- Se $t_i=0$, il punto è sulla frontiera: non è separato da essa, indipendentemente dalla classe assegnata per convenzione.
### SVM a margine rigido
#### Distanza di un punto dall’iperpiano
Sia $\bar x$ la proiezione ortogonale di $x$ su $H$. Il segmento che unisce $\bar x$ a $x$ è parallelo a $w$. Usando il versore $w/\lVert w\rVert$, scriviamo: $$x=\bar x+s\frac{w}{\lVert w\rVert}$$
Il coefficiente $s$ è la *distanza con segno*: è positivo dal lato verso cui punta $w$ e negativo dal lato opposto. Poiché $\bar x\in H$, vale $f(\bar x)=0$. Sostituendo nella funzione di decisione otteniamo: $$f(x)=f(\bar x)+s\frac{\langle w,w\rangle}{\lVert w\rVert}=s\lVert w\rVert$$
La distanza euclidea è il valore assoluto di $s$: $$\operatorname{dist}(x,H)=\frac{|f(x)|}{\lVert w\rVert}$$
Per un esempio etichettato, il *margine geometrico* misura la distanza con segno rispetto al lato della sua classe: $$\frac{y_i f(x_i)}{\lVert w\rVert}=\frac{t_i}{\lVert w\rVert}$$
Se l’iperpiano separa strettamente le due classi, tutti questi valori sono positivi. Il margine del separatore è allora la distanza dell’esempio più vicino alla frontiera: $$r=\min_{1\le i\le N}\frac{y_i f(x_i)}{\lVert w\rVert}$$
#### Invarianza di scala e formulazione geometrica
Moltiplicare $w$ e $b$ per uno stesso fattore $\alpha>0$ moltiplica tutti i punteggi per $\alpha$, ma non ne cambia il segno né sposta la frontiera. Il margine funzionale cambia, mentre quello geometrico rimane invariato perché anche la norma viene moltiplicata per $\alpha$: $$\frac{y_i\bigl(\langle\alpha w,x_i\rangle+\alpha b\bigr)}{\lVert\alpha w\rVert}=\frac{y_i f(x_i)}{\lVert w\rVert}$$
Possiamo quindi scegliere la scala dei parametri. Una prima possibilità è porre $\lVert w\rVert=1$, in modo che il margine funzionale coincida con quello geometrico. Per imporre una distanza di almeno $r$ sul lato corretto, richiediamo $f(x_i)\ge r$ ai punti positivi e $f(x_i)\le-r$ ai punti negativi. Le due condizioni si raccolgono in un unico vincolo: $$\begin{aligned}\max_{w,b,r}\quad &r\\ \text{con}\quad &y_i\bigl(\langle w,x_i\rangle+b\bigr)\ge r,\qquad i=1,\ldots,N,\\ &\lVert w\rVert=1,\qquad r>0.\end{aligned}$$
#### Normalizzazione del margine funzionale
Nella formulazione tradizionale fissiamo la scala in un altro modo: imponiamo che il *minimo margine funzionale* valga $1$. Per ottenerlo, partiamo da un separatore stretto e dividiamo sia $w$ sia $b$ per il minimo positivo $\min_i y_i f(x_i)$. L’iperpiano non cambia, ma nella nuova scala tutti gli esempi soddisfano $y_i f(x_i)\ge 1$ e almeno uno soddisfa il vincolo con uguaglianza.

Il valore $1$ indica quindi un margine *funzionale*, non una distanza euclidea. La distanza dalla frontiera al punto più vicino è: $$r=\frac{1}{\lVert w\rVert}$$
Massimizzare questa distanza equivale a minimizzare $\lVert w\rVert$ e quindi anche $\tfrac12\lVert w\rVert^2$. Il quadrato e il fattore $\tfrac12$ non cambiano la soluzione e rendono più semplice la forma dell’obiettivo. Otteniamo così il *problema primale hard margin*: $$\begin{aligned}\min_{w,b}\quad &\frac12\lVert w\rVert^2\\ \text{con}\quad &y_i\bigl(\langle w,x_i\rangle+b\bigr)\ge 1,\qquad i=1,\ldots,N.\end{aligned}$$
Gli iperpiani $f(x)=+1$ e $f(x)=-1$ sono paralleli alla frontiera $f(x)=0$ e distano ciascuno $1/\lVert w\rVert$ da essa. La fascia delimitata dai due iperpiani ha quindi larghezza $2/\lVert w\rVert$. Gli esempi che giacciono sui bordi della fascia soddisfano $y_i f(x_i)=1$ e sono i *vettori di supporto* nel caso a margine rigido.
### SVM a margine morbido
#### Variabili di scarto e regolarizzazione
Se i dati non sono linearmente separabili, non possiamo imporre a tutti i punti di stare dal lato corretto, a una distanza positiva dalla frontiera. Nella *soft margin SVM* permettiamo sia a punti classificati correttamente di entrare nella fascia di margine sia ad alcuni punti di cadere dal lato sbagliato.

Per ogni esempio introduciamo una *variabile di scarto* (*slack variable*) $\xi_i\ge 0$. Il vincolo $y_i f(x_i)\ge 1$ diventa $y_i f(x_i)\ge 1-\xi_i$: uno scarto pari a zero lascia il vincolo invariato, mentre uno scarto positivo abbassa la soglia richiesta. Per evitare che le violazioni siano gratuite, aggiungiamo all’obiettivo il costo degli scarti: $$\begin{aligned}\min_{w,b,\xi}\quad &\frac12\lVert w\rVert^2+C\sum_{i=1}^N\xi_i\\ \text{con}\quad &y_i\bigl(\langle w,x_i\rangle+b\bigr)\ge 1-\xi_i,\qquad \xi_i\ge 0,\qquad i=1,\ldots,N.\end{aligned}$$
Il termine $\tfrac12\lVert w\rVert^2$ è il *regolarizzatore*: una norma più piccola corrisponde a una fascia più ampia. Il parametro $C>0$ determina quanto pesano le violazioni rispetto a questo obiettivo:
- Con $C$ grande, gli scarti costano di più. Il modello tende a ridurre le violazioni, anche a costo di restringere il margine.
- Con $C$ piccolo, gli scarti pesano meno. Il modello può accettare più violazioni in cambio di un margine più ampio.

Imponendo $\xi_i=0$ per tutti gli esempi si ritorna ai vincoli del problema hard margin.
#### Zero-one loss
Possiamo ricavare lo stesso modello partendo dalla *minimizzazione del rischio empirico*: scegliamo i parametri valutando la perdita sugli esempi di addestramento. Per la classificazione binaria, il criterio più diretto è la *zero-one loss*, che vale $0$ se la classe predetta coincide con quella osservata e $1$ in caso contrario.

Se consideriamo una violazione anche il caso in cui il punto cade esattamente sulla frontiera, esprimiamo la perdita mediante il margine funzionale: $$\ell_{0/1}(t)=\mathbf 1_{\{t\le 0\}}$$
Minimizzare $\sum_{i=1}^N\ell_{0/1}(t_i)$ significa minimizzare il numero di esempi che non si trovano strettamente dal lato corretto. Questa perdita però non distingue un punto appena dal lato corretto da uno ben separato. Inoltre, è discontinua e non convessa, quindi la sua minimizzazione diretta è difficile.
#### Hinge loss
La *hinge loss* sostituisce la zero-one loss con una funzione continua e convessa. Per azzerare la perdita non basta classificare correttamente il punto: il margine funzionale deve essere almeno $1$. La funzione è definita come: $$\ell(t)=\max\{0,1-t\}=\begin{cases}0 & \text{se }t\ge 1,\\1-t & \text{se }t<1.\end{cases}$$

| Margine funzionale $t=yf(x)$ | Posizione del punto | Perdita |
| --- | --- | --- |
| $t\ge 1$ | Dal lato corretto, sul bordo del margine o oltre | $0$ |
| $0<t<1$ | Dal lato corretto, ma all’interno della fascia di margine | $1-t\in(0,1)$ |
| $t=0$ | Sulla frontiera di decisione | $1$ |
| $t<0$ | Dal lato opposto a quello della sua classe | $1-t>1$ |

La perdita diminuisce con pendenza $-1$ fino a $t=1$ e poi rimane nulla. È sempre almeno pari alla zero-one loss: per $t\le 0$ vale almeno $1$, mentre per $t>0$ può penalizzare anche una predizione corretta ma troppo vicina alla frontiera.
#### Equivalenza tra scarti e hinge loss
Fissati $w$ e $b$, ogni scarto deve soddisfare due limiti inferiori: $\xi_i\ge 0$ e $\xi_i\ge 1-t_i$. Poiché nell’obiettivo compare con coefficiente positivo $C$, conviene scegliere il più piccolo valore che soddisfa entrambi: $$\xi_i^\star=\max\{0,1-t_i\}=\ell(t_i)$$
La hinge loss coincide quindi con lo scarto minimo necessario a rispettare il vincolo rilassato. Sostituendo gli scarti ottimi nella funzione obiettivo otteniamo la formulazione equivalente senza vincoli espliciti: $$\min_{w,b}\left[\frac12\lVert w\rVert^2+C\sum_{i=1}^N\max\left\{0,1-y_i\bigl(\langle w,x_i\rangle+b\bigr)\right\}\right]$$
Il primo termine favorisce un margine ampio; il secondo penalizza gli esempi per cui il margine funzionale non raggiunge $1$.
#### Esempio
Con $w=(1,0)$ e $b=-1$, indicando con $x^{(1)}$ la prima coordinata del punto, otteniamo $f(x)=x^{(1)}-1$. La frontiera è la retta $x^{(1)}=1$ e le rette di margine sono $x^{(1)}=0$ e $x^{(1)}=2$. Consideriamo due punti di classe $+1$:
- Per $x=(\tfrac32,0)$, il punteggio e il margine funzionale valgono $\tfrac12$. Il punto è classificato correttamente, ma non raggiunge la retta di margine della sua classe. Lo scarto minimo è $1-\tfrac12=\tfrac12$.
- Per $x=(\tfrac12,0)$, il punteggio e il margine funzionale valgono $-\tfrac12$. Il punto è dal lato sbagliato della frontiera e lo scarto minimo è $1-(-\tfrac12)=\tfrac32$.



## 8 - 30 novembre 2026

Gli argomenti della prima prova in itinere sono TUTTI gli argomenti, sono due domande aperte (mi è sembrato di capire che sono abbastanza generiche)

### Ensamble Learning
Abbiamo un set di classificatori: $h_{1}, h_{2}, \dots h_{l}$
L'idea è quella di costruire un classificatore (o un regressore) $h_{x}$ che sia in grado di sfruttare gli $l$ classificatori $h_{t}$

Si parla di weak learners (non tutti i classificatori sono forti, insieme lo diventano) facendo *Averaging* (tipo la random forest, da rivedere)

Uno degli algoritmi che vedremo si chiama ADABoost

Ad un certo punto vogliamo dare più peso ad alcuni classificatori, questo lo facciamo grazie al *Weighted Averaging* (la somma dei pesi è 1, obv).

per apprendere i pesi posso usare un *softmax* in generalizzando parliamo di una *gating function* 

Lo *stacking* mette insieme i risultati dei classificatori per trainare un classificatore di livello superiore.

*Bagging*: 
- crea set con replica del train set (*bootstrapping*)
- training un di un classificatore 
- stimare le performance combinazione di un test set

*Boosting*, ha un suo algoritmo, usa dei classificatori semplici combinandoli in sequenza. 

### AdaBoost 
uno degli algoritmi di più popolari di boosting. Ci sono i diversi passi di questo algoritmo sul file.