---
title: "4.6 Caso dei piccoli spostamenti"
versione: 2
stato: revisione editoriale completa
---

# 4.6 Caso dei piccoli spostamenti

[Convenzioni di notazione](../concordanza-notazione.md)

[← 4.5 Statica delle aste e degli archi elasticamente flessibili](4-5-statica-delle-aste-e-degli-archi-elasticamente-flessibili.md) · [Indice](../README.md) · [5.1 Movimenti virtuali →](../capitolo-5/5-1-movimenti-virtuali.md)

---

## Orientamento

La sezione presenta la linearizzazione del problema ai limiti e la applica a un’asta soggetta al proprio peso e alla forza centrifuga e a un anello integro o aperto soggetto a forze concentrate.

> **Nota editoriale sulle formule.** Alcune etichette testuali e alcuni simboli risultano corrotti nella fonte digitale. Le formule sono conservate senza ricostruzioni congetturali.

**Contenuti**

- 4.6.1 Linearizzazione del problema ai limiti
- 4.6.2 Problema dell’asta soggetta a peso proprio e forza centrifuga
- ### Caso incastro-appoggio semplice
- ### Caso incastro-libero
- 4.6.3 Problema dell’anello integro o rotto sottoposto a forze concentrate
- ### Caso dell’anello integro
- ### Caso dell’anello rotto

## 4.6.1 Linearizzazione del problema ai limiti

Per carichi sufficientemente piccoli, il problema della mensola di Galileo ammette piccoli spostamenti e piccole deformazioni rispetto a una configurazione di riferimento. Possiamo allora trascurare i termini di ordine superiore e ottenere un problema ai limiti lineare, molto più semplice del problema completo. Questa approssimazione, comune alla resistenza dei materiali e all’analisi strutturale, non dipende dalla particolare geometria dei mezzi curvilinei. Ne formuliamo il procedimento e lo applichiamo ad alcuni esempi.
Dividiamo la linearizzazione in quattro passaggi. Supponiamo che il mezzo sia elastico e che si discosti poco da una configurazione naturale di riferimento.

1. **Scelta della configurazione di riferimento.** La curvatura naturale $$S\mapsto C_R(S)$$ determina la forma del mezzo a meno di uno spostamento rigido. Integrandola ricaviamo l’angolo tangenziale a meno della costante $$\alpha_R^0$$:

$$
\alpha_{\mathrm{R}}(S)=\alpha_{\mathrm{R}}^{0}+\int_{0}^{S} \mathrm{C}_{\mathrm{R}}(\tilde{x}_3) d \tilde{x}_3
$$

Poi, sapendo che $$\mathbf{x}_{\mathrm{R}}^{\prime}(S)=\cos \alpha_{\mathrm{R}}(S) \mathbf{e}_{1}+\sin \alpha_{\mathrm{R}}(S) \mathbf{e}_{2}$$, si ottiene la configurazione di riferimento per integrazione a meno di un vettore di traslazione $$\mathbf{x}_{\mathrm{R}}^{0}$$,

$$
\mathbf{x}_{\mathrm{R}}(S)=\mathbf{x}_{\mathrm{R}}^{0}+\int_{0}^{S} \cos \alpha_{\mathrm{R}}(\tilde{x}_3) d \tilde{x}_3 \mathbf{e}_{1}+\int_{0}^{S} \sin \alpha_{\mathrm{R}}(\tilde{x}_3) d \tilde{x}_3 \mathbf{e}_{2}
$$

Restano da determinare $$\alpha_R^0$$ e $$\mathbf{x}_R^0$$. Nei problemi con almeno tre condizioni cinematiche indipendenti, i vincoli fissano direttamente lo spostamento rigido. Nei problemi ipostatici occorre invece scegliere una configurazione di equilibrio del sistema rigido associato; se questo ammette più equilibri, sono possibili più configurazioni di riferimento.

> **Nota.** Lo stesso procedimento si applica linearizzando attorno a una configurazione predeformata di equilibrio. In tal caso le predeformazioni compaiono nel problema linearizzato. Il metodo si estende anche a leggi costitutive inelastiche.

2. **Linearizzazione delle equazioni di equilibrio.** Identifichiamo, nei termini geometrici, la configurazione corrente con quella di riferimento e trascuriamo le variazioni di ordine superiore. Le approssimazioni sono le seguenti.

(a) **Scomposizione degli sforzi interni.** Decomponiamo la forza interna sulla base locale $$(\mathbf{t}_R,\mathbf{n}_R)$$ della configurazione di riferimento:

$$
\mathbf{R}(S)=N(S) \mathbf{t}_{\mathrm{R}}(S)+T(S) \mathbf{n}_{\mathrm{R}}(S),
$$

mentre in generale lo sforzo normale e il taglio sono definiti rispetto alla base locale della configurazione di equilibrio $$(\mathbf{t}(S), \mathbf{n}(S))$$.
(b) **Azioni esterne.** Le densità $$(\mathbf{f}_R,m_R)$$ sono riferite alla configurazione di riferimento, assumendo $$s'(S)\simeq1$$. Le azioni concentrate sono applicate nei punti della configurazione di riferimento. Se dipendono dalla posizione o dall’orientamento, le valutiamo sulla configurazione di riferimento, come nel problema dell’asta soggetta a forza centrifuga.
(c) **Equazioni di equilibrio.** Con le approssimazioni precedenti, le equazioni locali e di salto diventano

$$
\begin{cases}\mathbf{R}^{\prime}(S)+\mathbf{f}_{\mathrm{R}}(S)=\mathbf{0} & \forall S \in \mathbb{C}_{\mathrm{R}} \backslash \mathbb{P}_{\mathrm{R}} \\ M^{\prime}(S)+T(S)+m_{\mathrm{R}}(S)=0 & \forall S \in \mathbb{C}_{\mathrm{R}} \backslash \mathbb{P}_{\mathrm{R}} \\ \left[\!\left[ \mathbf{R} \right]\!\right]\left(S_{i}\right)+\mathcal{F}_{S_{i}}=\mathbf{0} & \forall S_{i} \in \mathbb{P}_{\mathrm{R}} \\ \left[\!\left[ M \right]\!\right]\left(S_{i}\right)+\mathcal{M}_{S_{i}}=0 & \forall S_{i} \in \mathbb{P}_{\mathrm{R}}\end{cases}
$$

Proiettando l’equazione locale delle forze sulla base della configurazione di riferimento otteniamo

$$
\left\{\begin{array}{l}
N^{\prime}(S)-\mathrm{C}_{\mathrm{R}}(S) T(S)+\mathbf{f}_{\mathrm{R}}(S) \cdot \mathbf{t}_{\mathrm{R}}(S)=0 \\
T^{\prime}(S)+\mathrm{C}_{\mathrm{R}}(S) N(S)+\mathbf{f}_{\mathrm{R}}(S) \cdot \mathbf{n}_{\mathrm{R}}(S)=0
\end{array}\right.
$$

Queste equazioni dipendono soltanto dalla geometria della configurazione di riferimento.
(d) **Condizioni agli estremi.** Anche le condizioni agli estremi possono richiedere una linearizzazione, in particolare per incastri e appoggi. Le discuteremo nei singoli esempi.

3. **Relazioni linearizzate fra deformazioni e spostamenti.** Decomponiamo lo spostamento come $$\boldsymbol{\xi}=u\mathbf{t}_R+w\mathbf{n}_R$$. Le incognite cinematiche sono lo spostamento tangenziale $$u$$ e la deflessione $$w$$. Nell’ipotesi dei piccoli spostamenti e delle piccole deformazioni, rotazione e deformazioni valgono (cfr. capitolo 1)

$$
\left\{\begin{array}{l}
\varepsilon=\boldsymbol{\xi}^{\prime} \cdot \mathbf{t}_{\mathrm{R}}=u^{\prime}-\mathrm{C}_{\mathrm{R}} w, \\
\omega=\boldsymbol{\xi}^{\prime} \cdot \mathbf{n}_{\mathrm{R}}=w^{\prime}+\mathrm{C}_{\mathrm{R}} u, \\
\kappa=\left(\boldsymbol{\xi}^{\prime} \cdot \mathbf{n}_{\mathrm{R}}\right)^{\prime}=w^{\prime \prime}+\left(\mathrm{C}_{\mathrm{R}} u\right)^{\prime}
\end{array}\right.
$$

4. **Linearizzazione delle leggi costitutive.** I tre passaggi precedenti usano soltanto l’ipotesi di piccoli spostamenti e piccole deformazioni; non richiedono una legge costitutiva lineare. Molti materiali mostrano non linearità già per deformazioni dell’ordine di $$10^{-4}$$–$$10^{-3}$$, pur restando nel regime dei piccoli spostamenti. Si possono quindi studiare in questo quadro anche leggi elastoplastiche, rottura e propagazione di fessure.

Se il materiale è linearmente elastico nell’intervallo di deformazioni considerato, possiamo linearizzare anche la legge costitutiva:

$$
\left\{\begin{array}{l}
N=\overline{\mathrm{EA}} \varepsilon-\overline{\mathrm{EC}} \kappa \\
M=-\overline{\mathrm{EC}} \varepsilon+\overline{\mathrm{El}} \kappa
\end{array}\right.
$$

per una sezione eterogenea (cfr. capitolo 3). Per una sezione omogenea si riduce a $$N=EA\varepsilon$$ e $$M=EI\kappa$$.
Il problema ottenuto presenta tre semplificazioni decisive:

1. le azioni esterne sono valutate sulla configurazione di riferimento e sono quindi note;
2. equazioni di equilibrio, relazioni cinematiche e leggi costitutive sono lineari nelle incognite $$(N,T,M,u,w)$$;
3. eliminando gli sforzi interni, resta un’equazione del quarto ordine per $$w$$ e una del secondo ordine per $$u$$.

Negli esempi seguenti vedremo le conseguenze di questa struttura; nel capitolo 5 ne ricaveremo le proprietà variazionali.

## 4.6.2 Problema dell’asta soggetta a peso proprio e forza centrifuga

Nel modello rigido, il caso incastro–appoggio è iperstatico e le equazioni di equilibrio non determinano tutti gli sforzi interni. Introducendo la deformabilità elastica, compatibilità e legge costitutiva eliminano l’indeterminazione. Nel caso incastro–libero, invece, il problema linearizzato può conservare un moto rigido infinitesimo e avere quindi spostamenti non univoci.

### Caso incastro-appoggio semplice

L’estremo $$S=0$$ è incastrato in $$\mathbf{O}$$ con tangente $$\mathbf{e}_1$$, mentre l’estremo $$S=\ell_R$$ è appoggiato sull’asse $$x_2=0$$. Scegliamo la configurazione naturale di riferimento

$$
\mathbf{x}_{\mathrm{R}}(S)=S \mathbf{e}_{1}, \quad S \in\left(0, \ell_{\mathrm{R}}\right)
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-187.jpg)

Nella configurazione di riferimento, l’elemento $$d S$$ è soggetto alla somma della forza di gravità e della forza centrifuga:

$$
\mathbf{f}_{\mathrm{R}}(S)=\varrho_{\mathrm{R}} \Omega^{2} S \mathbf{e}_{1}-\varrho_{\mathrm{R}} g \mathbf{e}_{2}.
$$

Nel problema esatto la forza centrifuga dipende da $$x_1(S)$$. Per piccoli spostamenti orizzontali poniamo $$x_1(S)\simeq S$$. La base locale della configurazione di riferimento è $$\mathbf{t}_R=\mathbf{e}_1$$, $$\mathbf{n}_R=\mathbf{e}_2$$; pertanto

$$
\boldsymbol{\xi}(S)=u(S)\, \mathbf{e}_{1} + w(S)\, \mathbf{e}_{2}, \quad \mathbf{R}(S)=N(S)\, \mathbf{e}_{1} + T(S)\, \mathbf{e}_{2}
$$

La decomposizione di $$\mathbf{R}$$ usa la base di riferimento. Poiché la configurazione di riferimento soddisfa già il vincolo geometrico dell’incastro, la configurazione corrente lo soddisfa al primo ordine se $$\boldsymbol{\xi}(0)=\mathbf{0}$$ e $$\omega(0)=0$$. Essendo $$C_R=0$$, vale $$\omega=w'$$ e le condizioni linearizzate dell’incastro sono

$$
u(0)=w(0)=0, \quad w'(0)=0
$$

All’estremo appoggiato valgono $$x_2(\ell_R)=0$$, $$\mathbf{R}(\ell_R)\cdot\mathbf{e}_1=0$$ e $$M(\ell_R)=0$$. In termini delle incognite linearizzate,

$$
w(\ell_{\mathrm{R}})=0, \quad N(\ell_{\mathrm{R}})=0, \quad M(\ell_{\mathrm{R}})=0
$$

L’approssimazione identifica la tangente corrente in $$S=\ell_R$$ con $$\mathbf{t}_R=\mathbf{e}_1$$. Per un’asta omogenea a sezione costante, le leggi costitutive diventano

$$
N(S)=EA\, u'(S), \quad M(S)=EI\, w''(S)
$$

dove si sono utilizzate le espressioni linearizzate delle deformazioni e si è tenuto conto che $$C_{R}=0$$. In sintesi, il problema ai limiti linearizzato si scrive

$$
\begin{array}{cc}
\text{ Equazioni di equilibrio } & \left\{\begin{array}{l}
N'(S)+\varrho_{\mathrm{R}} \Omega^{2} S=0 \\
T'(S)-\varrho_{\mathrm{R}} g=0 \\
M'(S)+T(S)=0
\end{array}\right\} \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\text{ Relazioni costitutive } & \left\{\begin{array}{l}
N(S)=EA\, u'(S) \\
M(S)=EI\, w''(S)
\end{array} \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right)\right. \\
\text{ Condizioni al contorno } & \begin{cases}
u(0)=0, & w(0)=0, \quad w'(0)=0 \\
N(\ell_{\mathrm{R}})=0, \quad w(\ell_{\mathrm{R}})=0, & M(\ell_{\mathrm{R}})=0
\end{cases}
\end{array}
$$

Risolviamo anzitutto le equazioni di equilibrio. L’equazione orizzontale e la condizione $$N(\ell_R)=0$$ danno

$$
N(S)=\frac{1}{2} \varrho_{\mathrm{R}} \Omega^{2}\left(\ell_{\mathrm{R}}^{2}-S^{2}\right)
$$

come nel problema rigido. L’equazione verticale dà

$$
T(S)=T_{0}+\varrho_{\mathrm{R}} g S
$$

dove $$T_{0}$$ è una costante. Sostituendo nell’equazione dei momenti e imponendo $$M(\ell_R)=0$$, otteniamo

$$
M(S)=T_{0}(\ell_{\mathrm{R}}-S)+\frac{1}{2}\varrho_{\mathrm{R}} g(\ell_{\mathrm{R}}^{2}-S^{2}) \tag{4.31}
$$

La formula coincide con quella del problema rigido, ma elasticità e compatibilità determinano ora $$T_{0}$$. Dalla legge momento–curvatura segue

$$
w''(S)=\frac{T_{0}}{EI}(\ell_{\mathrm{R}}-S)+\frac{\varrho_{\mathrm{R}} g}{2 EI}(\ell_{\mathrm{R}}^{2}-S^{2})
$$

La condizione $$w'(0)=0$$ permette una prima integrazione:

$$
w'(S)=\frac{T_{0}}{2 EI}(2\ell_{\mathrm{R}} S - S^{2}) + \frac{\varrho_{\mathrm{R}} g}{6 EI}(3\ell_{\mathrm{R}}^{2} S - S^3)
$$

Le condizioni $$w(0)=w(\ell_R)=0$$ implicano $$\int_0^{\ell_R}w'(S)\,d S=0$$, da cui

$$
T_{0}=-\frac{5}{8} \varrho_{\mathrm{R}} g \ell_{\mathrm{R}}
$$

Si è così determinata la ripartizione degli sforzi interni:

$$
N(S)=\frac{1}{2} \varrho_{\mathrm{R}} \Omega^{2}\left(\ell_{\mathrm{R}}^{2}-S^{2}\right),\quad T(S)=\varrho_{\mathrm{R}} g\left(S-\frac{5}{8} \ell_{\mathrm{R}}\right),\quad M(S)=\frac{1}{8} \varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\left(4S-\ell_{\mathrm{R}}\right)
$$

Gli spostamenti si ricavano per integrazione. Da $$N=EAu'$$ e $$u(0)=0$$ otteniamo $$u$$; da $$M=EIw''$$, $$w'(0)=0$$ e $$w(0)=0$$ otteniamo $$w$$. La condizione $$w(\ell_R)=0$$ è già stata usata per determinare $$T_{0}$$. Risulta

$$
u(S)=\frac{\varrho_{\mathrm{R}} \Omega^{2}}{6 EA}(3\ell_{\mathrm{R}}^{2}-S^{2}) S,\quad w(S) = - \frac{\varrho_{\mathrm{R}} g}{48 EI} S^{2}(\ell_{\mathrm{R}}-S)(3\ell_{\mathrm{R}}-2S)
$$

I risultati mostrano tre proprietà.

1. Gli sforzi interni non dipendono dalle rigidezze $$EA$$ ed $$EI$$, mentre gli spostamenti sì. Elasticità e compatibilità sono necessarie per eliminare l’indeterminazione, ma nel caso omogeneo i valori delle rigidezze si cancellano dalle equazioni che determinano le reazioni.
1. C'è uno scollamento tra l'effetto della forza centrifuga e quello del peso: la forza centrifuga non induce flessione, mentre la gravità non causa estensione. Ciò deriva ovviamente dalla linearizzazione adottata.
1. Vi è un disaccoppiamento tra effetto della forza centrifuga ed effetto del peso. La forza centrifuga non induce flessione, la gravità non induce estensione. Questo dipende ovviamente dalla linearizzazione.
2. La distribuzione degli sforzi non è simmetrica rispetto alla mezzeria perché i vincoli sono diversi ai due estremi. L’incastro sostiene cinque ottavi del peso e l’appoggio tre ottavi. Per una trave eterogenea o a sezione variabile, questa ripartizione cambia.
1. La deformazione di estensione è massima in 0 dove vale

$$
u'(0)=\frac{\rho_{m} \Omega^{2} \ell_{\mathrm{R}}^{2}}{2E}
$$

dove $$\rho_m$$ è la densità del materiale. Lo spostamento tangenziale è massimo in $$S=\ell_R$$ e ha lo stesso ordine della deformazione $$u'(0)$$. La rotazione massima si raggiunge in $$S=\ell_R$$, dove

$$
w'(\ell_{\mathrm{R}})=\frac{\rho_{m} g A \ell_{\mathrm{R}}^{3}}{48 EI}
$$

Anche la deflessione massima $$\max_{S} \lvert w(S)\rvert / \ell_{\mathrm{R}}$$ è dello stesso ordine. Per cui, affinché l’ipotesi HPP sia accettabile, bisogna che

$$
\rho_{m} \Omega^{2} \ell_{\mathrm{R}}^{2} \ll 2E,\quad \rho_{m} g A \ell_{\mathrm{R}}^{3} \ll 48 EI
$$

Queste condizioni dipendono da geometria, carico e materiale. La seconda richiede che il peso $$\mathcal{P}$$ sia molto minore del carico critico di Eulero $$\mathcal{F}_0$$, coerentemente con l’analisi della mensola di Galileo. Se non sono soddisfatte occorre risolvere il problema non lineare.

**Trave eterogenea.** Consideriamo due materiali di uguale densità e moduli di Young $$E_a$$ ed $$E_b$$, disposti rispettivamente in $$(0,\ell_R/2)$$ e $$(\ell_R/2,\ell_R)$$. La sezione è costante. Cambiano soltanto le leggi costitutive:

$$
N(S)=E(S)A\, u'(S),\quad M(S)=E(S)I\, w''(S)\quad\text{con}\quad E(S)=\begin{cases}
E_{a} & \text{se } 0<S<\ell_{\mathrm{R}}/2 \\
E_{b} & \text{se } \ell_{\mathrm{R}}/2 < S < \ell_{\mathrm{R}}
\end{cases}
$$

La distribuzione dello sforzo normale non cambia. Invece, quella dello sforzo di taglio e del momento flettente cambia. Infatti dalle equazioni di equilibrio e dalla condizione $$M(\ell_{\mathrm{R}})=0$$ si ricava sempre che $$M(S)$$ ha la forma (4.31). Per determinare $$T_{0}$$ si usa la legge di flessione che dà

$$
w''(S)=\frac{T_{0}}{E(S)I}(\ell_{\mathrm{R}}-S)+\frac{\varrho_{\mathrm{R}} g}{2E(S)I}(\ell_{\mathrm{R}}^{2}-S^{2})
$$

Poiché $$w(0)=w(\ell_{\mathrm{R}})=0$$ e $$w'(0)=0$$, la costante $$T_{0}$$ si ottiene ponendo

$$
0=\int_{0}^{\ell_{\mathrm{R}}} w'(S) d S= \int_{0}^{\ell_{\mathrm{R}}} \int_{0}^{S} w''(\tilde{x}_3) d\tilde{x}_3 d S
$$

Dopo calcoli, si ottiene

$$
T_{0}=-\frac{13 E_{a}+67 E_{b}}{16 E_{a}+112 E_{b}}\, \varrho_{\mathrm{R}}\, g\, \ell_{\mathrm{R}}
$$

Lo sforzo di taglio e il momento flettente dipendono quindi dal rapporto $$E_a/E_b$$.

### Caso incastro-libero

L’estremo $$S=0$$ è fissato in $$\mathbf{O}$$, mentre l’estremo $$S=\ell_R$$ è libero. I vincoli non fissano la rotazione globale; consideriamo quindi la famiglia di configurazioni naturali di riferimento parametrizzata da $$\alpha_0\in[-\pi,\pi)$$:

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-190.jpg)


$$
\mathbf{x}_{\mathrm{R}}(S)=S(\cos\alpha_{0}\, \mathbf{e}_{1} + \sin\alpha_{0}\, \mathbf{e}_{2}), \quad S\in(0,\ell_{\mathrm{R}})
$$

L’angolo $$\alpha_0$$ deve essere scelto in modo che il problema linearizzato ammetta soluzione. Sulla configurazione di riferimento la densità di forza è

$$
\mathbf{f}_{\mathrm{R}}(S) = \varrho_{\mathrm{R}} \Omega^{2} S \cos\alpha_{0} \mathbf{e}_{1} - \varrho_{\mathrm{R}} g\, \mathbf{e}_{2}
$$

mentre il sistema di riferimento locale della configurazione di riferimento è

$$
\mathbf{t}_{\mathrm{R}} = \cos\alpha_{0}\, \mathbf{e}_{1} + \sin\alpha_{0}\, \mathbf{e}_{2}, \quad \mathbf{n}_{\mathrm{R}} = -\sin\alpha_{0}\, \mathbf{e}_{1} + \cos\alpha_{0}\, \mathbf{e}_{2}
$$

Lo spostamento e gli sforzi interni si scrivono come

$$
\boldsymbol{\xi}(S)=u(S)\, \mathbf{t}_{\mathrm{R}} + w(S)\, \mathbf{n}_{\mathrm{R}}, \qquad \mathbf{R}(S) = N(S)\, \mathbf{t}_{\mathrm{R}} + T(S)\, \mathbf{n}_{\mathrm{R}}
$$

Pertanto il problema ai limiti linearizzato si scrive

$$
\begin{array}{ll}
\text{Equazioni di equilibrio} & \left\{\begin{array}{l}
N'(S)+\varrho_{\mathrm{R}} \Omega^{2} S \cos^{2}\alpha_{0} - \varrho_{\mathrm{R}} g \sin\alpha_{0}=0 \\
T'(S)-\varrho_{\mathrm{R}} \Omega^{2} S \sin\alpha_{0} \cos\alpha_{0}-\varrho_{\mathrm{R}} g \cos\alpha_{0} = 0 \\
M'(S)+T(S)=0
\end{array} \qquad S\in(0,\ell_{\mathrm{R}})
\right. \\
\text{Relazioni costitutive} & \left\{
\begin{array}{ll}
N(S) = EA\, u'(S) & \\
M(S) = EI\, w''(S) &
\end{array}
\right\} S\in(0,\ell_{\mathrm{R}})
\\
\text{Condizioni al contorno} &
\begin{cases}
u(0)=0, \quad w(0)=0, \\
N(\ell_{\mathrm{R}})=0, \quad T(\ell_{\mathrm{R}})=0, \\
M(0) = 0
\end{cases}
\end{array}
$$

L’equazione di equilibrio secondo la normale $$\mathbf{n}_{\mathrm{R}}$$ e la condizione al contorno $$T(\ell_{\mathrm{R}})=0$$ danno

$$
T(S)= -\frac{1}{2} \varrho_{\mathrm{R}} \Omega^{2} \sin\alpha_{0} \cos\alpha_{0} (\ell_{\mathrm{R}}^{2} - S^{2}) - \varrho_{\mathrm{R}} g \cos\alpha_{0} (\ell_{\mathrm{R}} - S)
$$

Poiché $$M(0)=M(\ell_{\mathrm{R}})=0$$, l’equazione di equilibrio dei momenti fornisce

$$
0 = \int_{0}^{\ell_{\mathrm{R}}} M'(S) d S = -\int_{0}^{\ell_{\mathrm{R}}} T(S) d S
$$

La relazione coincide con l’equazione globale di equilibrio dei momenti e determina $$\alpha_0$$:

$$
\left(2\Omega^{2} \ell_{\mathrm{R}} \sin\alpha_{0} + 3g\right) \cos\alpha_{0} = 0\quad \text{ (condizione necessaria di equilibrio)}
$$

Questa è esattamente l’equazione ottenuta per l’asta rigida all’inizio del capitolo.
Il problema linearizzato ammette dunque soluzione soltanto se la configurazione di riferimento è un equilibrio del sistema rigido associato.
A seconda dei parametri, l’equazione rigida ammette da due a quattro soluzioni. Assumiamo $$2\Omega^2\ell_R>3g$$ e scegliamo l’equilibrio del ramo biforcato superiore:

$$
\alpha_{0}=-\frac{\pi}{2}+\arccos\left(\frac{1}{\lambda}\right), \qquad \lambda = \frac{2 \Omega^{2}\ell_{\mathrm{R}}}{3g} > 1
$$

In tale configurazione, la ripartizione degli sforzi interni è data da

$$
\left\{\begin{array}{l}
N(S) = \left(1 - \frac{S}{\ell_{\mathrm{R}}} + \frac{3}{4}(\lambda^{2} - 1)\left(1 - \frac{S^{2}}{\ell_{\mathrm{R}}^{2}}\right)\right) \frac{\mathcal{P}}{\lambda} \\
T(S) = -\left(1 - \frac{S}{\ell_{\mathrm{R}}}\right)\left(1 - \frac{3S}{\ell_{\mathrm{R}}}\right) \sqrt{\lambda^{2} - 1}\, \frac{\mathcal{P}}{4\lambda} \\
M(S) = \frac{S}{\ell_{\mathrm{R}}} \left(1 - \frac{S}{\ell_{\mathrm{R}}}\right)^{2} \sqrt{\lambda^{2} - 1} \frac{\mathcal{P} \ell_{\mathrm{R}}}{4\lambda}
\end{array}\right.
$$

dove $$\mathcal{P}=\varrho_Rg\ell_R$$ è il peso dell’asta. La distribuzione coincide con quella del problema rigido. Dalla legge estensionale e da $$u(0)=0$$ ricaviamo

$$
u(S) = \left( \frac{S}{\ell_{\mathrm{R}}} - \frac{S^{2}}{2\ell_{\mathrm{R}}^{2}} + \frac{1}{4} (\lambda^{2} - 1) \left( \frac{3S}{\ell_{\mathrm{R}}} - \frac{S^{3}}{\ell_{\mathrm{R}}^{3}} \right) \right) \frac{\mathcal{P}}{EA}\frac{\ell_{\mathrm{R}}}{\lambda}
$$

Dalla legge flessionale e da $$M(S)$$ otteniamo $$w''(S)$$. La sola condizione $$w(0)=0$$ non determina entrambe le costanti d’integrazione: la rotazione $$\omega=w'$$ resta definita a meno di una costante, espressione del moto rigido infinitesimo ammesso dal problema linearizzato. Riassumendo:
Nel caso incastro–libero, il problema linearizzato ammette soluzione soltanto se si sviluppa attorno a una configurazione di equilibrio del sistema rigido associato. Gli sforzi interni coincidono con quelli del problema rigido, mentre gli spostamenti sono determinati a meno di un moto rigido infinitesimo.

## 4.6.3 Problema dell’anello integro o rotto sottoposto a forze concentrate

Nel modello rigido, gli sforzi nell’anello integro erano determinati a meno di tre costanti, mentre quelli nell’anello aperto erano univoci. Introducendo l’elasticità eliminiamo l’indeterminazione dell’anello integro e confrontiamo gli spostamenti nei due casi, sempre nell’ipotesi dei piccoli spostamenti.
Assumiamo come configurazione di riferimento naturale dell’anello integro il cerchio parametrizzato da $$S\in [0,2\pi R)$$ e definito da

$$
\mathbf{x}_{\mathrm{R}}(S) = R\cos\left(\frac{S}{R}\right)\mathbf{e}_{1} + R \sin\left(\frac{S}{R}\right)\mathbf{e}_{2}
$$

La configurazione di riferimento dell’anello aperto è lo stesso cerchio privato del punto $$R\mathbf{e}_1$$, parametrizzato da $$S\in(0,2\pi R)$$.
Su entrambi gli anelli agiscono le forze concentrate $$\mathcal{F}\mathbf{e}_2$$ in $$S_{1}=\pi R/2$$ e $$-\mathcal{F}\mathbf{e}_2$$ in $$S_{2}=3\pi R/2$$. Gli estremi $$S=0$$ e $$S=2\pi R$$ dell’anello aperto sono liberi. Le configurazioni naturali sono equilibri stabili del corrispondente problema rigido.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-193.jpg)

*Figura 4.24 - L'anello intatto e l'anello rotto nella loro configurazione di riferimento naturale con il loro carico.*

### Caso dell’anello integro

Le equazioni di equilibrio sono le stesse del problema rigido. Conducono pertanto alla seguente distribuzione degli sforzi interni:

$$
\begin{aligned}
\text{In } (0, \frac{\pi}{2} R] \cup (\frac{3\pi}{2}R, 2\pi R]: &
\begin{cases}
N(S) = T_{0}\sin(S/R) + N_{0}\cos(S/R) \\
T(S) = T_{0}\cos(S/R) - N_{0}\sin(S/R) \\
M(S) = -T_{0}R\sin(S/R) - N_{0}R\cos(S/R) + M_{0} + N_{0}R
\end{cases} \\
\text{In } (\frac{\pi}{2}R, \frac{3\pi}{2}R]: &
\begin{cases}
N(S) = T_{0}\sin(S/R) - (\mathcal{F} - N_{0})\cos(S/R) \\
T(S) = T_{0}\cos(S/R) + (\mathcal{F} - N_{0})\sin(S/R) \\
M(S) = -T_{0}R\sin(S/R) + (\mathcal{F} - N_{0})R\cos(S/R) + M_{0} + N_{0}R
\end{cases}
\end{aligned}
$$

dove $$N_{0}$$, $$T_{0}$$ e $$M_{0}$$ sono tre costanti da determinare. Queste saranno fornite dalle relazioni costitutive e dalle condizioni di regolarità dei campi. Si osservi che $$N$$ e $$M$$ sono collegati da:

$$
M(S) = (N_{0} - N(S)) R + M_{0}. \tag{4.32}
$$

Supponendo l’anello omogeneo e a sezione costante, le relazioni costitutive di elasticità linearizzata si scrivono

$$
\varepsilon(S):= u'(S) - \frac{w(S)}{R} = \frac{N(S)}{EA}, \quad \omega'(S) = \frac{M(S)}{EI}, \quad \omega(S):= w'(S) + \frac{u(S)}{R}
$$

Gli spostamenti e la rotazione devono essere continui, anche nei punti in cui sono applicate le forze concentrate, il che richiede

$$
\left[\!\left[ u \right]\!\right]\left(\frac{\pi}{2}R\right) =
\left[\!\left[ w \right]\!\right]\left(\frac{\pi}{2}R\right) =
\left[\!\left[ \omega \right]\!\right]\left(\frac{\pi}{2}R\right) = 0, \quad
\left[\!\left[ u \right]\!\right]\left(\frac{3\pi}{2}R\right) =
\left[\!\left[ w \right]\!\right]\left(\frac{3\pi}{2}R\right) =
\left[\!\left[ \omega \right]\!\right]\left(\frac{3\pi}{2}R\right) = 0
$$

Inoltre, essendo l’anello integro, spostamenti e rotazione devono essere periodici, vale a dire

$$
u(0) = u(2\pi R), \quad w(0) = w(2\pi R), \quad \omega(0) = \omega(2\pi R)
$$

Continuità e periodicità della rotazione implicano

$$
0 = \int_{0}^{2\pi R} \omega'(S) d S = \int_{0}^{2\pi R} \frac{M(S)}{EI} d S
$$

Questa è la prima equazione per le costanti. Inoltre,

$$
\boldsymbol{\xi}' = \left( u' - \frac{w}{R} \right) \mathbf{t}_{\mathrm{R}} + \left( w' + \frac{u}{R} \right) \mathbf{n}_{\mathrm{R}} = \varepsilon \mathbf{t}_{\mathrm{R}} + R\omega \mathbf{t}_{\mathrm{R}}' \tag{4.33}
$$

continuità e periodicità dello spostamento danno

$$
0 = \int_{0}^{2\pi R} \boldsymbol{\xi}'(S) d S =
\int_{0}^{2\pi R} (\varepsilon(S) - R\omega'(S)) \mathbf{t}_{\mathrm{R}}(S) d S =
\int_{0}^{2\pi R} \left( \frac{N(S)}{EA} - \frac{M(S)R}{EI} \right) \mathbf{t}_{\mathrm{R}}(S) d S
$$

Usando (4.32) e che $$\int_{0}^{2\pi R} \mathbf{t}_{\mathrm{R}}(S) d S = \mathbf{0}$$, si trova

$$
\int_{0}^{2\pi R} N(S)\, \mathbf{t}_{\mathrm{R}}(S) d S = \mathbf{0}
$$

Otteniamo così altre due equazioni. Le tre costanti soddisfano

$$
\int_{0}^{2\pi R} M(S) d S = 0, \quad
\int_{0}^{2\pi R} N(S)\cos(S/R) d S = 0, \quad
\int_{0}^{2\pi R} N(S)\sin(S/R) d S = 0
$$

Il sistema è lineare in $$(N_0,\mathcal{T}_0,M_{0})$$ e ha soluzione

$$
N_{0} = \frac{\mathcal{F}}{2},\quad \mathcal{T}_{0}=0, \quad M_{0} = -\left( \frac{1}{2} - \frac{1}{\pi} \right) \mathcal{F}R
$$

La distribuzione degli sforzi interni è quindi

$$
N(S)=\frac{\mathcal{F}}{2}\left|\cos \frac{S}{R}\right|, \quad T(S)=-\frac{\mathcal{F} R}{2} \operatorname{sign}\left(\cos \frac{S}{R}\right) \sin \frac{S}{R}, \quad M(S)=\frac{\mathcal{F} R}{\pi}-\frac{\mathcal{F} R}{2}\left|\cos \frac{S}{R}\right|
$$

La Figura 4.25 mostra che $$N$$ e $$M$$ sono simmetrici rispetto agli assi del carico, mentre $$T$$ è antisimmetrico. La simmetria dipende dall’omogeneità dell’anello e si perde, per esempio, se le due metà sono costituite da materiali diversi.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-195.jpg)

*Figura 4.25 — Distribuzione degli sforzi interni nell’anello elastico integro nel regime dei piccoli spostamenti.*

Una volta noti gli sforzi, gli spostamenti si ricavano per integrazione e restano determinati a meno di un moto rigido infinitesimo. Non svolgiamo qui il calcolo.

### Caso dell’anello rotto

Le equazioni di equilibrio e le condizioni di estremità libera in $$S=0$$ e $$S=2\pi R$$ determinano gli sforzi interni. Nel regime dei piccoli spostamenti coincidono con quelli del problema rigido:

$$
\begin{array}{llll}
\forall S \in\left(0, \frac{\pi}{2} R\right] \cup\left(\frac{3 \pi}{2} R, 2 \pi R\right) &: & N(S)=0, & T(S)=0,
\end{array} \quad M(S)=0, \mathcal{F}, \quad T(S)=\mathcal{F} \sin (S / R), \quad M(S)=\mathcal{F} R \cos (S / R).
$$

Le relazioni costitutive e le condizioni di continuità sono le stesse dell’anello integro:

$$
\begin{aligned}
& \varepsilon(S):=u'(S)-\frac{w(S)}{R}=\frac{N(S)}{EA},\quad \omega'(S)=\frac{M(S)}{EI},\quad \omega(S):=w'(S)+\frac{u(S)}{R} \\
& \left[\!\left[ u \right]\!\right]\left(\frac{\pi}{2} R\right)=\left[\!\left[ w \right]\!\right]\left(\frac{\pi}{2} R\right)=\left[\!\left[ \omega \right]\!\right]\left(\frac{\pi}{2} R\right)=0, \quad \left[\!\left[ u \right]\!\right]\left(\frac{3 \pi}{2} R\right)=\left[\!\left[ w \right]\!\right]\left(\frac{3 \pi}{2} R\right)=\left[\!\left[ \omega \right]\!\right]\left(\frac{3 \pi}{2} R\right)=0
\end{aligned}
$$

Poiché l’anello è aperto, non si impongono condizioni di periodicità: spostamenti e rotazioni ai due estremi sono indipendenti.
In assenza di vincoli sugli spostamenti, la soluzione resta determinata a meno di un moto rigido infinitesimo $$\mathbf{c}+\omega_{0}\mathbf{e}_3\wedge\mathbf{x}_R(S)$$, con $$\mathbf{c}\in\mathbb{R}^2$$ e $$\omega_{0}\in\mathbb{R}$$.
La rotazione si ottiene, a meno della costante $$\omega_{0}$$, integrando la legge flessionale:

$$
\omega(S)=\omega_{0}+\int_{\pi R}^{S}\frac{M(\tilde{x}_3)}{EI}\, d\tilde{x}_3 =
\begin{cases}
\omega_{0} + \frac{\mathcal{F}R^{2}}{EI} & \text{ se } S\in(0,\pi R/2) \\
\omega_{0} + \frac{\mathcal{F}R^{2}}{EI} \sin(S/R) & \text{ se } S\in[\pi R/2, 3\pi R/2] \\
\omega_{0} - \frac{\mathcal{F}R^{2}}{EI} & \text{ se } S\in (3\pi R/2, 2\pi R)
\end{cases}
$$

La costante $$\omega_{0}$$ rappresenta la rotazione rigida infinitesima. Per calcolare lo spostamento usiamo la (4.33):

$$
\boldsymbol{\xi}'(S) = \varepsilon(S) \mathbf{t}_{\mathrm{R}}(S) + \omega(S) \mathbf{n}_{\mathrm{R}}(S)
$$

Questa relazione permette di integrare direttamente $$\boldsymbol{\xi}$$. Poiché $$\mathbf{n}_R=R\mathbf{t}_R'$$ e $$M=-NR$$,
$$\boldsymbol{\xi}' = \varepsilon \mathbf{t}_{\mathrm{R}} + R\omega \mathbf{t}_{\mathrm{R}}' = (\varepsilon - R\omega')\mathbf{t}_{\mathrm{R}} + (R\omega \mathbf{t}_{\mathrm{R}})' = \left(\frac{N}{EA} - \frac{MR}{EI}\right) \mathbf{t}_{\mathrm{R}} + (R\omega \mathbf{t}_{\mathrm{R}})' = \left(\frac{1}{EA} + \frac{R^{2}}{EI}\right) N \mathbf{t}_{\mathrm{R}} + (R\omega \mathbf{t}_{\mathrm{R}})'$$.
Integrando si ottiene

$$
\boldsymbol{\xi}(S) = \mathbf{c} + \omega_{0} R \mathbf{e}_{2} + \omega(S) R \mathbf{t}_{\mathrm{R}}(S) + \left( \frac{1}{EA} + \frac{R^{2}}{EI} \right) \int_{\pi R}^{S} N(\tilde{x}_3) \mathbf{t}_{\mathrm{R}}(\tilde{x}_3) d\tilde{x}_3
$$

dove $$\mathbf{c}$$ è una traslazione arbitraria. Poiché $$\mathbf{t}_R(S)=-\sin(S/R)\mathbf{e}_1+\cos(S/R)\mathbf{e}_2$$, l’integrale è immediato:

1. nel primo quarto $$(0,\pi R/2)$$ lo spostamento è rigido;

$$
\boldsymbol{\xi}(S) = \mathbf{c} + \omega_{0} R \mathbf{e}_{2} + \left(1 + \frac{I}{A R^{2}}\right) \frac{\mathcal{F} R^{2}}{2EI} \left( R \mathbf{e}_{1} + \frac{\pi R}{2} \mathbf{e}_{2} \right ) + \left( \omega_{0} + \frac{\mathcal{F} R^{2}}{EI} \right ) \mathbf{e}_{3} \wedge \mathbf{x}_{\mathrm{R}}(S)
$$

2. nel tratto $$(\pi R/2,3\pi R/2)$$ lo spostamento è

$$
\boldsymbol{\xi}(S)=\mathbf{c} + \omega_{0} R \mathbf{e}_{2} - \left( 1 + \frac{I}{A R^{2}}\right) \frac{\mathcal{F} R^{2}}{2EI} ( S - \pi R ) \mathbf{e}_{2} + \left( \omega_{0} + \left(1 - \frac{I}{A R^{2}}\right) \frac{\mathcal{F} R^{2}}{2 EI} \sin \frac{S}{R} \right ) \mathbf{e}_3 \wedge \mathbf{x}_{\mathrm{R}}(S)
$$

3. nell’ultimo quarto $$(3\pi R/2,2\pi R)$$ lo spostamento è rigido;

$$
\boldsymbol{\xi}(S)=\mathbf{c} + \omega_{0} R \mathbf{e}_{2} + \left(1 + \frac{I}{A R^{2}} \right ) \frac{\mathcal{F} R^{2}}{2EI} \left ( R \mathbf{e}_{1} - \frac{\pi R}{2} \mathbf{e}_{2} \right ) + \left( \omega_{0} - \frac{\mathcal{F} R^{2}}{EI} \right ) \mathbf{e}_3 \wedge \mathbf{x}_{\mathrm{R}}(S)
$$

I due estremi, coincidenti in $$R\mathbf{e}_1$$ nella configurazione di riferimento, si separano sotto il carico. L’apertura è

$$
\boldsymbol{\xi}(0)-\boldsymbol{\xi}(2\pi R)=\left(2 + \left(1 + \frac{I}{A R^{2}}\right)\frac{\pi}{2}\right) \frac{\mathcal{F} R^{2}}{EI} R \mathbf{e}_{2}
$$

> **Nota.** La traslazione $$\mathbf{c}$$ e la rotazione $$\omega_{0}$$ rappresentano il moto rigido infinitesimo dell’anello.

Per simmetria l’apertura è diretta lungo $$\mathbf{e}_2$$ ed è proporzionale a $$\mathcal{F}$$. Per un anello snello, $$I/(AR^2)$$ è trascurabile e l’effetto dell’estensione può essere omesso.
L’approssimazione dei piccoli spostamenti richiede

$$
\mathcal{F}\ll \frac{EI}{R^{2}}:= \mathcal{F}_{0}
$$

La quantità $$\mathcal{F}_0$$ ha l’ordine del carico critico di Eulero dell’anello. Per la mensola di Galileo l’approssimazione resta accurata fino a carichi dell’ordine di $$\mathcal{F}_0/4$$. La Figura 4.32 mostra la configurazione per $$\mathcal{F}=\mathcal{F}_0/5$$, scelta in modo che $$\boldsymbol{\xi}(\pi R)=\mathbf{0}$$ e $$\omega(\pi R)=0$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-197.jpg)

*Figura 4.32 — Configurazione di equilibrio dell’anello aperto nel quadro dei piccoli spostamenti per $$\mathcal{F}=\mathcal{F}_{0}/5$$.*

---

[← 4.5 Statica delle aste e degli archi elasticamente flessibili](4-5-statica-delle-aste-e-degli-archi-elasticamente-flessibili.md) · [Indice](../README.md) · [5.1 Movimenti virtuali →](../capitolo-5/5-1-movimenti-virtuali.md)
