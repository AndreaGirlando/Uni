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

### Formulazione duale delle SVM
Riprendiamo il problema primale a margine morbido: minimizziamo $\tfrac12\lVert w\rVert^2+C\sum_{i=1}^N\xi_i$ imponendo $y_i f(x_i)-1+\xi_i\ge 0$ e $\xi_i\ge 0$. Associamo al primo vincolo il moltiplicatore di Lagrange $\alpha_i\ge 0$ e al secondo $\gamma_i\ge 0$. Il *Lagrangiano* è: $$\mathcal L(w,b,\xi,\alpha,\gamma)=\frac12\lVert w\rVert^2+C\sum_{i=1}^N\xi_i-\sum_{i=1}^N\alpha_i\bigl[y_i(\langle w,x_i\rangle+b)-1+\xi_i\bigr]-\sum_{i=1}^N\gamma_i\xi_i$$

Per ottenere il duale minimizziamo il Lagrangiano rispetto a $w$, $b$ e $\xi$ a moltiplicatori fissati. La stazionarietà rispetto a queste variabili dà: $$w=\sum_{i=1}^N\alpha_i y_i x_i,\qquad \sum_{i=1}^N\alpha_i y_i=0,\qquad C-\alpha_i-\gamma_i=0$$
L’ultima condizione, insieme a $\alpha_i,\gamma_i\ge 0$, equivale a $0\le\alpha_i\le C$. Sostituendo queste relazioni, i termini in $b$ e $\xi_i$ si annullano; il termine quadratico in $w$ e quello lineare in $w$ danno insieme $-\tfrac12\lVert w\rVert^2$. Rimane il *problema duale*: $$\begin{aligned}\max_{\alpha}\quad &\sum_{i=1}^N\alpha_i-\frac12\sum_{i=1}^N\sum_{j=1}^N\alpha_i\alpha_j y_i y_j\langle x_i,x_j\rangle\\ \text{con}\quad &\sum_{i=1}^N\alpha_i y_i=0,\qquad 0\le\alpha_i\le C,\qquad i=1,\ldots,N.\end{aligned}$$
Nel duale le variabili sono gli $N$ moltiplicatori $\alpha_i$, uno per ciascun esempio di addestramento. Il primale è convesso e ammette punti che soddisfano strettamente i vincoli, per esempio $w=0$, $b=0$ e $\xi_i>1$ per tutti gli esempi. Perciò risolvere il duale permette di recuperare una soluzione ottima del primale.

Dai moltiplicatori ottimali ricaviamo $w^\star=\sum_{i=1}^N\alpha_i^\star y_i x_i$. Contribuiscono soltanto gli esempi con $\alpha_i^\star>0$, detti *vettori di supporto*. Per ricavare $b^\star$ scegliamo un esempio con $0<\alpha_i^\star<C$. Per la *complementarità*, $\alpha_i^\star>0$ rende attivo il vincolo di margine e $\gamma_i^\star=C-\alpha_i^\star>0$ impone $\xi_i^\star=0$. Quindi $y_i f(x_i)=1$ e: $$b^\star=y_i-\langle w^\star,x_i\rangle$$
Se non ci sono moltiplicatori strettamente tra $0$ e $C$, la stessa complementarità permette di ricavare un intervallo per $b$: imponiamo $y_i f(x_i)\ge 1$ quando $\alpha_i^\star=0$ e $y_i f(x_i)\le 1$ quando $\alpha_i^\star=C$, con $w=w^\star$. Possiamo scegliere un qualsiasi valore di $b$ che soddisfi queste condizioni.

### Kernel trick
Se un iperpiano nello spazio originale non descrive bene la separazione tra le classi, possiamo mappare ogni input $x$ in un nuovo vettore di feature $\phi(x)$. La SVM cerca ancora un iperpiano, ma nello spazio trasformato. Se $\phi$ è non lineare, la frontiera può essere non lineare nelle coordinate originali.

Nel duale i dati compaiono soltanto attraverso i prodotti scalari tra coppie di esempi. Al posto di $\langle x_i,x_j\rangle$ vogliamo calcolare il prodotto scalare tra le feature trasformate. Se le feature trasformate sono molte, costruire e memorizzare $\phi(x)$ per ogni esempio può essere costoso. Il *kernel trick* consiste nel calcolare il prodotto scalare direttamente a partire dagli input originali, senza costruire i vettori $\phi(x)$: $$K(x,z)=\langle\phi(x),\phi(z)\rangle$$
Sostituiamo quindi $\langle x_i,x_j\rangle$ con $K(x_i,x_j)$ nell’obiettivo duale. Anche la funzione di decisione si può calcolare senza esplicitare la mappa: $$f(x)=\sum_{i=1}^N\alpha_i^\star y_i K(x_i,x)+b^\star$$

Consideriamo due input $x=(x_1,x_2)$ e $z=(z_1,z_2)$. Una mappa esplicita per il *kernel polinomiale di grado 2* è: $$\phi(x)=\bigl(x_1^2,\sqrt{2}\,x_1x_2,x_2^2,\sqrt{2}\,x_1,\sqrt{2}\,x_2,1\bigr)$$
Applicando la stessa mappa a $z$ e moltiplicando le componenti corrispondenti otteniamo: $$\begin{aligned}\langle\phi(x),\phi(z)\rangle&=x_1^2z_1^2+2x_1x_2z_1z_2+x_2^2z_2^2+2x_1z_1+2x_2z_2+1\\ &=(x_1z_1+x_2z_2+1)^2=(x^\top z+1)^2.\end{aligned}$$
Il kernel $K(x,z)=(x^\top z+1)^2$ dà quindi lo stesso risultato calcolando un prodotto scalare nello spazio originale, senza costruire le sei feature della mappa esplicita.
