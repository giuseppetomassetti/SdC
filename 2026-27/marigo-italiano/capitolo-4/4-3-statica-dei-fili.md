---
title: "4.3 Statica dei fili"
versione: 2
stato: revisione editoriale completa
---

# 4.3 Statica dei fili

[Convenzioni di notazione](../concordanza-notazione.md)

[← 4.2 Statica dei mezzi rigidi](4-2-statica-dei-mezzi-rigidi.md) · [Indice](../README.md) · [4.4 Statica delle barre inflessibili o non flesse →](4-4-statica-delle-barre-inflessibili-o-non-flesse.md)

---

## Orientamento

La sezione introduce il problema ai limiti per i fili e la condizione di stabilità, ricava alcune proprietà generali e tratta tre esempi: il filo pesante, il filo soggetto a una forza concentrata e il cavo avvolto su una puleggia.

> **Nota editoriale sulle formule.** Alcune etichette testuali e alcuni simboli risultano corrotti nella fonte digitale. Le formule sono conservate senza ricostruzioni congetturali.

**Contenuti**

- 4.3.1 Il problema ai limiti e la condizione di stabilità
- ### Caso di un cavo estensibile
- 4.3.2 Alcune proprietà generali degli equilibri dei fili
- ### Assenza di forze esterne distribuite sul filo
- ### Carico applicato a un estremo
- 4.3.3 Il problema del filo soggetto al proprio peso
- ### Caso inestensibile
- ### Caso estensibile
- ### Confronto di modelli inestensibili ed estensibili
- 4.3.4 Il problema del filo soggetto a una forza concentrata
- 4.3.5 Il problema delle pulegge
- ### Caso dei cavi inestensibili
- ### Caso di un cavo estensibile

## 4.3.1 Il problema ai limiti e la condizione di stabilità

### Caso di un cavo estensibile

L'ipotesi di inestensibilità non è veramente soddisfacente, poiché lascia indeterminata la ripartizione dello sforzo normale finché il cavo non può scorrere. Proponiamo dunque di abbandonare questa condizione e di considerare un cavo elastico. Per semplificare i calcoli, supponiamo che la relazione tra lo sforzo normale e la deformazione di estensione sia lineare:

$$
\mathrm{N}_{\mathrm{ex}}(\varepsilon)=\mathrm{EA} \varepsilon
$$

La determinazione della ripartizione dello sforzo normale richiederà di risolvere non più un semplice problema statico, ma un problema di evoluzione. Ciò deriva dal carattere irreversibile della legge di Coulomb, che impone di trattare il problema in modo incrementale a partire dalla conoscenza di un processo di caricamento, poiché la risposta dipende a priori da tale processo.
Consideriamo il seguente processo di caricamento:

1. Prima di mettere il cavo a contatto con la puleggia, lo si tende esercitando una forza $$\pm \mathcal{F}_{0} \mathbf{e}_{1}$$ di intensità identica alle due estremità. Il cavo è quindi in uno stato di trazione e deformazione uniforme

$$
N=\mathcal{F}_{0}, \quad \varepsilon=\varepsilon_{0}:=\frac{\mathcal{F}_{0}}{\mathrm{EA}}.
$$

1. Si avvolge progressivamente il cavo attorno alla puleggia cambiando progressivamente l'orientamento delle forze esercitate alle estremità, senza cambiare l'intensità $$\mathcal{F}_{0}$$. Durante tutta questa fase, il cavo rimane nello stesso stato di trazione e deformazione uniforme, $$\mathcal{F}_{0}$$ e $$\varepsilon_{0}$$. Al termine di questa fase, le due forze sono uguali a $$-\mathcal{F}_{0} \mathbf{e}_{2}$$ e il cavo è avvolto di mezzo giro attorno alla puleggia. Questa configurazione sarà la configurazione iniziale del problema di evoluzione.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-137.jpg)

*Figura 4.9 - Avvolgimento progressivo del cavo intorno alla puleggia di tensione costante.*

3. Senza modificare la direzione delle forze, manteniamo l’intensità $$\mathcal{F}_{0}$$ a un estremo e riduciamo progressivamente quella all’altro estremo fino a un valore $$\mathcal{F}_{1}<\mathcal{F}_{0}$$. Indichiamo con $$\mathcal{F}_{t}$$ i valori intermedi, dove $$t\in[0,1]$$ parametrizza il processo. Il caricamento è quasi statico: gli effetti d’inerzia sono trascurabili e il sistema è in equilibrio a ogni istante.

Conviene adottare una descrizione euleriana per trattare questo problema. Si introduce quindi l’ascissa curvilinea $$s$$ del semicircolo superiore della puleggia, percorso in senso antiorario. Si associa ad essa l’angolo $$\theta=s / R$$, vedi Figura 4.8. Si tratta di trovare la distribuzione $$s \mapsto N_{t}(s)$$ dello sforzo normale e $$s \mapsto S_{t}(s)$$ dei punti materiali sulla puleggia in ogni istante del processo. (La funzione $$s \mapsto S_{t}(s)$$ è l’inversa della funzione $$S \mapsto \mathrm{~s}_{t}(S)$$ che dà l’ascissa curvilinea all’istante $$t$$ in funzione dell’ascissa curvilinea di riferimento nella descrizione lagrangiana). Poiché per definizione $$\varepsilon = ds/d S - 1$$, le funzioni che danno la posizione dei punti materiali $$s \mapsto S_{t}(s)$$, la deformazione di estensione $$s \mapsto \varepsilon_{t}(s)$$ e lo sforzo normale $$s \mapsto N_{t}(s)$$ all’istante $$t$$ nella descrizione euleriana sono collegate da

$$
S_{t}^{\prime}(s)=\frac{1}{1+\varepsilon_{t}(s)}, \quad N_{t}(s)=\mathrm{EA} \varepsilon_{t}(s)
$$

In base a P-4.4 e P-4.5, i tratti di cavo a sinistra e a destra che non sono a contatto con la puleggia si trovano necessariamente ciascuno in uno stato di trazione e deformazione uniforme determinato dalla forza applicata all’estremità corrispondente:

$$
N_{t}(s)=\left\{\begin{array}{lll}
\mathcal{F}_{t} & \text{ se } & s \leq 0 \\
\mathcal{F}_{0} & \text{ se } & s \geq \pi R
\end{array}, \quad \varepsilon_{t}(s)=\left\{\begin{array}{lll}
\mathcal{F}_{t} / \mathrm{EA} & \text{ se } & s \leq 0 \\
\mathcal{F}_{0} / \mathrm{EA} & \text{ se } & s \geq \pi R
\end{array}\right.\right.
$$

Per la parte del cavo in contatto con la puleggia, la configurazione iniziale dà

$$
N_{0}(s)=\mathcal{F}_{0}, \quad \varepsilon_{0}(s)=\varepsilon_{0}=\frac{\mathcal{F}_{0}}{\mathrm{EA}} \quad \forall s \in(0, \pi R)
$$

Questa configurazione è compatibile con la legge di Coulomb, poiché le equazioni di equilibrio danno $$R \mathbf{f}_{0}(s)=\mathbf{n}(s)$$, cioè una forza lineica tangenziale nulla e una forza lineica normale strettamente positiva.
Per $$t \in (0,1)$$, cerchiamo un’evoluzione del sistema che soddisfi in ogni istante le condizioni di equilibrio. Supporremo che il contatto avvenga solo tramite forze distribuite, senza forze puntuali. Questa condizione potrebbe essere dedotta dalla condizione di contatto unilaterale, dalla legge di Coulomb e dal comportamento elastico, ma al prezzo di sviluppi tecnici che complicherebbero l’esposizione. È quindi preferibile adottare questa ipotesi. In tali condizioni, l’equilibrio, la legge di Coulomb e la legge costitutiva danno

$$
R\left|N_{t}^{\prime}(s)\right| \leq \mathrm{k} N_{t}(s), \quad N_{t}(s)=\mathrm{EA} \varepsilon_{t}(s) \quad \forall s \in(0, \pi R)
$$

Lo sforzo normale e la deformazione sono quindi funzioni continue di $$s$$ e lo sforzo normale deve soddisfare le condizioni al contorno

$$
N_{t}(0)=\mathcal{F}_{t}, \quad N_{t}(\pi R)=\mathcal{F}_{0}
$$

Per continuità esiste un intervallo $$(0,\bar\theta_tR)$$ nel quale la deformazione varia dal valore $$\mathcal{F}_t/\mathrm{EA}$$ al valore iniziale $$\mathcal{F}_0/\mathrm{EA}$$. I punti di questo intervallo hanno quindi già subito scorrimento in senso antiorario. Ciò suggerisce l’ipotesi seguente.

**Ipotesi sullo scorrimento:** All’istante $$t$$, il cavo scorre nel senso antiorario nei punti di contatto compresi in un intervallo $$(0, \bar{\theta}_{t} R)$$, mentre gli altri punti di contatto non scorrono. La lunghezza $$\bar{\theta}_{t} R$$ della zona di scorrimento cresce con $$t$$.
Nella figura accanto sono indicati in rosso la zona di scorrimento e in verde la zona di non scorrimento all’istante $$t$$ del processo di rilascio della forza sul tratto sinistro. All’istante $$0$$ non esiste alcuna zona rossa; essa compare non appena $$t>0$$ e cresce progressivamente al crescere di $$t$$ a scapito della zona verde, che scompare quando $$\mathcal{F}_{t} = \mathcal{F}_{1}$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-138.jpg)

Nella zona $$(0,\bar\theta_tR)$$, che scorre in senso antiorario, la legge di Coulomb è attiva e impone $$RN_t^{\prime}=kN_t$$. I punti di $$(\bar\theta_tR,\pi R)$$ non hanno ancora scorso e conservano lo stato iniziale. Finché $$\bar\theta_t\leq\pi$$, segue

$$
N_{t}(0)=\mathcal{F}_{t}, \quad R N_{t}^{\prime}(s)=\mathrm{k} N_{t}(s) \text { in } \left(0, \bar{\theta}_{t} R\right), \quad N_{t}(s)=\mathcal{F}_{0} \text { in } \left[\bar{\theta}_{t} R, \pi R\right]
$$

Da ciò si ricavano il valore di $$\bar{\theta}_{t}$$ e la distribuzione dello sforzo normale

$$
\bar{\theta}_{t}=\frac{1}{\mathrm{k}} \log \frac{\mathcal{F}_{0}}{\mathcal{F}_{t}}, \quad N_{t}(s)= \begin{cases}\mathcal{F}_{0} \exp \left(\mathrm{k}\left(s / R-\bar{\theta}_{t}\right)\right) & \text { se } s \in\left[0, \bar{\theta}_{t} R\right] \\ \mathcal{F}_{0} & \text { se } s \in\left[\bar{\theta}_{t} R, \pi R\right]\end{cases}
$$

Le formule valgono finché $$\bar\theta_t\leq\pi$$. Poiché $$\mathcal{F}_t$$ decresce, $$\bar\theta_t$$ cresce da zero fino a $$\pi$$, raggiunto per $$\mathcal{F}_t=\mathcal{F}_0e^{-k\pi}$$. Oltre questo valore equilibrio e legge di Coulomb non possono più essere soddisfatti insieme. La zona di scorrimento e $$N_t$$ dipendono dall’angolo $$\theta=s/R$$, non dal raggio della puleggia né da $$EA$$; l’elasticità è però essenziale per individuare la zona attraverso la variazione di deformazione.
Resta da determinare la distribuzione dei punti materiali e il loro scorrimento durante il processo. Il modulo elastico interviene tramite $$\varepsilon_{0}$$. Conoscendo $$N_{t}(s)$$, si deduce $$\varepsilon_{t}(s)$$ dalla legge costitutiva, il che fornisce $$S_{t}^{\prime}(s)$$:

$$
S_{t}^{\prime}(s)=\left\{\begin{array}{ll}
\frac{1}{1+\varepsilon_{0} \exp \left(\mathrm{k}\left(\frac{s}{R}-\bar{\theta}_{t}\right)\right)} & \text{ se } s \in\left[0, \bar{\theta}_{t} R\right] \\
\frac{1}{1+\varepsilon_{0}} & \text{ se } s \in\left[\bar{\theta}_{t} R, \pi R\right]
\end{array}.\right.
$$

Integrando si ottiene $$S_{t}(s)$$. La costante di integrazione è determinata dal fatto che i punti oltre $$\bar{\theta}_{t}R$$ non hanno mai subito scorrimento. In particolare,

$$
S_{t}\left(\bar{\theta}_{t} R\right)=S_{0}\left(\bar{\theta}_{t} R\right)=\frac{\bar{\theta}_{t} R}{1+\varepsilon_{0}}
$$

supponendo che l’origine di $$S_{0}$$ sia presa in 0, cioè $$S_{0}(0)=0$$. La primitiva di $$S_{t}^{\prime}$$ si ottiene cambiando variabile $$u = \exp(\mathrm{k} \theta)$$ e, infine, $$S_{t}(s)$$ si scrive

$$
S_{t}(s)=\frac{\bar{\theta}_{t} R}{1+\varepsilon_{0}}-\frac{R}{\mathrm{k}} \log \frac{\varepsilon_{0}+\exp \left(\mathrm{k}\left(\bar{\theta}_{t}-s / R\right)\right)}{1+\varepsilon_{0}} \quad \text { se } \quad 0 \leq s \leq \bar{\theta}_{t} R
$$

Derivando $$S_{t}(s)$$ rispetto a $$t$$, si trova

$$
\dot{x}_{3,t}(s)=\frac{\varepsilon_{0}\left(1-\exp \left(\mathrm{k}\left(\bar{\theta}_{t}-s / R\right)\right) \dot{\bar{\theta}}_{t}\right)}{\left(1+\varepsilon_{0}\right)\left(\varepsilon_{0}+\exp \left(\mathrm{k}\left(\bar{\theta}_{t}-s / R\right)\right)\right)}<0 \quad \text{ se } \quad 0 \leq s \leq \bar{\theta}_{t} R
$$

Poiché $$\dot{x}_{3,t}(s)<0$$ nella zona di scorrimento, un punto materiale che occupa l’ascissa $$s$$ all’istante $$t$$ occupa un’ascissa euleriana maggiore a un istante successivo: lo scorrimento avviene in senso antiorario, come ipotizzato. Il parametro $$\varepsilon_{0}$$ misura l’estensibilità del cavo. Nel limite $$EA\to+\infty$$ si ha $$\varepsilon_{0}\to0$$ e $$S_{t}(s)\to s$$: si recupera il caso inestensibile e la stessa forza limite, mentre per rigidezza finita la distribuzione dello sforzo normale è determinata.
Nell’ambito del processo di caricamento considerato, e supponendo il cavo elastico, non appena si inizia a diminuire la forza su un’estremità, il cavo inizia a scorrere nel senso opposto su una zona che cresce via via che si diminuisce la forza applicata su tale tratto. Quando la forza raggiunge il valore minimo $$\mathcal{F}_{1} = \mathcal{F}_{0} \exp(-\mathrm{k} \pi)$$, tutto il cavo a contatto con la puleggia scivola. Si ritrova così il valore previsto per il caso inestensibile. Tuttavia, l’abbandono dell’ipotesi di inestensibilità ha permesso di determinare esattamente la ripartizione dello sforzo normale e lo scorrimento dei punti materiali durante il processo.
Tra le questioni che restano aperte e che meriterebbero di essere approfondite, citiamo:

1. Mantenendo lo stesso processo di caricamento, la soluzione trovata è unica? Questa domanda è legittima poiché la costruzione si basa su un’ipotesi fatta sulla zona di scorrimento.
1. Se si cambiasse processo di caricamento, si troverebbero altre risposte? La forza minima da applicare perché l’equilibrio sia possibile ne dipende?

La prima questione, che riguarda le proprietà di unicità nei problemi di evoluzione dello scorrimento governato dalla legge di attrito di Coulomb, è una questione teorica che non ha ancora trovato una risposta generale. Essa esula da questo corso. Si può tuttavia tentare di rispondere alla seconda risolvendo il problema di evoluzione associato ad altri processi di caricamento. Ne proponiamo uno qui di seguito come esercizio.

> **Esercizio 4.2.** Variante del problema della puleggia. Si riprende il problema di evoluzione per un cavo elastico cambiando il processo di caricamento. Le prime due fasi sono modificate: (i) si avvolge il cavo di mezzo giro attorno alla puleggia senza tenderlo; (ii) si tira sui due tratti imponendo la stessa forza, la cui intensità cresce da 0 fino a $$\mathcal{F}_{0}$$. La terza fase rimane invariata: (iii) si rilascia progressivamente l’intensità della forza sul tratto sinistro fino a che l’equilibrio non è più possibile. Ecco alcuni elementi della soluzione:

1. Durante la fase (ii), tutto il cavo scivola non appena viene messo in trazione: la metà sinistra nel senso orario, l’altra metà nel senso opposto. La ripartizione dello sforzo normale al termine di questa messa in trazione è data da

$$
N_{0}(s)=\mathcal{F}_{0} \exp \left(-\mathrm{k}\left(\frac{\pi}{2}-\left|\frac{\pi}{2}-\frac{s}{R}\right|\right)\right) \quad \text { per } \quad s \in(0, \pi R)
$$

2. Durante la fase (iii), la zona di scorrimento cresce a partire dall’estremo sinistro. Quando raggiunge l’intero semicerchio, la tensione sul tratto sinistro vale $$\mathcal{F}_{1}=\mathcal{F}_{0}\exp(-k\pi)$$; un ulteriore rilascio rende impossibile l’equilibrio.

## 4.3.2 Alcune proprietà generali degli equilibri dei fili

### Assenza di forze esterne distribuite sul filo

Sia $$\mathbb{I}$$ un intervallo del filo sul quale non agiscono forze distribuite né concentrate, cioè $$\mathbf{f}_{R}=\mathbf{0}$$ in $$\mathbb{I}$$ e $$\mathbb{I}\cap\mathbb{P}=\varnothing$$. L’equazione locale di equilibrio implica

$$
N(S) \mathbf{t}(S)=\mathbf{R}_{0}, \quad \forall S \in \mathbb{I},
$$

Il valore di questa costante dipende a priori dal problema ai limiti, ma distinguiamo due possibilità a seconda che la costante sia zero o no.

1. Se $$\mathbf{R}_{0}=\mathbf{0}$$, allora $$N(S)=0$$ e l’orientamento $$\mathbf{t}(S)$$ resta arbitrario in $$\mathbb{I}$$.
2. Se $$\mathbf{R}_{0}\neq\mathbf{0}$$, la condizione di stabilità seleziona le configurazioni tese e dunque

$$
N(S)=\left\|\mathbf{R}_{0}\right\| \quad \text {e} \quad \mathbf{t}(S)=\frac{\mathbf{R}_{0}}{\left\|\mathbf{R}_{0}\right\|} \quad \forall S \in \mathbb{I}
$$

Nel secondo caso sia la tensione sia il versore tangente sono costanti: il tratto è rettilineo. I valori delle costanti dipendono dalle condizioni al contorno e dagli altri tratti del filo.

> **Proposizione 4.4 (Proprietà delle parti di filo libero).** Sia $$\mathbb{I}=(S_{0},S_{1})$$ un tratto di filo sul quale non agiscono forze esterne. In una configurazione di equilibrio stabile si verifica necessariamente una delle due alternative seguenti:

1. la tensione è nulla e la configurazione del tratto è arbitraria;
2. la tensione è positiva e uniforme e il tratto è rettilineo.

**Dimostrazione.** L'equazione locale di equilibrio dà $$N(S)\mathbf{t}(S)=\mathbf{R}_0$$ in $$\mathbb{I}$$. Se $$\mathbf{R}_0=\mathbf{0}$$, la stabilità impone $$N=0$$ e non vincola $$\mathbf{t}$$. Se $$\mathbf{R}_0\neq\mathbf{0}$$, allora $$N=\|\mathbf{R}_0\|>0$$ e $$\mathbf{t}=\mathbf{R}_0/\|\mathbf{R}_0\|$$ sono costanti; il tratto è quindi rettilineo. $$\square$$

### Carico applicato a un estremo

Se all’estremo $$S=\ell_R$$ è applicata la forza $$\mathcal{F}$$, la condizione al bordo è $$N(\ell_R)\mathbf{t}(\ell_R)=\mathcal{F}$$. Per una configurazione tesa segue

$$
N\left(\ell_{\mathrm{R}}\right)=\|\mathcal{F}\| \quad \text {e} \quad \mathbf{t}\left(\ell_{\mathrm{R}}\right)=\frac{\mathcal{F}}{\|\mathcal{F}\|}.
$$

Il filo è quindi orientato nella direzione della forza e la tensione ne uguaglia l’intensità. Se l’estremo è libero, la tensione si annulla e la condizione al bordo non determina l’orientamento locale.
All’estremo $$S=0$$ cambia il segno della condizione al bordo: $$N(0)\mathbf{t}(0)=-\mathcal{F}$$. Pertanto

$$
N(0)=\|\mathcal{F}\| \quad \text {e} \quad \mathbf{t}(0)=-\frac{\mathcal{F}}{\|\mathcal{F}\|}
$$

Il versore tangente è opposto alla forza applicata, perché l’orientamento del filo è assunto da $$S=0$$ verso $$S=\ell_R$$.

> **Proposizione 4.5 (Estremi caricati o liberi).** Sia un estremo del filo libero oppure soggetto a una forza $$\mathcal{F}$$. In una configurazione di equilibrio stabile:

1. se $$\mathcal{F}=\mathbf{0}$$, la tensione all'estremo è nulla e l'orientamento locale resta indeterminato;
2. se $$\mathcal{F}\neq\mathbf{0}$$, la tensione all'estremo vale $$\|\mathcal{F}\|$$ e il versore tangente soddisfa

$$
\mathbf{t}(0)=-\frac{\mathcal{F}}{\|\mathcal{F}\|} \quad \text {oppure} \quad \mathbf{t}(\ell_R)=\frac{\mathcal{F}}{\|\mathcal{F}\|},
$$

secondo che la forza sia applicata in $$S=0$$ oppure in $$S=\ell_R$$.

**Dimostrazione.** Le condizioni naturali agli estremi sono $$N(0)\mathbf{t}(0)=-\mathcal{F}$$ e $$N(\ell_R)\mathbf{t}(\ell_R)=\mathcal{F}$$. Se $$\mathcal{F}=\mathbf{0}$$, la stabilità $$N\geq0$$ e $$\|\mathbf{t}\|=1$$ danno $$N=0$$, senza determinare $$\mathbf{t}$$. Se $$\mathcal{F}\neq\mathbf{0}$$, prendendo la norma si ottiene $$N=\|\mathcal{F}\|$$; dividendo poi per questa quantità si ricavano le direzioni dichiarate. $$\square$$

## 4.3.3 Il problema del filo soggetto al proprio peso

Consideriamo un filo omogeneo di lunghezza naturale $$\ell_R$$ e massa lineare di riferimento $$\varrho_R$$, fissato in $$\mathbf{O}$$ all’estremo $$S=0$$, soggetto alla forza $$\mathcal{F}=\mathcal{F}_{1}\mathbf{e}_{1}+\mathcal{F}_{2}\mathbf{e}_{2}$$ all’estremo $$S=\ell_R$$ e al campo gravitazionale uniforme $$\mathbf{g}=-g\mathbf{e}_{2}$$, con $$g>0$$. Cerchiamo le configurazioni di equilibrio stabili, iniziando dal caso inestensibile.

### Caso inestensibile

Il problema ai limiti è scritto

$$
\left\{\begin{array}{l}
\left\|\frac{d \mathbf{x}}{d S}(S)\right\|=1 \quad \text {e} \quad \frac{d}{d S}\left(N \frac{d \mathbf{x}}{d S}\right)(S)=\varrho_{\mathrm{R}} g \mathbf{e}_{2}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\mathbf{x}(0)=\mathbf{0}, \quad N\left(\ell_{\mathrm{R}}\right) \frac{d \mathbf{x}}{d S}\left(\ell_{\mathrm{R}}\right)=\mathcal{F}_{1} \mathbf{e}_{1}+\mathcal{F}_{2} \mathbf{e}_{2}
\end{array}\right.
$$

Integrando l’equazione di equilibrio e imponendo la condizione al bordo in $$S=\ell_R$$ otteniamo

$$
N(S) \mathbf{x}^{\prime}(S)=\mathcal{F}_{1} \mathbf{e}_{1}+\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right) \mathbf{e}_{2}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \tag{4.4}
$$

La condizione di inestensibilità e la stabilità $$N\geq0$$ determinano lo sforzo normale:

$$
N(S)=\sqrt{\mathcal{F}_{1}^{2}+\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right)^{2}}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \tag{4.5}
$$

Consideriamo dapprima $$\mathcal{F}_{1}=0$$. Il vettore $$\mathbf{x}'(S)$$ è allora parallelo a $$\mathbf{e}_{2}$$ e la configurazione è verticale; il suo orientamento dipende da $$\mathcal{F}_{2}$$.

1. Se $$\mathcal{F}_{2}\geq\varrho_Rg\ell_R$$, la forza applicata è diretta verso l’alto e non è minore del peso del filo. Il filo è teso e le (4.4)–(4.5) danno $$\mathbf{x}'(S)=\mathbf{e}_{2}$$. L’unica soluzione è

$$
\mathbf{x}(S)=S \mathbf{e}_{2}, \quad N(S)=\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right), \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right).
$$

2. Se $$\mathcal{F}_{2}\leq0$$, la forza applicata è diretta verso il basso. Il filo è ancora ovunque teso e le (4.4)–(4.5) danno $$\mathbf{x}'(S)=-\mathbf{e}_{2}$$. L’unica soluzione è

$$
\mathbf{x}(S)=-S \mathbf{e}_{2}, \quad N(S)=\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)-\mathcal{F}_{2}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right)
$$

3. Se $$0<\mathcal{F}_{2}<\varrho_Rg\ell_R$$, la forza è diretta verso l’alto ma è minore del peso. La tensione si annulla nel solo punto $$S_{1}=\ell_R-\mathcal{F}_{2}/(\varrho_Rg)$$. Le (4.4)–(4.5) danno $$\mathbf{x}'=-\mathbf{e}_{2}$$ per $$S<S_{1}$$ e $$\mathbf{x}'=\mathbf{e}_{2}$$ per $$S>S_{1}$$: il filo scende fino a $$S_{1}$$ e poi risale. La soluzione è

$$
\left\{\begin{array}{llll}
\mathbf{x}(S)=-S \mathbf{e}_{2}, & N(S)=\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)-\mathcal{F}_{2} & \text {S} & 0<S \leq \ell_{\mathrm{R}}-\frac{\mathcal{F}_{2}}{\varrho_{\mathrm{R}} g} \\
\mathbf{x}(S)=\left(S-2 \ell_{\mathrm{R}}+2 \frac{\mathcal{F}_{2}}{\varrho_{\mathrm{R}} g}\right) \mathbf{e}_{2}, & N(S)=\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right) & \text {S} & \ell_{\mathrm{R}}-\frac{\mathcal{F}_{2}}{\varrho_{\mathrm{R}} g} \leq S<\ell_{\mathrm{R}}
\end{array}\right.
$$

Nel caso generale $$\mathcal{F}_{1}\neq0$$, lo sforzo normale non si annulla, il filo è ovunque teso e la (4.4) dà

$$
\mathbf{x}^{\prime}(S)=\frac{\mathcal{F}_{1}}{\sqrt{\mathcal{F}_{1}^{2}+\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right)^{2}}} \mathbf{e}_{1}+\frac{\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)}{\sqrt{\mathcal{F}_{1}^{2}+\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right)^{2}}} \mathbf{e}_{2}.
$$

Integrando e imponendo la condizione di fissaggio otteniamo la configurazione di equilibrio.

$$
\left\{\begin{array}{l}
x_{1}(S)=\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \operatorname{argsh}\left(\frac{\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)}{\mathcal{F}_{1}}\right)-\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \operatorname{argsh}\left(\frac{\mathcal{F}_{2}-\varrho_{\mathrm{R}} g \ell_{\mathrm{R}}}{\mathcal{F}_{1}}\right) \\
x_{2}(S)=\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \sqrt{1+\frac{\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right)^{2}}{\mathcal{F}_{1}^{2}}}-\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \sqrt{1+\frac{\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g \ell_{\mathrm{R}}\right)^{2}}{\mathcal{F}_{1}^{2}}}
\end{array}\right.
$$

Queste sono le equazioni parametriche di una catenaria.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-128.jpg)

*Figura 4.5 - Configurazioni di equilibrio del filo pesante inestensibile per diversi valori della componente orizzontale $$\mathcal{F}_{1}$$, confrontata con il peso $$\mathcal{P}=\varrho_{\mathrm{R}}g\ell_{\mathrm{R}}$$. La componente verticale vale metà del peso, $$\mathcal{F}_{2}=\mathcal{P}/2$$. Ogni curva è una catenaria.*

Per collocare l’estremità $$S=\ell_{\mathrm{R}}$$ alla distanza orizzontale $$\ell$$, con $$0<\ell<\ell_{\mathrm{R}}$$, dobbiamo applicare una forza $$\mathcal{F}$$ la cui componente verticale sia $$\mathcal{F}_{2}=\mathcal{P}/2$$. La relazione fra la componente orizzontale $$\mathcal{F}_{1}$$ e $$\ell:=x_{1}(\ell_{\mathrm{R}})$$ è

$$
\frac{\ell}{\ell_{\mathrm{R}}}=\frac{2 \mathcal{F}_{1}}{\mathcal{P}} \operatorname{argsh}\left(\frac{\mathcal{P}}{2 \mathcal{F}_{1}}\right).
$$

La distanza $$\ell$$ cresce da $$0$$ a $$\ell_{\mathrm{R}}$$ al crescere di $$\mathcal{F}_{1}$$. Una configurazione perfettamente orizzontale richiederebbe una forza infinita. Dallo sviluppo di $$\operatorname{argsh}x$$ presso $$x=0$$ segue che $$1-\ell/\ell_{\mathrm{R}}$$ è equivalente a $$\mathcal{P}^{2}/(24\mathcal{F}_{1}^{2})$$ per $$\mathcal{F}_{1}\to+\infty$$. La stessa conclusione si ricava dalla freccia in mezzeria, data da

$$
\frac{\ell}{\ell_{\mathrm{R}}}=\frac{2 \mathcal{F}_{1}}{\mathcal{P}} \operatorname{argsh}\left(\frac{\mathcal{P}}{2 \mathcal{F}_{1}}\right).
$$

La freccia in mezzeria è

$$
w:=-x_{2}\left(\ell_{\mathrm{R}} / 2\right)=\left(\sqrt{\frac{\mathcal{F}_{1}^{2}}{\mathcal{P}^{2}}+\frac{1}{4}}-\frac{\mathcal{F}_{1}}{\mathcal{P}}\right) \ell_{\mathrm{R}}.
$$

Essa decresce da $$\ell_R/2$$ a $$0$$ al crescere di $$\mathcal{F}_{1}$$ e soddisfa $$w/\ell_R\sim\mathcal{P}/(8\mathcal{F}_{1})$$ per $$\mathcal{F}_{1}\to+\infty$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-129.jpg)

*Figura 4.6 — Distanza orizzontale $$\ell$$ fra gli estremi e freccia centrale $$w$$ in funzione del rapporto $$\mathcal{F}_{1}/\mathcal{P}$$.*

### Caso estensibile

Per un filo estensibile, il problema ai limiti diventa

$$
\left\{\begin{array}{lll}
\mathbf{t}(S)=\frac{\mathbf{x}^{\prime}(S)}{\left\|\mathbf{x}^{\prime}(S)\right\|}, & \left\|\mathbf{x}^{\prime}(S)\right\|=1+\varepsilon(S), & \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\frac{d(N \mathbf{t})}{d S}(S)=\varrho_{\mathrm{R}} g \mathbf{e}_{2}, & N(S)=\mathrm{N}_{\mathrm{ex}}(\varepsilon(S)), & \forall S \in\left(0, \ell_{\mathrm{R}}\right), \\
\mathbf{x}(0)=\mathbf{0}, & N\left(\ell_{\mathrm{R}}\right) \mathbf{t}\left(\ell_{\mathrm{R}}\right)=\mathcal{F}_{1} \mathbf{e}_{1}+\mathcal{F}_{2} \mathbf{e}_{2}. &
\end{array}\right.
$$

Escludiamo i casi degeneri e assumiamo $$\mathcal{F}_{1}>0$$ e $$\mathcal{F}_{2}=\mathcal{P}/2$$. L’equazione di equilibrio e la condizione al bordo in $$S=\ell_R$$ danno

$$
N(S) \mathbf{t}(S)=\mathcal{F}_{1} \mathbf{e}_{1}+\varrho_{\mathrm{R}} g\left(S-\frac{\ell_{\mathrm{R}}}{2}\right) \mathbf{e}_{2}
$$

Da queste relazioni segue

$$
\left\{\begin{array}{l}
N(S)=\sqrt{\mathcal{F}_{1}^{2}+\varrho_{\mathrm{R}}^{2} g^{2}\left(S-\frac{\ell_{\mathrm{R}}}{2}\right)^{2}}=\mathrm{N}_{\mathrm{ex}}(\varepsilon(S)), \\
\mathbf{x}^{\prime}(S)=\frac{1+\varepsilon(S)}{\sqrt{\mathcal{F}_{1}^{2}+\varrho_{\mathrm{R}}^{2} g^{2}\left(S-\frac{\ell_{\mathrm{R}}}{2}\right)^{2}}}\left(\mathcal{F}_{1} \mathbf{e}_{1}+\varrho_{\mathrm{R}} g\left(S-\frac{\ell_{\mathrm{R}}}{2}\right) \mathbf{e}_{2}\right).
\end{array}\right.
$$

La prima equazione determina lo sforzo normale e, se la legge costitutiva è invertibile, la deformazione estensionale. Sostituendo $$\varepsilon$$ nella seconda e integrando con il vincolo in $$\mathbf{O}$$ si ottiene la configurazione. Per la legge lineare

$$
\mathrm{N}_{\mathrm{ex}}(\varepsilon)=\mathrm{EA} \varepsilon
$$

si ha $$\varepsilon(S)=N(S)/\mathrm{EA}$$ e quindi

$$
\mathbf{x}^{\prime}(S)=\frac{\mathcal{F}_{1} \mathbf{e}_{1}+\varrho_{\mathrm{R}} g\left(S-\frac{\ell_{\mathrm{R}}}{2}\right) \mathbf{e}_{2}}{\sqrt{\mathcal{F}_{1}^{2}+\varrho_{\mathrm{R}}^{2} g^{2}\left(S-\frac{\ell_{\mathrm{R}}}{2}\right)^{2}}}+\frac{\mathcal{F}_{1}}{\mathrm{EA}} \mathbf{e}_{1}+\frac{\varrho_{\mathrm{R}} g}{\mathrm{EA}}\left(S-\frac{\ell_{\mathrm{R}}}{2}\right) \mathbf{e}_{2}
$$

Il primo termine coincide con il risultato inestensibile; gli altri due sono la correzione dovuta all’estensibilità. Integrando e imponendo $$\boldsymbol{\xi}(0)=\mathbf{0}$$, la differenza fra le configurazioni estensibile e inestensibile è

$$
\boldsymbol{\xi}(S)=\frac{\mathcal{F}_{1}}{\mathrm{EA}} S \mathbf{e}_{1}-\frac{\varrho_{\mathrm{R}} g}{2 \mathrm{EA}} S\left(\ell_{\mathrm{R}}-S\right) \mathbf{e}_{2}
$$

Poiché $$a_{2}(\ell_{\mathrm{R}})=0$$, i due estremi restano sull’asse $$x_{2}=0$$ quando la reazione verticale vale metà del peso. La distanza orizzontale degli estremi e la freccia al centro sono

$$
\frac{\ell}{\ell_{\mathrm{R}}}:=\frac{x_{1}\left(\ell_{\mathrm{R}}\right)}{\ell_{\mathrm{R}}}=\frac{2 \mathcal{F}_{1}}{\mathcal{P}} \operatorname{argsh}\left(\frac{\mathcal{P}}{2 \mathcal{F}_{1}}\right)+\frac{\mathcal{F}_{1}}{\mathrm{EA}} \tag{4.6}
$$

e

$$
\frac{w}{\ell_{\mathrm{R}}}:=-\frac{x_{2}\left(\ell_{\mathrm{R}} / 2\right)}{\ell_{\mathrm{R}}}=\sqrt{\frac{\mathcal{F}_{1}^{2}}{\mathcal{P}^{2}}+\frac{1}{4}}-\frac{\mathcal{F}_{1}}{\mathcal{P}}+\frac{\mathcal{P}}{8 \mathrm{EA}} \tag{4.7}
$$

### Confronto di modelli inestensibili ed estensibili

A parità di forza applicata e peso, l’estensibilità aumenta sia la distanza orizzontale fra gli estremi sia la freccia. L’incremento di freccia dipende dal rapporto fra peso e rigidezza estensionale; l’incremento orizzontale è proporzionale alla forza applicata. Valutiamo l’importanza di questi effetti per materiali e lunghezze diversi.
Per un filo omogeneo, la densità lineare di riferimento è $$\varrho_{\mathrm{R}}=\rho_{\mathrm{m}}A$$.

$$
\varrho_{\mathrm{R}}=\rho_{\mathrm{m}} \mathrm{~A}
$$

Introduciamo la pressione caratteristica dovuta al peso proprio:

$$
p=\rho_{\mathrm{m}} g \ell_{\mathrm{R}}
$$

e lo sforzo di trazione $$\sigma=\mathcal{F}_{1}/A$$.

$$
\sigma=\frac{\mathcal{F}_{1}}{\mathrm{~A}}
$$

Al punto più basso $$\sigma$$ coincide con lo sforzo normale diviso l’area. Le grandezze geometriche diventano

$$
\frac{\ell}{\ell_{\mathrm{R}}}=\frac{2 \sigma}{p} \operatorname{argsh}\left(\frac{p}{2 \sigma}\right)+\frac{\sigma}{\mathrm{E}}, \quad \frac{w}{\ell_{\mathrm{R}}}=\sqrt{\frac{\sigma^{2}}{p^{2}}+\frac{1}{4}}-\frac{\sigma}{p}+\frac{p}{8 \mathrm{E}}.
$$

Le espressioni dipendono dai rapporti fra $$p$$, $$\sigma$$ ed $$E$$, tutte grandezze con dimensione di pressione. La prima dipende soprattutto da lunghezza e peso specifico, la seconda dal carico, la terza dal materiale.

1. **Cavi metallici.** Anche per lunghezze dell’ordine di $$100\,\mathrm{m}$$, $$p$$ è molto minore di $$E$$. Inoltre la deformazione elastica ammissibile $$\sigma/E$$ è piccola. L’allungamento dovuto all’estensibilità è quindi trascurabile e il modello inestensibile descrive bene l’equilibrio fino a carichi prossimi al limite elastico.
2. **Fili elastomerici.** Per ottenere allungamenti apprezzabili occorrono materiali capaci di grandi deformazioni, come la gomma, il cui modulo iniziale è dell’ordine di $$10^{6}\,\mathrm{Pa}$$.

a) Per un filo di gomma lungo $$1\,\mathrm{m}$$, $$p\ll E$$. Se $$\sigma$$ è dell’ordine di $$E$$, la gravità è trascurabile, il filo è quasi rettilineo e l’allungamento relativo è circa $$\sigma/E$$.
b) Per un filo di gomma lungo $$10\,\mathrm{m}$$, $$p$$ non è più trascurabile. Per mantenere gli estremi a distanza pari alla lunghezza naturale occorre uno sforzo di circa $$7\times10^{4}\,\mathrm{Pa}$$; l’allungamento è circa il $$7\%$$ e la freccia centrale circa $$1{,}73\,\mathrm{m}$$.
La tabella illustra questi ordini di grandezza per $$\rho_{\mathrm{m}}=10^{3}\,\mathrm{kg/m^{3}}$$, $$g=10\,\mathrm{m/s^{2}}$$ ed $$E=1\,\mathrm{MPa}$$.
| | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <span>$$\ell_{\mathrm{R}}$$<br>$$(\mathrm{m})$$</span> | <span>$$\sigma$$<br>$$(\mathrm{MPa})$$</span> | <span>$$p$$<br>$$(\mathrm{MPa})$$</span> | <span>$$\sigma / p$$<br>$$(1)$$</span> | <span>$$p / \mathrm{E}$$<br>$$(1)$$</span> | <span>$$\sigma / \mathrm{E}$$<br>$$(1)$$</span> | <span>$$\ell$$<br>$$(\mathrm{m})$$</span> | <span>$$w$$<br>$$(\mathrm{m})$$</span> |
| 1 | 0.016 | 0.01 | 1.6 | 0.01 | 0.016 | 1.0 | 0.0776 |
| 1 | 0.1 | 0.01 | 10 | 0.01 | 0.1 | 1.1 | 0.0137 |
| 1 | 1 | 0.01 | 100 | 0.01 | 1 | 2. | 0.0025 |
| 10 | 0.07 | 0.1 | 0.7 | 0.1 | 0.07 | 10. | 1.73 |
| 10 | 1 | 0.1 | 10 | 0.1 | 1 | 20. | 0.25 |

## 4.3.4 Il problema del filo soggetto a una forza concentrata

Consideriamo un filo inestensibile di lunghezza $$2\ell_{\mathrm{R}}$$, fissato agli estremi nei punti $$\mathbf{A}^{\prime}=-\ell_{\mathrm{R}}\cos\alpha\,\mathbf{e}_{1}$$ e $$\mathbf{A}=\ell_{\mathrm{R}}\cos\alpha\,\mathbf{e}_{1}$$, con $$\alpha\in(0,\pi/2)$$. Al punto medio è applicata la forza $$\mathcal{F}(\cos\theta\,\mathbf{e}_{1}+\sin\theta\,\mathbf{e}_{2})$$, mentre non vi sono forze distribuite. Il problema ai limiti è

$$
\left\{\begin{array}{l}
\left\|\mathbf{x}^{\prime}(S)\right\|=1, \quad N(S) \geq 0, \quad\left(N \mathbf{x}^{\prime}\right)^{\prime}(S)=\mathbf{0} \quad \forall S \in\left(0,2 \ell_{R}\right) \backslash\left\{\ell_{R}\right\} \\
\left[\!\left[ N \mathbf{x}^{\prime} \right]\!\right]\left(\ell_{R}\right)+\mathcal{F}\left(\cos \theta \mathbf{e}_{1}+\sin \theta \mathbf{e}_{2}\right)=\mathbf{0} \\
\mathbf{x}(0)=-\ell_{R} \cos \alpha \mathbf{e}_{1}, \quad \mathbf{x}\left(2 \ell_{R}\right)=\ell_{R} \cos \alpha \mathbf{e}_{1}.
\end{array}\right.
$$

Poiché le forze distribuite sono nulle, la Proposizione 4.4 si applica ai due tratti $$\mathbb{I}^{-}$$ e $$\mathbb{I}^{+}$$. In ciascun tratto teso lo sforzo normale è costante e il filo è rettilineo. La condizione di salto esclude che entrambi gli sforzi siano nulli. Restano tre casi: è teso soltanto il tratto sinistro, soltanto quello destro oppure entrambi.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-132.jpg)

*Figura 4.7 — Configurazioni di equilibrio: $$\mathbf{A}^{\prime}\mathbf{B}\mathbf{A}$$ e $$\mathbf{A}^{\prime}\mathbf{B}^{\prime}\mathbf{A}$$ con entrambi i tratti tesi; $$\mathbf{A}^{\prime}\mathbf{C}\mathbf{A}$$ e $$\mathbf{A}^{\prime}\mathbf{C}^{\prime}\mathbf{A}$$ con un solo tratto teso.*

**i) $$N^{-}>0$$, $$N^{+}=0$$.** La condizione di salto dà $$N^{-}=\mathcal{F}$$ e $$\mathbf{t}^{-}=\cos\theta\,\mathbf{e}_{1}+\sin\theta\,\mathbf{e}_{2}$$.

$$
\mathbf{x}\left(\ell_{\mathrm{R}}\right)=\ell_{\mathrm{R}}(\cos \theta-\cos \alpha) \mathbf{e}_{1}+\ell_{\mathrm{R}} \sin \theta \mathbf{e}_{2}
$$

Il punto medio coincide con $$\mathbf{C}$$ sul cerchio di centro $$\mathbf{A}^{\prime}$$ e raggio $$\ell_{\mathrm{R}}$$. Il tratto destro, rilassato ma inestensibile, può congiungere $$\mathbf{C}$$ ad $$\mathbf{A}$$ se e solo se la loro distanza non supera $$\ell_{\mathrm{R}}$$:

$$
\left\|\mathbf{x}\left(2 \ell_{\mathrm{R}}\right)-\mathbf{x}\left(\ell_{\mathrm{R}}\right)\right\|=\left\|\int_{\ell_{\mathrm{R}}}^{2 \ell_{\mathrm{R}}} \mathbf{x}^{\prime}(S) d S\right\| \leq \int_{\ell_{\mathrm{R}}}^{2 \ell_{\mathrm{R}}}\left\|\mathbf{x}^{\prime}(S)\right\| d S=\ell_{\mathrm{R}}
$$

La condizione equivale a $$\cos\theta\geq\cos\alpha$$, ossia $$\theta\in[-\alpha,\alpha]$$. Quando è soddisfatta, la configurazione costruita risolve il problema.

**ii) $$N^{-}=0$$, $$N^{+}>0$$.** Per simmetria, il tratto destro è teso con $$N^{+}=\mathcal{F}$$ e $$\mathbf{t}^{+}=-\cos\theta\,\mathbf{e}_{1}-\sin\theta\,\mathbf{e}_{2}$$.

$$
\mathbf{x}\left(\ell_{\mathrm{R}}\right)=\ell_{\mathrm{R}}(\cos \alpha+\cos \theta) \mathbf{e}_{1}+\ell_{\mathrm{R}} \sin \theta \mathbf{e}_{2}
$$

La distanza da $$\mathbf{A}^{\prime}$$ non deve superare $$\ell_{\mathrm{R}}$$, da cui $$\theta\in[\pi-\alpha,\pi+\alpha]$$.

**iii) $$N^{-}>0$$, $$N^{+}>0$$.** Entrambi i tratti sono rettilinei e il punto medio coincide con una delle due intersezioni $$\mathbf{B}$$ e $$\mathbf{B}^{\prime}$$ dei cerchi di raggio $$\ell_{\mathrm{R}}$$ centrati negli estremi.

$$
\mathbf{x}\left(\ell_{\mathrm{R}}\right)=\epsilon \ell_{\mathrm{R}} \sin \alpha \mathbf{e}_{2}, \quad \epsilon= \pm 1
$$

a) Caso $$\epsilon=+1$$. Il punto medio del filo è $$\mathbf{B}$$, con $$\alpha^{-}=\alpha$$ e $$\alpha^{+}=-\alpha$$. La condizione di salto determina le tensioni:

$$
\left(N^{-}-N^{+}\right) \cos \alpha \mathbf{e}_{1}+\left(N^{-}+N^{+}\right) \sin \alpha \mathbf{e}_{2}=\mathcal{F}\left(\cos \theta \mathbf{e}_{1}+\sin \theta \mathbf{e}_{2}\right)
$$

Proiettando lungo $$\mathbf{e}_1$$ e $$\mathbf{e}_2$$ otteniamo

$$
N^{-}=\left(\frac{\sin \theta}{\sin \alpha}+\frac{\cos \theta}{\cos \alpha}\right) \frac{\mathcal{F}}{2}, \quad N^{+}=\left(\frac{\sin \theta}{\sin \alpha}-\frac{\cos \theta}{\cos \alpha}\right) \frac{\mathcal{F}}{2}
$$

Le due tensioni sono positive se e solo se $$\theta\in(\alpha,\pi-\alpha)$$. In tale intervallo la configurazione con punto medio $$\mathbf{B}$$ è la soluzione.
b) Caso $$\epsilon=-1$$. Per simmetria il punto medio è $$\mathbf{B}'$$, con $$\alpha^{-}=-\alpha$$ e $$\alpha^{+}=\alpha$$; le tensioni sono

$$
N^{-}=\left(-\frac{\sin \theta}{\sin \alpha}+\frac{\cos \theta}{\cos \alpha}\right) \frac{\mathcal{F}}{2}, \quad N^{+}=-\left(\frac{\sin \theta}{\sin \alpha}+\frac{\cos \theta}{\cos \alpha}\right) \frac{\mathcal{F}}{2}
$$

Questa configurazione è la soluzione se $$\theta \in(\alpha-\pi,-\alpha)$$.
Riassumiamo il risultato.
Secondo la direzione della forza, il problema ammette una sola configurazione stabile oppure infinite configurazioni. La soluzione è unica quando entrambi i tratti sono tesi; quando un tratto è rilassato, la sua forma resta arbitraria. La distribuzione dello sforzo normale è comunque unica. Se entrambi i tratti sono tesi, il versore tangente è discontinuo nel punto di applicazione della forza.

## 4.3.5 Il problema delle pulegge

Consideriamo un cavo avvolto per mezzo giro attorno a una puleggia rigida di raggio $$R$$. A un estremo agisce una forza di intensità $$\mathcal{F}_{0}$$; cerchiamo l’intensità minima $$\mathcal{F}_{1}$$ da applicare all’altro estremo per mantenere l’equilibrio. Trascuriamo il peso proprio del cavo e descriviamo il contatto mediante la legge di attrito di Coulomb. Il cavo aderisce nel punto di ascissa $$s$$ finché le componenti tangenziale e normale della forza lineare di contatto soddisfano

$$
\left|f_{t}(s)\right|<\mathrm{k} f_{n}(s)
$$

dove $$k$$ è il coefficiente di attrito. Quando vale l’uguaglianza, il segno di $$f_t$$ individua il verso dello scorrimento incipiente; durante lo scorrimento la corrispondente uguaglianza resta attiva. Studiamo dapprima il cavo inestensibile e poi quello elasticamente estensibile.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-134.jpg)


*Figura 4.8 - Il cavo avvolto per mezzo giro attorno alla puleggia e le due forze applicate alle estremità.*

### Caso dei cavi inestensibili

Per le Proposizioni 4.4 e 4.5, i due tratti liberi sono rettilinei e tesi rispettivamente da $$\mathcal{F}_{0}$$ e $$\mathcal{F}_{1}$$. Poiché il cavo è inestensibile, l’ascissa curvilinea non dipende dalla tensione; poniamo $$s=0$$ nel primo punto di contatto con la puleggia.

> **Nota.** Il procedimento si estende a un angolo di avvolgimento arbitrario e a pulegge di forma diversa.

Il contatto occupa $$s\in(0,\pi R)$$. Le lunghezze dei tratti liberi non intervengono nel calcolo.
La configurazione geometrica è assegnata; resta da determinare $$N(s)$$ e le forze di contatto $$\mathbf{f}(s)$$ in modo che equilibrio e legge di Coulomb siano soddisfatti:

$$
\left\{\begin{array}{rcl}
\text {Tangenziale:} & \frac{d N}{d s}(s)+f_{t}(s)=0, & \forall s \in(0, \pi R) \\
\text {Bilancia normale:} & -\frac{N(s)}{R}+f_{n}(s)=0, & \forall s \in(0, \pi R) \\
\text {La legge del cuorno:} & \left|f_{t}(s)\right| \leq \mathrm{k} f_{n}(s), & \forall s \in(0, \pi R) \\
\text {Condizioni di limite:} & N(0)=\mathcal{F}_{1}, & N(\pi R)=\mathcal{F}_{0}
\end{array}\right\}
$$

Il segno negativo nell’equilibrio normale deriva dall’orientazione antioraria del cavo, per la quale la curvatura vale $$-1/R$$. Eliminando le forze di contatto mediante la legge di Coulomb otteniamo

$$
-\frac{\mathrm{k}}{R} N(s) \leq N^{\prime}(s) \leq \frac{\mathrm{k}}{R} N(s) \quad \forall s \in(0, \pi R)
$$

Le due disuguaglianze differenziali forniscono stime su $$N$$. Dalla prima, ponendo $$N(s)=e^{ks/R}\nu(s)$$, segue $$\nu^{\prime}\leq0$$ e quindi, usando i valori agli estremi,

$$
\mathcal{F}_{1} \geq \exp (-\mathrm{k} \pi) \mathcal{F}_{0} \tag{4.8}
$$

Dalla seconda si ottiene analogamente

$$
\mathcal{F}_{1} \leq \exp (\mathrm{k} \pi) \mathcal{F}_{0} \tag{4.9}
$$

Equilibrio e legge di Coulomb possono dunque coesistere soltanto se $$\mathcal{F}_{1}$$ appartiene all’intervallo così determinato.
I limiti sono ottimali: l’uguaglianza inferiore corrisponde a scorrimento antiorario incipiente in ogni punto; l’uguaglianza superiore a scorrimento orario incipiente.

> **Nota.** Abbiamo assunto il contatto lungo tutto il semicerchio. Un modello completo dovrebbe imporre il contatto unilaterale e ammettere il distacco del cavo; la configurazione diventerebbe allora parte delle incognite.

Le forze limite dipendono dal coefficiente di attrito e dall’angolo di avvolgimento, ma non dal raggio della puleggia.
Nei due casi limite la legge di Coulomb è attiva in ogni punto:

$$
\left\{\begin{array}{llll}
f_{t}(s)=-k f_{n}(s) & \text {e} & N(s)=\mathcal{F}_{0} \exp \mathrm{k}\left(\frac{s}{R}-\pi\right) & \forall s \in(0, \pi R)
\end{array} \quad \text {S} \mathcal{F}_{1}=\mathcal{F}_{0} \exp (-\mathrm{k} \pi) ~ 丷 \quad \text {S} \mathcal{F}_{1}=\mathcal{F}_{0} \exp (+\mathrm{k} \pi)\right. \text { }
$$

Nel primo caso il cavo può scorrere interamente in senso antiorario; nel secondo in senso orario.
Se $$\mathcal{F}_{1}$$ è strettamente interno all’intervallo, allora

$$
\exp (-\mathrm{k} \pi) \mathcal{F}_{0}<\mathcal{F}_{1}<\exp (\mathrm{k} \pi) \mathcal{F}_{0}
$$

la disuguaglianza di Coulomb è stretta su un tratto di lunghezza positiva. Inestensibilità implica che il cavo non scorre, ma la distribuzione di $$N$$ resta indeterminata entro i vincoli

$$
R\left|N^{\prime}(s)\right| \leq \mathrm{k} N(s) \quad \forall s \in(0, \pi R), \quad N(0)=\mathcal{F}_{1}, \quad N(\pi R)=\mathcal{F}_{0}
$$

che lascia un numero infinito di possibilità.
In conclusione:
Per sostenere $$\mathcal{F}_{0}$$ a un estremo occorre applicare all’altro una forza compresa fra $$\mathcal{F}_{0}e^{-k\pi}$$ e $$\mathcal{F}_{0}e^{k\pi}$$. All’interno dell’intervallo il cavo non scorre e la distribuzione di $$N$$ non è univoca. Agli estremi dell’intervallo lo scorrimento è incipiente in ogni punto e $$N$$ è determinato.

### Caso di un cavo estensibile

L’inestensibilità lascia indeterminata la distribuzione dello sforzo normale quando il cavo non scorre. Reintroduciamo quindi l’estensibilità lineare.

$$
\mathrm{N}_{\mathrm{ex}}(\varepsilon)=\mathrm{EA} \varepsilon
$$

Poiché l’attrito di Coulomb è irreversibile, la risposta dipende dalla storia di carico e il problema diventa evolutivo.
Il seguente processo di caricamento è considerato:

1. Prima del contatto con la puleggia, il cavo è teso dalle forze $$\pm\mathcal{F}_{0}\mathbf{e}_{1}$$ e si trova nello stato uniforme

$$
N=\mathcal{F}_{0}, \quad \varepsilon=\varepsilon_{0}:=\frac{\mathcal{F}_{0}}{\mathrm{EA}}.
$$

2. Il cavo viene avvolto progressivamente sulla puleggia mantenendo costante l’intensità $$\mathcal{F}_{0}$$. Alla fine forma un semicerchio e conserva lo stato uniforme $$N=\mathcal{F}_{0}$$, $$\varepsilon=\varepsilon_{0}$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-137.jpg)

*Figura 4.9 - Avvolgimento progressivo del cavo intorno alla puleggia di tensione costante.*

3. Mantenendo le direzioni delle forze, riduciamo quasi staticamente quella applicata al tratto sinistro da $$\mathcal{F}_{0}$$ a $$\mathcal{F}_{1}<\mathcal{F}_{0}$$.

Adottiamo la descrizione euleriana, con $$s$$ misurato lungo la puleggia in senso antiorario e $$\theta=s/R$$. Cerchiamo $$N_t(s)$$ e la coordinata materiale $$S_{t}(s)$$ del punto che occupa l’ascissa $$s$$ all’istante di carico $$t$$. Dalla definizione della deformazione segue il legame fra $$S_{t}$$, $$\varepsilon_t$$ e $$N_t$$.

$$
S_{t}^{\prime}(s)=\frac{1}{1+\varepsilon_{t}(s)}, \quad N_{t}(s)=\mathrm{EA} \varepsilon_{t}(s)
$$

Per le Proposizioni 4.4 e 4.5, i tratti liberi a sinistra e a destra hanno tensione e deformazione uniformi, determinate dalla forza applicata al rispettivo estremo:

$$
N_{t}(s)=\left\{\begin{array}{lll}
\mathcal{F}_{t} & \text {S} & s \leq 0 \\
\mathcal{F}_{0} & \text {S} & s \geq \pi R
\end{array}, \quad \varepsilon_{t}(s)=\left\{\begin{array}{lll}
\mathcal{F}_{t} / \mathrm{EA} & \text {S} & s \leq 0 \\
\mathcal{F}_{0} / \mathrm{EA} & \text {S} & s \geq \pi R
\end{array}\right.\right.
$$

Per la parte del cavo a contatto con la puleggia, la configurazione iniziale dà

$$
N_{0}(s)=\mathcal{F}_{0}, \quad \varepsilon_{0}(s)=\varepsilon_{0}=\frac{\mathcal{F}_{0}}{\mathrm{EA}} \quad \forall s \in(0, \pi R)
$$

La configurazione iniziale soddisfa la legge di Coulomb: la forza tangenziale di contatto è nulla e quella normale è positiva.
Per $$t\in(0,1)$$ cerchiamo un’evoluzione quasi statica con sole forze di contatto distribuite. Equilibrio, legge di Coulomb e legge costitutiva danno

$$
R\left|N_{t}^{\prime}(s)\right| \leq \mathrm{k} N_{t}(s), \quad N_{t}(s)=\mathrm{EA} \varepsilon_{t}(s) \quad \forall s \in(0, \pi R)
$$

Sforzo normale e deformazione sono continui e soddisfano

$$
N_{t}(0)=\mathcal{F}_{t}, \quad N_{t}(\pi R)=\mathcal{F}_{0}
$$

Per continuità compare una zona $$(0,\bar\theta_tR)$$ nella quale la deformazione differisce dal valore iniziale. I punti di questa zona hanno già scorso in senso antiorario. Assumiamo dunque:

> **Ipotesi di scorrimento.** All’istante $$t$$ il cavo scorre in senso antiorario su $$(0,\bar\theta_tR)$$ e aderisce sul tratto restante. La zona di scorrimento cresce con $$t$$.

La Figura 4.8 mostra in rosso la zona di scorrimento e in verde quella aderente.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-138.jpg)

Nella zona di scorrimento $$RN_t^{\prime}=kN_t$$; nella zona aderente i punti conservano lo stato iniziale. Finché $$\bar\theta_t\leq\pi$$,

$$
N_{t}(0)=\mathcal{F}_{t}, \quad R N_{t}^{\prime}(s)=\mathrm{k} N_{t}(s) \text {in}\left(0, \bar{\theta}_{t} R\right), \quad N_{t}(s)=\mathcal{F}_{0} \text {in}\left[\bar{\theta}_{t} R, \pi R\right]
$$

Da queste condizioni ricaviamo

$$
\bar{\theta}_{t}=\frac{1}{\mathrm{k}} \log \frac{\mathcal{F}_{0}}{\mathcal{F}_{t}}, \quad N_{t}(s)= \begin{cases}\mathcal{F}_{0} \exp \left(\mathrm{k}\left(s / R-\bar{\theta}_{t}\right)\right) & \text {S} s \in\left[0, \bar{\theta}_{t} R\right] \\ \mathcal{F}_{0} & \text {S} s \in\left[\bar{\theta}_{t} R, \pi R\right]\end{cases}
$$

Le formule valgono finché $$\bar\theta_t\leq\pi$$. La zona di scorrimento raggiunge l’intero semicerchio quando $$\mathcal{F}_t=\mathcal{F}_{0}e^{-k\pi}$$. Il risultato è indipendente da $$R$$ ed $$EA$$, benché l’elasticità sia necessaria per localizzare lo scorrimento.
Resta da determinare il moto dei punti materiali. La legge costitutiva e la relazione fra coordinate danno

$$
S_{t}^{\prime}(s)=\left\{\begin{array}{ll}
\frac{1}{1+\varepsilon_{0} \exp \left(\mathrm{k}\left(\frac{s}{R}-\bar{\theta}_{t}\right)\right)} & \text {S} s \in\left[0, \bar{\theta}_{t} R\right] \\
\frac{1}{1+\varepsilon_{0}} & \text {S} s \in\left[\bar{\theta}_{t} R, \pi R\right]
\end{array}.\right.
$$

Integrando e imponendo la continuità con la zona aderente otteniamo

$$
S_{t}\left(\bar{\theta}_{t} R\right)=S_{0}\left(\bar{\theta}_{t} R\right)=\frac{\bar{\theta}_{t} R}{1+\varepsilon_{0}}
$$

scegliendo $$S_{0}(0)=0$$. Una primitiva fornisce

$$
S_{t}(s)=\frac{\bar{\theta}_{t} R}{1+\varepsilon_{0}}-\frac{R}{\mathrm{k}} \log \frac{\varepsilon_{0}+\exp \left(\mathrm{k}\left(\bar{\theta}_{t}-s / R\right)\right)}{1+\varepsilon_{0}} \quad \text {S} \quad 0 \leq s \leq \bar{\theta}_{t} R
$$

Derivando rispetto a $$t$$ otteniamo

$$
\dot{x}_{3,t}(s)=\frac{\varepsilon_{0}\left(1-\exp \left(k\left(\bar{\theta}_{t}-s / R\right)\right) \dot{\bar{\theta}}_{t}\right.}{\left(1+\varepsilon_{0}\right)\left(\varepsilon_{0}+\exp \left(k\left(\bar{\theta}_{t}-s / R\right)\right)\right.}<0 \quad \text {S} \quad 0 \leq s \leq \bar{\theta}_{t} R
$$

Poiché $$\dot{x}_{3,t}(s)<0$$ nella zona di scorrimento, i punti materiali si muovono verso ascisse euleriane crescenti, cioè in senso antiorario.
Il parametro $$\varepsilon_{0}=\mathcal{F}_{0}/EA$$ misura l’estensibilità. Nel limite $$EA\to+\infty$$ esso tende a zero e $$S_{t}(s)\to s$$: si recupera il caso inestensibile e la stessa forza limite.
Durante il rilascio, la zona di scorrimento cresce dal tratto sinistro fino a occupare l’intero semicerchio quando $$\mathcal{F}_{1}=\mathcal{F}_{0}e^{-k\pi}$$. L’estensibilità determina in modo univoco sia $$N_t$$ sia lo scorrimento dei punti materiali.
Restano due questioni:

1. la soluzione è unica per il processo di carico assegnato?
2. processi di carico diversi conducono a risposte o forze limite diverse?

L’unicità dei problemi evolutivi governati dall’attrito di Coulomb è delicata. L’esercizio seguente propone una variante del processo.

> **Esercizio 4.2.** Variante del problema della puleggia. Modificare il processo di carico come segue: (i) avvolgere il cavo di mezzo giro attorno alla puleggia senza tenderlo; (ii) tendere entrambi i tratti con la stessa forza, aumentandola da zero a $$\mathcal{F}_{0}$$; (iii) ridurre progressivamente la forza sul tratto sinistro finché l’equilibrio non è più possibile.

1. Durante la fase (ii), tutto il cavo scorre: la metà sinistra in senso orario e la metà destra in senso antiorario. Al termine della fase, lo sforzo normale è

$$
N_{0}(s)=\mathcal{F}_{0} \exp \left(-\mathrm{k}\left(\frac{\pi}{2}-\left|\frac{\pi}{2}-\frac{s}{R}\right|\right)\right) \quad \text {per} \quad s \in(0, \pi R)
$$

2. Durante la fase (iii), la zona di scorrimento cresce dal tratto sinistro. Quando l’intero semicerchio scorre, la tensione sul tratto sinistro vale $$\mathcal{F}_{1}=\mathcal{F}_{0}\exp(-k\pi)$$; un ulteriore rilascio rende impossibile l’equilibrio.

## Note della lezione del 2026-10-21

Queste note completano le Sezioni 4.3.3–4.3.5 con i passaggi svolti a lezione. La notazione è quella del testo: $\ell_{\mathrm R}$ è la lunghezza del filo, $\ell:=x_1(\ell_{\mathrm R})$ la distanza orizzontale fra gli estremi, $\mathcal P=\varrho_{\mathrm R}g\ell_{\mathrm R}$ il peso del filo.

### Equazione cartesiana della catenaria (complemento alla Sezione 4.3.3)

Consideriamo il filo pesante inestensibile della Sezione 4.3.3 e poniamo

$$
V(S):=\mathcal{F}_2-\varrho_{\mathrm R}\,g\,(\ell_{\mathrm R}-S),\qquad S\in(0,\ell_{\mathrm R}).
$$

Per le (4.4)–(4.5) si ha $N\mathbf x^{\prime}=\mathcal F_1\mathbf e_1+V\mathbf e_2$ e $N=\sqrt{\mathcal F_1^2+V^2}$; inoltre $V^{\prime}=\varrho_{\mathrm R}g$. La componente orizzontale $\mathcal F_1$ della forza interna è costante, perché sul filo non agiscono carichi orizzontali; $V(S)$ è la forza verticale applicata all'estremo meno il peso del tratto $(S,\ell_{\mathrm R})$.

> **Proposizione (la catenaria come grafico).** Nelle ipotesi della Sezione 4.3.3, sia $\mathcal F_1\gt 0$ e sia $a:=\mathcal F_1/(\varrho_{\mathrm R}g)$. Allora valgono le proprietà seguenti.

1. La funzione $S\mapsto x_1(S)$ è strettamente crescente; la configurazione è quindi il grafico $x_2=y(x_1)$ di una funzione $y$ definita per $x_1\in(0,\ell)$, con $\ell=x_1(\ell_{\mathrm R})\gt 0$.
2. Se $x_1=x_1(S)$, la pendenza è $y^{\prime}(x_1)=V(S)/\mathcal F_1$.
3. La funzione $y$ soddisfa l'equazione della catenaria, prima relazione qui sotto.
4. Esistono costanti $b,c\in\mathbb R$ per le quali $y$ e lo sforzo normale hanno le espressioni della seconda riga qui sotto.

$$
\begin{aligned}
&\mathcal{F}_1\,y^{\prime\prime}(x_1)=\varrho_{\mathrm R}\,g\,\sqrt{1+y^{\prime}(x_1)^2},\\
&y(x_1)=a\cosh\frac{x_1-b}{a}+c,\qquad N=\mathcal{F}_1\cosh\frac{x_1-b}{a}.
\end{aligned}
$$

**Dimostrazione.** Poiché $N\ge\mathcal F_1\gt 0$, la componente lungo $\mathbf e_1$ della relazione $N\mathbf x^{\prime}=\mathcal F_1\mathbf e_1+V\mathbf e_2$ dà $x_1^{\prime}(S)=\mathcal F_1/N(S)\gt 0$. Dunque $x_1$ è strettamente crescente, con $x_1(0)=0$, e ammette inversa derivabile $x_1\mapsto S(x_1)$ con $dS/dx_1=N/\mathcal F_1$. Ponendo $y(x_1):=x_2(S(x_1))$ si ottiene il punto 1. Per la regola della catena,

$$
y^{\prime}(x_1)=\frac{dx_2}{dS}\,\frac{dS}{dx_1}=\frac{V}{N}\,\frac{N}{\mathcal{F}_1}=\frac{V(S(x_1))}{\mathcal{F}_1},
$$

che è il punto 2. Derivando ancora e usando $V^{\prime}=\varrho_{\mathrm R}g$,

$$
y^{\prime\prime}(x_1)=\frac{1}{\mathcal{F}_1}\,\frac{dV}{dS}\,\frac{dS}{dx_1}=\frac{\varrho_{\mathrm R}\,g}{\mathcal{F}_1}\,\frac{N}{\mathcal{F}_1}
=\frac{\varrho_{\mathrm R}\,g}{\mathcal{F}_1}\sqrt{1+\frac{V^2}{\mathcal{F}_1^2}}=\frac{\varrho_{\mathrm R}\,g}{\mathcal{F}_1}\sqrt{1+y^{\prime}(x_1)^2},
$$

che è il punto 3. Posto $z=y^{\prime}$, l'equazione si scrive $z^{\prime}/\sqrt{1+z^2}=1/a$. Poiché $\frac{d}{dx_1}\operatorname{argsh}z=z^{\prime}/\sqrt{1+z^2}$, esiste $b$ tale che $\operatorname{argsh}y^{\prime}(x_1)=(x_1-b)/a$, cioè $y^{\prime}(x_1)=\sinh((x_1-b)/a)$; una seconda integrazione dà $y$ con una costante $c$. Infine $N=\mathcal F_1\sqrt{1+V^2/\mathcal F_1^2}=\mathcal F_1\sqrt{1+y^{\prime 2}}=\mathcal F_1\cosh((x_1-b)/a)$. $\square$

> **Osservazione (significato delle costanti).** Le costanti $b$ e $c$ si interpretano geometricamente e si determinano con i dati in $S=0$.

Si ha $y^{\prime}(b)=0$: se $b\in(0,\ell)$, $b$ è l'ascissa del punto più basso, dove la tangente è orizzontale, $V=0$ e $S=\ell_{\mathrm R}-\mathcal F_2/(\varrho_{\mathrm R}g)$. Ciò accade se e solo se $0\lt\mathcal F_2\lt\mathcal P$; altrimenti $V$ non si annulla in $(0,\ell_{\mathrm R})$ e $y$ è monotona. La quota del punto $x_1=b$ è $a+c$. Dai dati $y(0)=0$ e $y^{\prime}(0)=V(0)/\mathcal F_1=(\mathcal F_2-\mathcal P)/\mathcal F_1$ si ricavano

$$
\sinh\Bigl(-\frac{b}{a}\Bigr)=\frac{\mathcal{F}_2-\mathcal{P}}{\mathcal{F}_1},\qquad c=-a\cosh\frac{b}{a}.
$$

Con questa scelta di $b$ la relazione $\operatorname{argsh}(V(S)/\mathcal F_1)=(x_1(S)-b)/a$ coincide con l'espressione parametrica di $x_1(S)$ della Sezione 4.3.3. Poiché $y^{\prime\prime}\gt 0$, la curva è convessa; la tensione $N$ è minima, pari a $\mathcal F_1$, dove $y^{\prime}=0$. Il termine $\varrho_{\mathrm R}g\sqrt{1+y^{\prime 2}}$ è il peso del filo per unità di lunghezza **orizzontale**, equilibrato dalla variazione $dV/dx_1=\mathcal F_1y^{\prime\prime}$ della componente verticale della forza interna.

> **Corollario (catenaria con estremi alla stessa quota).** Nelle ipotesi della proposizione valgono le affermazioni seguenti.

1. Se $x_2(\ell_{\mathrm R})=0$, allora $b=\ell/2$, $\ell_{\mathrm R}=2a\sinh(\ell/(2a))$ e $\mathcal F_2=\mathcal P/2$; il punto più basso è il punto materiale $S=\ell_{\mathrm R}/2$.
2. Viceversa, se $\mathcal F_2=\mathcal P/2$, allora $x_2(\ell_{\mathrm R})=0$.
3. In questo caso la configurazione, la distanza fra gli estremi e la freccia $w:=-y(\ell/2)$ sono

$$
y(x_1)=a\Bigl[\cosh\frac{x_1-\ell/2}{a}-\cosh\frac{\ell}{2a}\Bigr],\qquad
\frac{\ell}{\ell_{\mathrm R}}=\frac{2\mathcal{F}_1}{\mathcal{P}}\operatorname{argsh}\Bigl(\frac{\mathcal{P}}{2\mathcal{F}_1}\Bigr),\qquad
\frac{w}{\ell_{\mathrm R}}=\sqrt{\frac{\mathcal{F}_1^2}{\mathcal{P}^2}+\frac14}-\frac{\mathcal{F}_1}{\mathcal{P}} .
$$

**Dimostrazione.** *Punto 1.* Da $y(\ell)=y(0)$ segue $\cosh((\ell-b)/a)=\cosh(b/a)$. Il coseno iperbolico è pari e strettamente crescente su $[0,+\infty)$, quindi $\ell-b=b$ oppure $\ell-b=-b$; la seconda possibilità darebbe $\ell=0$, esclusa dal punto 1 della proposizione. Dunque $b=\ell/2$. Poiché il filo è inestensibile, la sua lunghezza è la lunghezza d'arco del grafico; con il cambiamento di variabile $S\mapsto x_1$ e $dS/dx_1=N/\mathcal F_1=\sqrt{1+y^{\prime 2}}$ si ottiene

$$
\ell_{\mathrm R}=\int_0^{\ell}\sqrt{1+y^{\prime}(x_1)^2}\,dx_1=\int_0^{\ell}\cosh\frac{x_1-\ell/2}{a}\,dx_1=2a\sinh\frac{\ell}{2a},
$$

perché il seno iperbolico è dispari. All'estremo $S=\ell_{\mathrm R}$ il punto 2 della proposizione dà $\mathcal F_2=V(\ell_{\mathrm R})=\mathcal F_1y^{\prime}(\ell)=\mathcal F_1\sinh(\ell/(2a))=\mathcal F_1\ell_{\mathrm R}/(2a)=\varrho_{\mathrm R}g\ell_{\mathrm R}/2=\mathcal P/2$. Il punto più basso corrisponde a $V=0$, cioè a $S=\ell_{\mathrm R}-\mathcal F_2/(\varrho_{\mathrm R}g)=\ell_{\mathrm R}/2$.

*Punto 2.* Se $\mathcal F_2=\mathcal P/2$, allora $V(S)=\varrho_{\mathrm R}g(S-\ell_{\mathrm R}/2)$ cambia segno sotto la simmetria $S\mapsto\ell_{\mathrm R}-S$, mentre $N=\sqrt{\mathcal F_1^2+V^2}$ resta invariato. Poiché $x_2(0)=0$ e $x_2^{\prime}=V/N$, si ha $x_2(\ell_{\mathrm R})=\int_0^{\ell_{\mathrm R}}V/N\,dS=0$.

*Punto 3.* Da $y(0)=0$ e $b=\ell/2$ segue $c=-a\cosh(\ell/(2a))$. Invertendo $\ell_{\mathrm R}=2a\sinh(\ell/(2a))$ si ha $\ell=2a\operatorname{argsh}(\ell_{\mathrm R}/(2a))$, e $a/\ell_{\mathrm R}=\mathcal F_1/\mathcal P$ dà la distanza relativa. Infine $w=a[\cosh(\ell/(2a))-1]$; usando $\cosh u=\sqrt{1+\sinh^2u}$ e $\sinh(\ell/(2a))=\ell_{\mathrm R}/(2a)$ si ottiene $w=\sqrt{a^2+\ell_{\mathrm R}^2/4}-a$, da cui la freccia relativa. $\square$

Le formule del punto 3 coincidono con quelle della Sezione 4.3.3; il punto 2 è l'impostazione del testo, nella quale si assegna $\mathcal F_2=\mathcal P/2$.

> **Osservazione (casi limite).** Il comportamento per trazione orizzontale molto grande o molto piccola si legge sulle formule del corollario.

Per $\mathcal F_1\to+\infty$ poniamo $z=\mathcal P/(2\mathcal F_1)\to 0$. Da $\operatorname{argsh}z=z-z^3/6+O(z^5)$ e da $\sqrt{1+u}=1+u/2+O(u^2)$ si ottiene

$$
\frac{\ell}{\ell_{\mathrm R}}=\frac{\operatorname{argsh}z}{z}=1-\frac{z^2}{6}+O(z^4),
\qquad
1-\frac{\ell}{\ell_{\mathrm R}}\sim\frac{\mathcal{P}^2}{24\,\mathcal{F}_1^2},
\qquad
\frac{w}{\ell_{\mathrm R}}=\frac{\mathcal{F}_1}{\mathcal{P}}\Bigl[\sqrt{1+\frac{\mathcal{P}^2}{4\mathcal{F}_1^2}}-1\Bigr]\sim\frac{\mathcal{P}}{8\,\mathcal{F}_1}.
$$

La freccia decresce come $1/\mathcal F_1$, il difetto di distanza come $1/\mathcal F_1^2$: la configurazione orizzontale non è raggiunta con una forza finita. Per $\mathcal F_1\to 0^+$ si ha invece $\ell/\ell_{\mathrm R}\to 0$ e $w/\ell_{\mathrm R}\to 1/2$: il filo si ripiega a metà, come nel caso 3 della Sezione 4.3.3 con $\mathcal F_2=\mathcal P/2$, per il quale il punto di inversione è $S_1=\ell_{\mathrm R}/2$.

### Tensioni del filo con forza concentrata (complemento alla Sezione 4.3.4)

Nella Sezione 4.3.4 gli angoli $\theta$ sono intesi modulo $2\pi$ e $\alpha\in(0,\pi/2)$.

> **Lemma (condizione di ammissibilità del caso i).** Sia $\mathbf C=\mathbf A^{\prime}+\ell_{\mathrm R}(\cos\theta\,\mathbf e_1+\sin\theta\,\mathbf e_2)$ il punto medio del caso i. Allora

$$
\Vert\mathbf{A}-\mathbf{C}\Vert^2=\ell_{\mathrm R}^2\bigl[1+4\cos\alpha\,(\cos\alpha-\cos\theta)\bigr],
$$

e quindi $\Vert\mathbf A-\mathbf C\Vert\le\ell_{\mathrm R}$ se e solo se $\cos\theta\ge\cos\alpha$, cioè $\theta\in[-\alpha,\alpha]$.

**Dimostrazione.** Si ha $\mathbf A-\mathbf C=\ell_{\mathrm R}\bigl[(2\cos\alpha-\cos\theta)\mathbf e_1-\sin\theta\,\mathbf e_2\bigr]$, quindi $\Vert\mathbf A-\mathbf C\Vert^2=\ell_{\mathrm R}^2\bigl[4\cos^2\alpha-4\cos\alpha\cos\theta+1\bigr]$, che è l'espressione indicata. Poiché $\cos\alpha\gt 0$, la disuguaglianza $\Vert\mathbf A-\mathbf C\Vert\le\ell_{\mathrm R}$ equivale a $\cos\alpha-\cos\theta\le 0$. $\square$

> **Lemma (tensioni del caso iii).** Nel caso iii, con punto medio in $\mathbf B$ ($\epsilon=+1$), le tensioni sono

$$
N^{-}=\mathcal{F}\,\frac{\sin(\theta+\alpha)}{\sin 2\alpha},\qquad N^{+}=\mathcal{F}\,\frac{\sin(\theta-\alpha)}{\sin 2\alpha},
$$

entrambe positive se e solo se $\theta\in(\alpha,\pi-\alpha)$. Con punto medio in $\mathbf B^{\prime}$ ($\epsilon=-1$) sono

$$
N^{-}=\mathcal{F}\,\frac{\sin(\alpha-\theta)}{\sin 2\alpha},\qquad N^{+}=-\mathcal{F}\,\frac{\sin(\theta+\alpha)}{\sin 2\alpha},
$$

entrambe positive se e solo se $\theta\in(\alpha-\pi,-\alpha)$.

**Dimostrazione.** Si riducono a denominatore comune le espressioni della Sezione 4.3.4 e si usano $\sin(\theta\pm\alpha)=\sin\theta\cos\alpha\pm\cos\theta\sin\alpha$ e $2\sin\alpha\cos\alpha=\sin 2\alpha$. Per esempio, nel caso $\mathbf B$,

$$
N^{-}=\frac{\mathcal{F}}{2}\Bigl(\frac{\sin\theta}{\sin\alpha}+\frac{\cos\theta}{\cos\alpha}\Bigr)=\mathcal{F}\,\frac{\sin\theta\cos\alpha+\cos\theta\sin\alpha}{2\sin\alpha\cos\alpha}=\mathcal{F}\,\frac{\sin(\theta+\alpha)}{\sin 2\alpha}.
$$

Gli altri tre casi sono analoghi. Poiché $\sin 2\alpha\gt 0$, nel caso $\mathbf B$ la positività equivale a $\sin(\theta+\alpha)\gt 0$ e $\sin(\theta-\alpha)\gt 0$; con $\theta\in(-\pi,\pi]$ ciò dà $\theta\in(-\alpha,\pi-\alpha)\cap(\alpha,\pi+\alpha)=(\alpha,\pi-\alpha)$. Nel caso $\mathbf B^{\prime}$ la positività equivale a $\sin(\alpha-\theta)\gt 0$ e $\sin(\theta+\alpha)\lt 0$, cioè a $\theta\in(\alpha-\pi,\alpha)\cap(-\pi-\alpha,-\alpha)=(\alpha-\pi,-\alpha)$. $\square$

> **Osservazione (classificazione completa).** I quattro intervalli di direzioni ricoprono, senza sovrapporsi, tutte le direzioni $\theta$ modulo $2\pi$.

| Direzione $\theta$ | Tratti tesi | Punto medio | Configurazioni |
| --- | --- | --- | --- |
| $[-\alpha,\alpha]$ | solo il sinistro | $\mathbf C$ | infinite |
| $(\alpha,\pi-\alpha)$ | entrambi | $\mathbf B$ | una |
| $[\pi-\alpha,\pi+\alpha]$ | solo il destro | $\mathbf C^{\prime}$ | infinite |
| $(\alpha-\pi,-\alpha)$ | entrambi | $\mathbf B^{\prime}$ | una |

In ogni caso la distribuzione dello sforzo normale è unica; non lo è la forma del tratto scarico. Quando entrambi i tratti sono tesi, il versore tangente è discontinuo nel punto di applicazione della forza.

### Limite di aderenza sulla puleggia (complemento alla Sezione 4.3.5)

> **Proposizione (intervallo delle forze ammissibili).** Sia $N$ continuo su $[0,\pi R]$, derivabile in $(0,\pi R)$ e strettamente positivo, con $R\,\lvert N^{\prime}(s)\rvert\le k\,N(s)$ in $(0,\pi R)$, $N(0)=\mathcal F_1$ e $N(\pi R)=\mathcal F_0$. Allora

$$
\mathcal{F}_0\,e^{-k\pi}\le\mathcal{F}_1\le\mathcal{F}_0\,e^{k\pi}.
$$

**Dimostrazione.** Poiché $N\gt 0$, la funzione $\log N$ è derivabile e la disuguaglianza di Coulomb, divisa per $RN$, dà

$$
-\frac{k}{R}\le\frac{N^{\prime}(s)}{N(s)}=\frac{d}{ds}\log N(s)\le\frac{k}{R}.
$$

Integrando su $(0,\pi R)$ si ottiene $-k\pi\le\log(\mathcal F_0/\mathcal F_1)\le k\pi$, e passando all'esponenziale $e^{-k\pi}\le\mathcal F_0/\mathcal F_1\le e^{k\pi}$, che equivale alla tesi. $\square$

È la stessa conclusione delle (4.8)–(4.9), ottenuta qui senza il cambiamento di funzione $N=e^{ks/R}\nu$. Il limite non dipende dal raggio $R$. Se inoltre $N^{\prime}$ è continua, l'uguaglianza $\mathcal F_1=\mathcal F_0e^{-k\pi}$ richiede che la funzione continua e non negativa $k/R-(\log N)^{\prime}$ abbia integrale nullo, quindi sia nulla: allora $RN^{\prime}=kN$, $f_t=-kf_n$ e $N(s)=\mathcal F_0\exp[k(s/R-\pi)]$ su tutto il contatto, come nel testo. Questo è il caso limite, non la distribuzione di tensione in ogni equilibrio.

> **Osservazione (confronto fra cavo inestensibile e cavo elastico).** Il confronto riassume le conclusioni della Sezione 4.3.5 per il processo di caricamento ivi considerato.

| | Cavo inestensibile | Cavo elastico, $N=EA\,\varepsilon$ |
| --- | --- | --- |
| Regime di aderenza | $N$ non univocamente determinato | $N$ determinato dalla storia del carico |
| Al diminuire della forza | nessuno scorrimento fino al limite | zona di scorrimento crescente |
| Forza limite | $\mathcal F_0e^{-k\pi}$ | $\mathcal F_0e^{-k\pi}$ |

Il modello elastico rimuove l'indeterminazione della tensione per il processo studiato, senza cambiare la forza limite; per processi diversi la risposta può cambiare (Esercizio 4.2).

---

[← 4.2 Statica dei mezzi rigidi](4-2-statica-dei-mezzi-rigidi.md) · [Indice](../README.md) · [4.4 Statica delle barre inflessibili o non flesse →](4-4-statica-delle-barre-inflessibili-o-non-flesse.md)

