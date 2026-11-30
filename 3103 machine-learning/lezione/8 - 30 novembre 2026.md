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

c'è un file excel che condividerà dove applica l'algoritmo, sembra molto interessante per capire come funziona questo algoritmo