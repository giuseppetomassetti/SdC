---
title: "4.1 Il problema ai limiti"
versione: 2
stato: revisione editoriale completa
---

# 4.1 Il problema ai limiti

[Convenzioni di notazione](../concordanza-notazione.md)

[← 3.4 Comportamento anelastico](../capitolo-3/3-4-comportamento-anelastico.md) · [Indice](../README.md) · [4.2 Statica dei mezzi rigidi →](4-2-statica-dei-mezzi-rigidi.md)

---

## Orientamento

La sezione formula il problema statico per un mezzo curvilineo. Distinguiamo le condizioni cinematiche dalle condizioni statiche, esaminiamo le principali forze esterne e raccogliamo infine equazioni, condizioni al contorno e relazioni costitutive in un unico sistema.

**Contenuti**

- 4.1.1 Le condizioni ai limiti
- Condizione di incastro
- Condizione di vincolo con rotazione libera
- Condizione di contatto con scorrimento e rotazione liberi (appoggio semplice)
- Condizione di estremità caricata e libera di spostarsi
- Altre condizioni ai limiti
- 4.1.2 Le forze esterne
- Conservazione della massa
- Forze di massa e forze lineari associate
- Forze distribuite di contatto
- 4.1.3 Formulazione generale di un problema di statica

Per formulare il problema ai limiti, supporremo che sia data la configurazione di riferimento del mezzo curvilineo $$S \mapsto \mathbf{x}_{\mathrm{R}}(S)$$. Salvo indicazione contraria, la configurazione di equilibrio cercata e tutte le forze interne sono parametrizzate rispetto all'ascissa curvilinea di riferimento $$S$$:

$$
S \mapsto \mathbf{x}(S), \quad S \mapsto \mathbf{R}(S)=N(S) \mathbf{t}(S)+T(S) \mathbf{n}(S), \quad S \mapsto M(S).
$$

Per le forze distribuite ragioneremo per unità di lunghezza della configurazione di riferimento e le densità lineari associate saranno indicate con il pedice $${}_{\mathrm{R}}$$. Così le forze e i momenti lineari diventano

$$
\mathbf{f}_{\mathrm{R}}(S)=\mathrm{s}^{\prime}(S) \mathbf{f} \circ \mathrm{s}(S)=(1+\varepsilon(S)) \mathbf{f} \circ \mathrm{s}(S), \quad m_{\mathrm{R}}(S)=\mathrm{s}^{\prime}(S) m \circ \mathrm{s}(S)=(1+\varepsilon(S)) m \circ \mathrm{s}(S).
$$

Nei capitoli precedenti abbiamo introdotto la geometria e le deformazioni, le azioni interne ed esterne, le equazioni di equilibrio e le relazioni costitutive. Per formulare il problema ai limiti dobbiamo ora distinguere i dati dalle incognite. In particolare dobbiamo precisare:

1. le condizioni al contorno: cosa si può imporre alle estremità di un mezzo curvilineo?
1. le forze esterne: da cosa dipendono in relazione alla configurazione del mezzo curvilineo?

## 4.1.1 Le condizioni ai limiti

Nel capitolo 2 abbiamo introdotto le forze esercitate dall’esterno sulle estremità di un mezzo curvilineo aperto e avevamo allora considerato che fossero note, così come la configurazione di equilibrio, al fine di scrivere le equazioni di equilibrio locali che le forze interne dovevano rispettare. Ora si tratta di precisare cosa è dato e cosa invece deve essere determinato. Infatti, quando si incastra un’asta in un muro ritenuto rigido e fisso, si assegna la posizione e l’orientamento dell’asta nell’estremità incastrata, mentre però non si possono conoscere a priori le forze che il muro eserciterà sull’asta. Tali reazioni dipenderanno dalla configurazione di equilibrio dell’asta (che si tratta appunto di trovare) e saranno note solo una volta che il problema statico sia completamente risolto. Queste reazioni, essendo sconosciute, non appariranno quindi nella formulazione del problema ai limiti; compariranno invece i dati geometrici relativi all’incastro. Questa regola euristica $${}^{1}$$ è generale e vale per tutte le condizioni ai limiti che incontreremo. Enunciamola come riferimento.

> **Criterio 4.1 (Dualità nelle condizioni al contorno).** A una stessa estremità non assegniamo contemporaneamente una forza e la posizione coniugata, né un momento e l’orientamento coniugato. La grandezza non assegnata si determina risolvendo il problema statico. Le coppie duali sono

$$
\binom{\mathbf{R}}{M} \longleftrightarrow\left(\begin{array}{ccc}
\mathbf{x} & \text{ oppure } & \boldsymbol{\xi} \\
\alpha & \text{ oppure } & \omega
\end{array}\right) \quad \text{ oppure } \quad\left(\begin{array}{c}
N \\
T \\
M
\end{array}\right) \longleftrightarrow\left(\begin{array}{c}
u \\
w \\
\omega
\end{array}\right)
$$

In ciascuna estremità assegniamo tre condizioni scalari, scegliendo una sola grandezza per ciascuna coppia duale.

### Condizione di incastro

> **Definizione 4.2 (Condizioni al contorno in caso di incastro).**

1. Quando l’estremità $$S=0$$ è incastrata nel punto $$\mathbf{x}_{0}$$ secondo la direzione $$\mathbf{t}_{0}=\cos \alpha_{0}\,\mathbf{e}_{1}+\sin \alpha_{0}\,\mathbf{e}_{2}$$, la condizione al contorno si scrive

$$
\mathbf{x}(0)=\mathbf{x}_{0}, \quad \alpha(0)=\alpha_{0}.
$$

1. Quando l’estremità $$S=\ell_{R}$$ è incastrata nel punto $$\mathbf{x}_{1}$$ secondo la direzione $$\mathbf{t}_{1}=\cos \alpha_1\,\mathbf{e}_{1}+\sin \alpha_1\,\mathbf{e}_{2}$$, la condizione al contorno si scrive

$$
\mathbf{x}\left(\ell_{R}\right)=\mathbf{x}_{1}, \quad \alpha(\ell_{R})=\alpha_1.
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-105.jpg)


La condizione di incastro riguarda la configurazione di equilibrio. Non richiediamo quindi che $$\mathbf{x}_{\mathrm{R}}(0)=\mathbf{x}_{0}$$ o che $$\alpha_{\mathrm{R}}(0)=\alpha_{0}$$. Il vettore spostamento e la rotazione soddisfano

$$
\boldsymbol{\xi}(0)=\mathbf{x}_{0}-\mathbf{x}_{\mathrm{R}}(0), \quad \omega(0)=\alpha_{0}-\alpha_{\mathrm{R}}(0)
$$

### Condizione di vincolo con rotazione libera

> **Definizione 4.3 (Condizioni al contorno per un vincolo con rotazione libera).** Quando l’estremità $$S=0$$ oppure l’estremità $$S=\ell_{R}$$ è fissata nel punto $$\mathbf{x}_{0}$$ tramite una cerniera perfetta che lascia libera la rotazione, la condizione al contorno si scrive

$$
\mathbf{x}(0 \text{ oppure } \ell_{R}) = \mathbf{x}_{0}, \quad M(0 \text{ oppure } \ell_{R})=0
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-106%281%29.jpg)

### Condizione di contatto con scorrimento e rotazione liberi (appoggio semplice)

> **Definizione 4.4 (Condizioni al contorno per contatto con scorrimento e rotazione liberi, detta anche condizione di semplice appoggio).** L’estremità $$S=0$$ oppure $$S=\ell_{R}$$ è costretta a trovarsi su una curva $$s \mapsto \mathbf{x}_{c}(s)$$ assegnata del piano ($$\mathbf{e}_{1}, \mathbf{e}_{2}$$), senza però che il punto di contatto sia fissato a priori. Il mezzo continuo può quindi scorrere su questa curva e ruotare liberamente, la componente della forza interna lungo la tangente alla curva di appoggio è nulla così come il momento flettente. La condizione al contorno si scrive dunque

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-106%282%29.jpg)

$$
\left\{
\begin{array}{l}
\exists s_{0}: \mathbf{x}(0 \text{ oppure } \ell_{R}) = \mathbf{x}_{c}(s_{0}),\quad \mathbf{R}(0 \text{ oppure } \ell_{R}) \cdot \mathbf{x}_{c}'(s_{0}) = 0,\\
M(0 \text{ oppure } \ell_{R}) = 0
\end{array}
\right.
$$

Nel caso particolare in cui la curva di contatto sia una retta di vettore direttore $$\mathbf{t}_{c}$$, allora $$\mathbf{x}_{c}(s)=a\,\mathbf{e}_{3} \wedge \mathbf{t}_{c} + s\,\mathbf{t}_{c}$$, dove $$a$$ è una costante, e la condizione diventa
$$\mathbf{t}_{c} \mathbin{\wedge_2} \mathbf{x}(0 \ \\mathrm{oppure}\ \ell_{R}) = a, \quad \mathbf{R}(0 \ \\mathrm{oppure}\ \ell_{R}) \cdot \mathbf{t}_{c}=0, \quad M(0\ \\mathrm{oppure}\ \ell_{R})=0$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-106.jpg)

Il parametro di contatto $$s_{0}$$ è un'ulteriore incognita del problema ai limiti.

### Condizione di estremità caricata e libera di spostarsi

> **Definizione 4.5 (Condizioni al contorno per un'estremità caricata).**

1. Quando l’estremità $$S=0$$ è sottoposta a forze $$\mathcal{F}_{0}$$ e $$\mathcal{M}_{0}$$ assegnate, la condizione al contorno si scrive

$$
\mathbf{R}(0)=-\mathcal{F}_{0}, \quad M(0)=-\mathcal{M}_{0}
$$

1. Quando l’estremità $$S=\ell_{R}$$ è sottoposta a forze $$\mathcal{F}_{1}$$ e $$\mathcal{M}_{1}$$ assegnate, la condizione al contorno si scrive

$$
\mathbf{R}\left(\ell_{R}\right)=\mathcal{F}_{1}, \quad M\left(\ell_{R}\right)=\mathcal{M}_{1}
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-107.jpg)

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-107%281%29.jpg)

In questo caso, l’estremità considerata è libera di muoversi e orientarsi; nessuna condizione concerne la cinematica.

### Altre condizioni ai limiti

Le quattro condizioni precedenti sono le più comuni. Consideriamo inoltre un appoggio elastico e un contatto unilaterale.

1. Condizione di appoggio elastico. Nelle condizioni di incastro, di vincolo o di semplice appoggio descritte sopra, l’oggetto su cui il mezzo curvilineo era fissato o appoggiato era implicitamente considerato rigido. Questa è ovviamente una schematizzazione che ha il vantaggio di semplificare la scrittura delle condizioni ai limiti e che risulta ragionevole in molte situazioni pratiche. Tuttavia, può essere necessario abbandonare questa ipotesi di rigidezza per descrivere meglio l'interazione tra il mezzo continuo e l’oggetto di contatto. Ad esempio, si può sostituire la condizione di incastro in $$S=\ell_{\mathrm{R}}$$ con la seguente, detta di appoggio elastico:

$$
\mathbf{R}\left(\ell_{\mathrm{R}}\right)=-k\left(\mathbf{x}\left(\ell_{\mathrm{R}}\right)-\mathbf{x}_{1}\right), \quad M\left(\ell_{\mathrm{R}}\right)=-c\left(\alpha\left(\ell_{\mathrm{R}}\right)-\alpha_1\right), \quad\mathrm{(condizione\ di\ appoggio\ elastico\ in\ } S=\ell_{\mathrm{R}})
$$

dove $$k$$ e $$c$$ sono costanti di rigidezza caratteristiche dell’appoggio, da determinare sperimentalmente. L’appoggio svolge il ruolo di una molla esercitando una forza o un momento di richiamo proporzionale allo scostamento dalla posizione o orientamento di riferimento, indicati da $$\mathbf{x}_{1}$$ e $$\alpha_1$$. Si vede che, al tendere di $$k$$ e $$c$$ all’infinito, si ritorna alla condizione di incastro; al tendere invece di $$k$$ e $$c$$ a zero si ottengono le condizioni di estremità libera (con forze esterne nulle). Al tendere di $$k$$ e $$c$$ all'infinito recuperiamo l'incastro; al tendere di $$k$$ e $$c$$ a zero recuperiamo un'estremità libera non caricata. Le relazioni possono essere sostituite da leggi elastiche non lineari.

1. Condizione di contatto unilaterale. Un vincolo unilaterale impone che l'estremità rimanga nel semipiano ammissibile delimitato dalla retta di contatto. Se $$\mathbf{t}_{c}$$ è il versore tangente e $$\mathbf{n}_{c}=\mathbf{e}_{3}\wedge\mathbf{t}_{c}$$ il versore normale uscente, la retta ha parametrizzazione $$\mathbf{x}_{c}(s)=a\,\mathbf{n}_{c}+s\,\mathbf{t}_{c}$$ e il semipiano ammissibile è

$$
\mathrm{semipiano\ ammissibile}: \quad\left\{\mathbf{x} \in \mathbb{R}^2: \mathbf{x} \cdot \mathbf{n}_c \geq a\right\}.
$$

La condizione cinematica di non compenetrazione si scrive

$$
\mathrm{condizione\ di\ non\ compenetrazione}: \quad \mathbf{x}(0) \cdot \mathbf{n}_c \geq a.
$$

Se il contatto non è attivo, l'estremità è libera e non caricata:

$$
\mathrm{assenza\ di\ contatto}: \quad \mathbf{x}(0) \cdot \mathbf{n}_{c}>a, \quad \mathbf{R}(0)=\mathbf{0}, \quad M(0)=0.
$$

Quando il contatto è attivo, l'assenza di attrito annulla la componente tangenziale della reazione. L'assenza di coesione consente al vincolo di spingere il mezzo, ma non di attrarlo. Pertanto la reazione esterna è $$\mathcal{F}_0=\lambda\mathbf{n}_c$$ con $$\lambda\geq0$$ e, poiché $$\mathbf{R}(0)=-\mathcal{F}_0$$, abbiamo

$$
\mathbf{x}(0) \cdot \mathbf{n}_c = a, \quad \mathbf{R}(0) \mathbin{\wedge_2} \mathbf{n}_c = 0, \quad \mathbf{R}(0)\cdot\mathbf{n}_c \leq 0, \quad M(0) = 0.
$$

In entrambi i casi la componente tangenziale della forza e il momento sono nulli. Le condizioni normali si raccolgono nelle relazioni di complementarità

$$
\mathbf{x}(0)\cdot \mathbf{n}_c \geq a, \quad \mathbf{R}(0)\cdot\mathbf{n}_c \leq 0, \quad [\mathbf{x}(0)\cdot\mathbf{n}_c-a]\,\mathbf{R}(0)\cdot\mathbf{n}_c = 0.
$$

La prima disuguaglianza esprime la non compenetrazione, la seconda l'assenza di coesione e il prodotto nullo la complementarità. Queste sono le condizioni di Karush--Kuhn--Tucker per il contatto unilaterale. In sintesi:

> **Definizione 4.6 (Condizioni di contatto unilaterale con scorrimento e rotazione liberi).** L’estremità $$S=0$$ è costretta a trovarsi nel semipiano $$\mathbf{x}\cdot\mathbf{n}_c \geq a$$. L’estremità del mezzo continuo è libera di ruotare e il contatto avviene senza attrito né coesione; le condizioni ai limiti si scrivono

$$
\begin{cases}
\text{rotazione libera:} & M(0)=0 \\
\text{assenza di attrito:} & \mathbf{R}(0) \mathbin{\wedge_2} \mathbf{n}_c = 0 \\
\text{non compenetrazione:} & \mathbf{x}(0)\cdot\mathbf{n}_c \geq a \\
\text{non coesione:} & \mathbf{R}(0)\cdot\mathbf{n}_c \leq 0 \\
\text{oppure contatto, oppure nessun contatto:} & [\mathbf{x}(0)\cdot\mathbf{n}_c - a]\,\mathbf{R}(0)\cdot\mathbf{n}_c = 0 \\
\hline
\end{cases}
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-109.jpg)

Si potrebbe essere più esigenti e richiedere che tutto il mezzo continuo curvilineo si trovi nel semipiano $$\mathbf{x}\cdot\mathbf{n}_c \geq a$$. Ciò porterebbe a condizioni globali in cui tutto il mezzo è coinvolto e non solo le estremità. Lo considereremo solo in problemi particolari.

## 4.1.2 Le forze esterne

Nel capitolo 2 abbiamo introdotto le forze esterne distinguendo tra forze distribuite e concentrate. Tra le prime, abbiamo anche differenziato tra forze a distanza e forze di contatto. Riassumiamo nuovamente questi diversi tipi di forze esterne analizzandone la dipendenza dalla configurazione di equilibrio.

### Conservazione della massa

Iniziamo ricordando la legge di conservazione della massa, poiché la utilizzeremo frequentemente.

> **Proposizione 4.1 (Conservazione della massa).** Sia $$S \mapsto \varrho_{R}(S)$$ la massa lineare del mezzo continuo nella configurazione di riferimento e sia $$S \mapsto \varrho(S)$$ la sua massa lineare nella configurazione deformata (parametrizzata rispetto all’ascissa curvilinea $$S$$ della configurazione di riferimento). In virtù della legge di conservazione della massa, queste due masse lineari sono collegate da

$$
(1+\varepsilon(S)) \varrho(S) = \varrho_{R}(S), \quad \forall S \tag{4.1}
$$

dove $$\varepsilon$$ è la deformazione estensionale e $$1+\varepsilon=s'$$.

**Dimostrazione.** Un tratto materiale compreso fra $$S$$ e $$S+d S$$ occupa nella configurazione deformata la lunghezza $$ds=(1+\varepsilon)d S$$. Poiché la sua massa non cambia, $$\varrho\,ds=\varrho_{R}\,d S$$; dividendo per $$d S$$ otteniamo la (4.1).
Occorre notare che la massa lineare di riferimento $$\varrho_{R}$$ può dipendere da $$S$$ se il mezzo curvilineo è eterogeneo.

### Forze di massa e forze lineari associate

Una forza di massa ha dimensione $$\mathrm{N}/\mathrm{kg}$$. Moltiplicandola per $$\varrho$$ otteniamo la densità per unità di lunghezza deformata; moltiplicandola per $$\varrho_R$$ otteniamo la densità per unità di lunghezza di riferimento, in accordo con la (4.1). Per il peso e la forza centrifuga abbiamo, rispettivamente,

$$
\mathbf{f}_{\mathrm{R}}^{\mathrm{peso}}(S)=\varrho_{R}(S)\,\mathbf{g},\qquad
\mathbf{f}_{\mathrm{R}}^{\mathrm{centr}}(S)=\varrho_{R}(S)\,\Omega^2 x_1(S)\,\mathbf{e}_1.
$$

Notiamo che la densità della forza centrifuga dipende sempre dalla configurazione di equilibrio.

### Forze distribuite di contatto

Riprendiamo i due esempi del capitolo 2, ovvero l'avvolgimento di un cavo attorno a una puleggia e la pressione esercitata da un fluido su una membrana, e discutiamo le forze di contatto.
Caso del cavo avvolto. Se il cavo è inestensibile e si considera la zona di contatto del cavo con la puleggia (ad esempio, la semicirconferenza superiore), allora c’è una sola configurazione possibile e si tratta di verificare che siano effettivamente soddisfatte le condizioni di equilibrio. A tal fine, bisogna precisare la legge di contatto tra il cavo e la puleggia. Se si sceglie una legge di attrito di tipo Coulomb, allora si ha una disuguaglianza tra la componente tangenziale $$f_t$$ e la componente normale $$f_n$$ della densità lineica di forza di contatto: $$\left|f_{t}(S)\right| \leq k\, f_{n}(S)$$, dove $$k$$ è il coefficiente di attrito.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-110.jpg)

Caso della pressione di un fluido. La forza lineica esercitata dal fluido sulla membrana è una pressione normale. La densità lineica per unità di lunghezza della configurazione di equilibrio si scrive $$\mathbf{f} = -p \mathbf{n}$$, mentre la densità lineica per unità di lunghezza di riferimento si scrive

$$
\mathbf{f}_{\mathrm{R}}(S)=-(1+\varepsilon(S)) p \mathbf{n}(S)
$$

dove $$\mathbf{n}(S)$$ è la normale unitaria alla configurazione di equilibrio, diretta verso il fluido quando la membrana è percorsa in senso antiorario.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-110%281%29.jpg)

Se il fluido è comprimibile e la membrana è estensibile, la pressione $$p$$ può dipendere dall'area del dominio occupato dal fluido e quindi dalla configurazione di equilibrio.

## 4.1.3 Formulazione generale di un problema di statica

La formulazione generale seguente raccoglie le incognite e le relazioni del problema statico. Tutti i campi sono parametrizzati dall'ascissa curvilinea di riferimento $$S$$; le azioni esterne, le condizioni al contorno e le relazioni costitutive devono essere specificate per il problema considerato.

**Incognite.**
$$S \mapsto \mathbf{x}(S)$$, \quad $$S \mapsto(\mathbf{R}(S), M(S))$$
Le derivate prime sono calcolate rispetto a $$S$$.

**Relazioni geometriche.**

$$
\begin{aligned}
\mathbf{t}(S) &= \frac{\mathbf{x}^{\prime}(S)}{\left\|\mathbf{x}^{\prime}(S)\right\|} = \cos \alpha(S) \mathbf{e}_1 + \sin \alpha(S) \mathbf{e}_2 \\
\mathbf{n}(S) &= \mathbf{e}_3 \wedge \mathbf{t}(S) = -\sin \alpha(S) \mathbf{e}_1 + \cos \alpha(S) \mathbf{e}_2 \\
\varepsilon(S) &= \left\|\mathbf{x}^{\prime}(S)\right\| - 1 \\
\kappa(S) &= \frac{\mathbf{x}^{\prime}(S) \mathbin{\wedge_2} \mathbf{x}^{\prime\prime}(S)}{\left\|\mathbf{x}^{\prime}(S)\right\|^2} - c_R(S) = \alpha^{\prime}(S) - \alpha^{\prime}_R(S)
\end{aligned}
$$

**Decomposizione degli sforzi interni.**
$$\mathbf{R}(S) = N(S) \mathbf{t}(S) + T(S) \mathbf{n}(S)$$

**Equazioni di equilibrio.**
(le densità lineari $$\mathbf{f}_{\mathrm{R}}$$ e $$m_{\mathrm{R}}$$ sono per unità di lunghezza della configurazione di riferimento)

$$
\begin{aligned}
\mathbf{R}^{\prime}(S) + \mathbf{f}_{\mathrm{R}}(S) &= \mathbf{0} \quad \forall S \in \mathbb{C}_{\mathrm{R}} \backslash \mathbb{P}_{\mathrm{R}} \\
M^{\prime}(S) + \left\|\mathbf{x}^{\prime}(S)\right\| T(S) + m_{\mathrm{R}}(S) &= 0 \quad \forall S \in \mathbb{C}_{\mathrm{R}} \backslash \mathbb{P}_{\mathrm{R}} \\
\left[\!\left[ \mathbf{R} \right]\!\right]\left(S_{i}\right) + \mathcal{F}_{S_{i}} &= \mathbf{0} \quad \forall S_{i} \in \mathbb{P}_{\mathrm{R}} \\
\left[\!\left[ M \right]\!\right]\left(S_{i}\right) + \mathcal{M}_{S_{i}} &= 0 \quad \forall S_{i} \in \mathbb{P}_{\mathrm{R}}
\end{aligned}
$$

**Condizioni al contorno.**
(da scrivere solo se il mezzo ha delle estremità)
$$\binom{\mathbf{R}}{M} \longleftrightarrow \binom{\mathbf{x}}{\alpha}$$ \quad in \quad $$S=0$$ e $$S=\ell_{\mathrm{R}}$$

**Relazioni costitutive.**
$$\binom{N(S)}{M(S)} \longleftrightarrow \binom{\varepsilon(S)}{\kappa(S)} \quad \forall S \in \mathbb{C}_{\mathrm{R}}$$

## Note della lezione del 2026-10-21

### Leggi costitutive elementari e problema di equilibrio

Le equazioni di equilibrio del Capitolo 2 vincolano gli sforzi interni quando la configurazione è nota. Nel problema di equilibrio, invece, anche la configurazione $S\mapsto\mathbf x(S)$ è incognita: occorrono allora le relazioni costitutive del Capitolo 3. Riprendiamo quattro modelli elementari, introducendo una proprietà meccanica alla volta: inestensibilità, estensibilità elastica, resistenza alla flessione. Oggettività, dipendenza dalla storia e modelli dipendenti dal tempo non sono trattati in queste note.

Usiamo le relazioni geometriche della Sezione 4.1.3: $\varepsilon=\Vert\mathbf x^{\prime}\Vert-1$, $\kappa=\alpha^{\prime}-\alpha_{\mathrm R}^{\prime}$, dove l'apice indica la derivata rispetto all'ascissa di riferimento $S$. Dalla definizione di $\mathbf t$ e di $\varepsilon$ segue la relazione fondamentale

$$
\mathbf{x}^{\prime}(S)=\bigl(1+\varepsilon(S)\bigr)\,\mathbf{t}(S).
$$

Supponiamo sempre $\Vert\mathbf x^{\prime}\Vert\gt 0$, cioè $\varepsilon\gt -1$, affinché $\mathbf t$ sia definito.

> **Definizione (quattro modelli costitutivi elementari).** Chiamiamo filo inestensibile, filo elastico lineare, asta inestensibile elasticamente flessibile e asta elastica lineare i mezzi curvilinei le cui relazioni costitutive sono quelle della tabella seguente, con rigidezze costanti $EA\gt 0$ ed $EI\gt 0$.

| Modello | Estensione | Flessione |
| --- | --- | --- |
| filo inestensibile | $\varepsilon=0$, $N$ reazione | $M=0$ |
| filo elastico lineare | $N=EA\,\varepsilon$ | $M=0$ |
| asta inestensibile elasticamente flessibile | $\varepsilon=0$, $N$ reazione | $M=EI\,\kappa$ |
| asta elastica lineare | $N=EA\,\varepsilon$ | $M=EI\,\kappa$ |

I quattro modelli sono casi particolari della Tabella 3.1. Le leggi lineari sono quelle della (3.13); per l'asta elastica lineare discendono dal potenziale (3.11),

$$
W_{\mathrm e}(\varepsilon,\kappa)=\frac12\,EA\,\varepsilon^2+\frac12\,EI\,\kappa^2,
\qquad
N=\frac{\partial W_{\mathrm e}}{\partial\varepsilon}=EA\,\varepsilon,
\qquad
M=\frac{\partial W_{\mathrm e}}{\partial\kappa}=EI\,\kappa .
$$

> **Osservazione (vincolo interno, perfetta flessibilità, elasticità).** Le tre situazioni della tabella hanno significati distinti.

1. **Vincolo interno.** Una deformazione è imposta nulla ($\varepsilon=0$). Lo sforzo corrispondente, qui $N$, non è nullo né prescritto dal vincolo: è una reazione al vincolo interno e si determina con l'equilibrio.
2. **Perfetta flessibilità.** È nullo lo sforzo ($M=0$), non necessariamente la deformazione corrispondente $\kappa$.
3. **Elasticità.** Una legge collega lo sforzo alla deformazione ($N=EA\,\varepsilon$, $M=EI\,\kappa$). Le leggi sono lineari nelle deformazioni; ciò non implica che la configurazione deformata sia rettilinea né che gli spostamenti siano piccoli.

> **Proposizione (mezzi perfettamente flessibili senza coppie distribuite).** Sia $\mathbb I$ un intervallo aperto di $\mathbb C_{\mathrm R}\setminus\mathbb P_{\mathrm R}$ nel quale $M\equiv 0$ e $m_{\mathrm R}=0$, e sia $\Vert\mathbf x^{\prime}\Vert\gt 0$ in $\mathbb I$. Allora in $\mathbb I$ lo sforzo tagliante è nullo e la forza interna è tangente al mezzo: $T=0$ e $\mathbf R=N\,\mathbf t$.

**Dimostrazione.** L'equazione di equilibrio dei momenti della Sezione 4.1.3 si riduce, per $M\equiv 0$ e $m_{\mathrm R}=0$, a $\Vert\mathbf x^{\prime}(S)\Vert\,T(S)=0$. Poiché $\Vert\mathbf x^{\prime}\Vert\gt 0$, si ha $T=0$ e quindi $\mathbf R=N\,\mathbf t+T\,\mathbf n=N\,\mathbf t$. $\square$

> **Corollario (equazioni dei due modelli di filo).** Nelle ipotesi della proposizione, in $\mathbb I$ valgono le equazioni seguenti.

Per il filo inestensibile:

$$
\mathbf{x}^{\prime}(S)=\mathbf{t}(S),\qquad \Vert\mathbf{t}(S)\Vert=1,\qquad \bigl(N\,\mathbf{t}\bigr)^{\prime}(S)+\mathbf{f}_{\mathrm R}(S)=\mathbf{0}.
$$

Per il filo elastico lineare:

$$
\Vert\mathbf{x}^{\prime}(S)\Vert=1+\frac{N(S)}{EA},\qquad \bigl(N\,\mathbf{t}\bigr)^{\prime}(S)+\mathbf{f}_{\mathrm R}(S)=\mathbf{0}.
$$

**Dimostrazione.** L'equilibrio delle forze della Sezione 4.1.3 è $\mathbf R^{\prime}+\mathbf f_{\mathrm R}=\mathbf 0$ e, per la proposizione, $\mathbf R=N\,\mathbf t$. Per il filo inestensibile $\varepsilon=0$ dà $\mathbf x^{\prime}=\mathbf t$; per il filo elastico $\varepsilon=N/EA$ dà $\Vert\mathbf x^{\prime}\Vert=1+\varepsilon=1+N/EA$. $\square$

In entrambi i modelli le incognite sono la curva $\mathbf x(S)$ e lo sforzo normale $N(S)$; cambia soltanto la relazione geometrica fra la curva e $N$. Per il filo inestensibile $N$ è una reazione; per il filo elastico $N$ è legato a una deformazione misurabile, ma il suo valore va comunque determinato con l'equilibrio e le condizioni agli estremi. Per $EA$ molto grande, a tensione limitata, la deformazione $\varepsilon=N/EA$ è piccola: si ritrova il limite inestensibile, in accordo con la Definizione 3.3. Per gli equilibri stabili di un filo si considera il ramo teso, $N\geq 0$ (Sezione 4.3.1); su un tratto teso e privo di carichi, $N\,\mathbf t$ è costante e il tratto è rettilineo (Proposizione 4.4).

> **Proposizione (sforzo tagliante nelle aste senza coppie distribuite).** Sia $\mathbb I$ come sopra, con $m_{\mathrm R}=0$ ma senza l'ipotesi $M\equiv 0$. Allora in $\mathbb I$ si ha $T=-M^{\prime}/(1+\varepsilon)$; in particolare, per un'asta inestensibile, $T=-M^{\prime}$.

**Dimostrazione.** L'equilibrio dei momenti della Sezione 4.1.3 con $m_{\mathrm R}=0$ è $M^{\prime}+(1+\varepsilon)T=0$, perché $\Vert\mathbf x^{\prime}\Vert=1+\varepsilon$. Si divide per $1+\varepsilon\gt 0$; se $\varepsilon=0$ si ottiene $T=-M^{\prime}$. $\square$

Per un'asta capace di trasmettere momento flettente, dunque, lo sforzo tagliante può essere non nullo e non vale più, in generale, $\mathbf R=N\,\mathbf t$. Nell'asta inestensibile elasticamente flessibile, che è il modello dell'elastica inestensibile, $M=EI\,(\alpha^{\prime}-\alpha_{\mathrm R}^{\prime})$, mentre $N$ resta una reazione interna.

> **Esempio (problema ai limiti per un filo inestensibile).** Un filo inestensibile occupa $0\lt S\lt \ell_{\mathrm R}$; l'estremo $S=0$ è fissato in un punto assegnato $\mathbf x_A$, sul filo agisce un carico distribuito $\mathbf f_{\mathrm R}(S)$ privo di coppie distribuite e all'estremo $S=\ell_{\mathrm R}$ è applicata la forza $\mathcal F_\ell$.

Le incognite sono $\mathbf x(S)$ e $N(S)$, che devono soddisfare

$$
\begin{cases}
\mathbf{x}^{\prime}(S)=\mathbf{t}(S),\quad \Vert\mathbf{t}(S)\Vert=1, & 0<S<\ell_{\mathrm R},\\
\bigl(N\,\mathbf{t}\bigr)^{\prime}(S)+\mathbf{f}_{\mathrm R}(S)=\mathbf{0}, & 0<S<\ell_{\mathrm R},\\
\mathbf{x}(0)=\mathbf{x}_A,\\
N(\ell_{\mathrm R})\,\mathbf{t}(\ell_{\mathrm R})=\mathcal{F}_\ell,
\end{cases}
$$

e, per gli equilibri stabili, $N(S)\geq 0$. La condizione in $S=\ell_{\mathrm R}$ va intesa come limite per $S\uparrow\ell_{\mathrm R}$, secondo l'Osservazione 2.2. Questa non è ancora una soluzione, ma la formulazione completa di dati, incognite ed equazioni: il caso del peso proprio è risolto nella Sezione 4.3.3.

> **Osservazione (struttura del problema di equilibrio).** In ogni modello devono valere contemporaneamente: le relazioni geometriche fra $\mathbf x$, $\varepsilon$ e $\kappa$; le equazioni di equilibrio; le relazioni costitutive del modello; le condizioni al contorno e, dove occorrono, le condizioni di salto. È lo schema generale della Sezione 4.1.3; le sole equazioni di equilibrio, in generale, non determinano la curva $\mathbf x(S)$.

---

[← 3.4 Comportamento anelastico](../capitolo-3/3-4-comportamento-anelastico.md) · [Indice](../README.md) · [4.2 Statica dei mezzi rigidi →](4-2-statica-dei-mezzi-rigidi.md)
