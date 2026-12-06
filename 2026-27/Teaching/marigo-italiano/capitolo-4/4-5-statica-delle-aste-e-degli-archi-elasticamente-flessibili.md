---
title: "4.5 Statica delle aste e degli archi elasticamente flessibili"
versione: 2
stato: revisione editoriale completa
---

# 4.5 Statica delle aste e degli archi elasticamente flessibili

[Convenzioni di notazione](../concordanza-notazione.md)

[← 4.4 Statica delle barre inflessibili o non flesse](4-4-statica-delle-barre-inflessibili-o-non-flesse.md) · [Indice](../README.md) · [4.6 Caso dei piccoli spostamenti →](4-6-caso-dei-piccoli-spostamenti.md)

---

## Orientamento

La sezione sviluppa 4.5.1 il problema del instabilità di eulero, 4.5.2 varianti del problema del carico critico di eulero, 4.5.3 il problema della trave di galileo.

**Contenuti**

- 4.5.1 Il problema del instabilità di Eulero
- Influenza delle condizioni al contorno
- Effetto dell'estensibilità
- 4.5.2 Varianti del problema del carico critico di Eulero
- 4.5.3 Il problema della trave di Galileo
- Quadro dello studio e formulazione del problema ai limiti
- Il problema ridotto e classificazione in funzione dell'intensità del carico
- Carico debole
- Carico moderato
- Carico forte
- Carico estremo
- Studio comparativo

## 4.5.1 Il problema dell'instabilità di Eulero

L'instabilità può produrre una variazione improvvisa della configurazione di una struttura snella. Consideriamo il problema dell'elastica, formulato da Eulero nel 1744: un'asta rettilinea, inestensibile ed elasticamente flessibile, soggetta a compressione. La configurazione rettilinea perde stabilità quando la forza raggiunge un valore critico $$\mathcal{F}_{0}$$ e da essa si diramano configurazioni inflesse.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-148.jpg)

*Ritratto di Leonhard Euler di

Jakob Emanuel Handmann (1753)*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-148%281%29.jpg)

*Figura 4.12 — Instabilità dell'elastica: configurazione rettilinea per un carico inferiore al valore critico e configurazione inflessa oltre il valore critico.*

### L'elastica incastrata e caricata

L’obiettivo di questa sezione è trattare in modo completo il problema modello dell’elastica considerato da Eulero.

1. Formulazione iniziale. Consideriamo un’asta inestensibile di lunghezza $$\ell_R$$, elasticamente flessibile con modulo di rigidezza a flessione $$\mathrm{EI}$$, la configurazione di riferimento naturale rettilinea è $$\mathbf{x}_R(S)=S\mathbf{e}_1,\, S\in (0, \ell_R)$$. L’estremità $$S=0$$ è incastrata in $$\mathbf{O}$$ lungo $$\mathbf{e}_1$$; l’altra estremità $$S=\ell_R$$ è soggetta alla forza $$\mathcal{F}=-\mathcal{F}\mathbf{e}_1$$, di direzione fissa e intensità assunta come parametro di carico, segno negativo per cui $$\mathcal{F}>0$$ significa compressione. La gravità è trascurata. Il problema ai limiti risulta quindi:

> **Definizione 4.9 (Il problema ai limiti dell’elastica).** Per $$\mathcal{F}\in \mathbb{R}$$ dato, trovare $$S\mapsto (\mathbf{x}(S), \alpha(S))$$ e $$S\mapsto (\mathbf{R}(S), M(S))$$ che soddisfano

1. le relazioni geometriche su $$(0, \ell_R):\quad \mathbf{x}'(S)=\cos\alpha(S)\mathbf{e}_1+\sin\alpha(S)\mathbf{e}_2$$
1. gli sforzi interni su $$(0, \ell_R):\quad \mathbf{R}(S) = N(S)\mathbf{x}'(S) + T(S)\mathbf{e}_3 \wedge \mathbf{x}'(S)$$
1. le equazioni di equilibrio su $$(0, \ell_R)$$:

   $$
   \begin{cases}
   \mathbf{R}'(S)=0, \\
   M'(S)+T(S)=0.
   \end{cases}
   $$

1. condizioni ai limiti in $$0$$ e $$\ell_R:~ \mathbf{x}(0)=\mathbf{0},~\alpha(0)=0$$; $$\mathbf{R}(\ell_R)=-\mathcal{F}\mathbf{e}_1,~M(\ell_R)=0$$
1. la legge costitutiva su $$(0, \ell_R):~ M(S) = \mathrm{EI}\,\alpha'(S)$$

Si noti che la condizione di inestensibilità è sempre soddisfatta poiché $$\|\mathbf{x}'(S)\|=1$$.

2. Formulazione ridotta. L’equilibrio locale delle forze impone che la forza interna $$\mathbf{R}(S)$$ sia costante. La condizione finale fissa tale costante uguale alla forza applicata. Proiettando secondo tangente e normale:

$$
\mathbf{R}(S) = -\mathcal{F}\mathbf{e}_1, \quad N(S) = -\mathcal{F}\cos\alpha(S), \quad T(S) = \mathcal{F}\sin\alpha(S) \quad \forall S\in(0, \ell_R)
$$

Sostituendo nell’equilibrio dei momenti e usando le condizioni al bordo in $$0$$ e $$\ell_R$$, si ottiene il sistema differenziale per l’angolo tangente $$S\mapsto \alpha(S)$$:

$$
\text{(Problema ridotto dell’elastica)}\quad \left\{
\begin{array}{l}
\mathrm{EI}\,\alpha''(S) + \mathcal{F}\sin\alpha(S)=0\quad S\in(0, \ell_R) \tag{4.15}\\
\alpha(0)=0,\quad \alpha'(\ell_R)=0
\end{array}
\right.
$$

Una volta risolto, si ottiene la configurazione d’equilibrio con una semplice integrazione:

$$
\mathbf{x}(S)=\left(\int_0^S\cos\alpha(\zeta)d\zeta\right)\mathbf{e}_1+\left(\int_0^S\sin\alpha(\zeta)d\zeta\right)\mathbf{e}_2
$$

Tutto si riduce alla soluzione di (4.15).

3. Metodo di risoluzione. La funzione $$\alpha\equiv0$$ è soluzione per ogni valore della forza e definisce il ramo fondamentale. Cerchiamo le altre configurazioni con il metodo del tiro. Per valori assegnati di $$\mathcal{F}$$ e dell'angolo finale $$\alpha_{\ell}\in[-\pi,\pi]$$, sostituiamo alla condizione in $$S=0$$ il dato $$\alpha(\ell_R)=\alpha_{\ell}$$ e consideriamo il problema di Cauchy

$$
\left\{
\begin{array}{l}
\mathrm{EI}\,\alpha''(S) + \mathcal{F}\sin\alpha(S)=0\quad S\in(0,\ell_R) \tag{4.16}\\
\alpha(\ell_R)=\alpha_\ell,\quad \alpha'(\ell_R)=0
\end{array}
\right.
$$

con $$\mathcal{F}\in\mathbb{R}$$ e $$\alpha_\ell \in [-\pi, \pi]$$ dati. Questo problema ha soluzione unica, dipendente dai dati $$\mathcal{F}$$ e $$\alpha_\ell$$. Chiamiamola $$\alpha[\mathcal{F},\alpha_\ell](S)$$. Affinché sia soluzione del problema ai limiti ridotto, si richiede

$$
\alpha[\mathcal{F},\alpha_\ell](0)=0. \tag{4.17}
$$

Così, per ogni $$\mathcal{F}$$, ogni $$\alpha_\ell$$ che soddisfa (4.17) dà una, e una sola, soluzione per il problema dell’elastica. Viceversa, ogni soluzione del problema soddisfa (4.17). Lo studio del numero di soluzioni si riconduce quindi all’analisi di (4.17). Di ciò ci occuperemo nei prossimi paragrafi.

4. Calcolo diretto del carico critico e dei punti di biforcazione. Non serve risolvere il problema non lineare completo per trovare il carico critico: basta linearizzare (sostituendo $$\sin\alpha \rightarrow \alpha$$ in (4.15)), ottenendo il cosiddetto problema di biforcazione. Si cercano quindi $$\mathcal{F}$$ e $$S\mapsto\alpha(S)$$ tali che

$$
\text{(Problema di biforcazione dell’elastica)} \left\{
\begin{array}{l}
\alpha \not\equiv 0 \tag{4.18}\\
\mathrm{EI}\,\alpha''(S) + \mathcal{F} \alpha(S) = 0,\quad S\in(0,\ell_R)\\
\alpha(0)=0, \quad \alpha'(\ell_R)=0
\end{array}
\right.
$$

> **Proposizione 4.6 (Carico critico di instabilità, modo di instabilità e punti di biforcazione).** Il problema di biforcazione mostra l’esistenza di una sequenza crescente di punti di biforcazione sulla traiettoria fondamentale, con valori e modi dati da

$$
\mathcal{F}_n = (2n+1)^2\frac{\pi^2\mathrm{EI}}{4\ell_R^2},\quad \alpha_n(S) = \alpha_\ell\sin\left((2n+1) \frac{\pi S}{2\ell_R}\right),\quad \alpha_\ell\in\mathbb{R},\, n\in\mathbb{N}
$$

Il primo punto di biforcazione corrisponde al carico critico $$\mathcal{F}_0$$ e al modo $$\alpha_0(S)$$:

$$
\mathcal{F}_0 = \frac{\pi^2 \mathrm{EI}}{4\ell_R^2},\quad \alpha_0(S) = \alpha_\ell \sin\left( \frac{\pi S}{2\ell_R} \right)
$$

dove $$\alpha_\ell$$ è arbitraria in questa trattazione linearizzata.

**Dimostrazione.** Il problema linearizzato è un problema di valori propri: la forza $$\mathcal{F}$$ è l’autovalore, $$S\mapsto\alpha(S)$$ In questo caso, soluzione è elementare. $$\mathcal{F}$$ dev’essere strettamente positiva. Infatti, moltiplicando per $$\alpha(S)$$ e integrando su $$(0,\ell_R)$$, dopo un’integrazione per parti e usando le condizioni al bordo:

$$
\mathcal{F} \int_0^{\ell_R} \alpha(S)^2 d S = -\int_0^{\ell_R} \mathrm{EI}\,\alpha''(S)\alpha(S) d S = + \int_0^{\ell_R} \mathrm{EI}\,(\alpha'(S))^2 d S > 0
$$

> **Nota.** 1. Si può anche assegnare $$\alpha'(0)=\kappa_{0}$$ e risolvere il problema di Cauchy corrispondente alle due condizioni a $$0$$.

Quindi $$\mathcal{F}>0$$. La soluzione generale è

$$
\alpha(S) = a\cos\left( \sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S \right) + b\sin\left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)
$$

La condizione $$\alpha(0)=0$$ impone $$a=0$$, e la condizione $$\alpha'(\ell_R)=0$$

$$
b\cos\left( \sqrt{\frac{\mathcal{F}}{\mathrm{EI}}}\, \ell_R \right) = 0
$$

Poiché $$\alpha\not\equiv 0$$, $$b\neq 0$$, perciò deve annullarsi il coseno. Ciò dà la famiglia di valori propri

$$
\mathcal{F}_n = (2n+1)^2 \frac{\pi^2 \mathrm{EI}}{4\ell_R^2},\quad n\in\mathbb{N}
$$

Il corrispondente modo proprio

$$
\alpha_n(S)=\alpha_\ell\sin\left( (2n+1) \frac{\pi S}{2\ell_R} \right),\, \alpha_\ell\in\mathbb{R}
$$

dove l’ampiezza $$\alpha_\ell$$ è arbitraria. Riassumendo,
Si può anche calcolare la configurazione d’equilibrio associata a ciascun modo proprio, mediante semplice integrazione. Poiché le formule sono buone approssimazioni solo per piccoli valori di $$\alpha_\ell$$, si può porre $$\cos\alpha_n(S)\simeq 1$$ e $$\sin\alpha_n(S)\simeq \alpha_n(S)$$. Si ottiene così

$$
\mathbf{x}_n(S) \approx S\mathbf{e}_1+\frac{2\alpha_\ell}{(2n+1)\pi}\left[1-\cos\left((2n+1) \frac{\pi S}{2\ell_R}\right)\right]\mathbf{e}_2\tag{4.19}
$$

> **Nota.** 1. Si sottolinea che queste branche biforcate e modi di biforcazione sono solo approssimazioni (a causa della linearizzazione) delle vere branche biforcate e veri modi di biforcazione. Solo i punti di biforcazione sono esatti. Inoltre non si può sapere, a questo stadio, quale sia la vera configurazione di equilibrio; occorrerà uno studio sulla stabilità.

Il modo di instabilità dà soltanto la forma della configurazione inflessa presso il carico critico: l’ampiezza e la forma reale verranno determinati risolvendo il problema non lineare completo.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-152.jpg)


*Figura 4.13 - A sinistra: diagramma di biforcazione nel piano $$(\mathcal{F},\alpha_{\ell})$$ presso il ramo fondamentale dell’elastica. A destra: configurazioni di equilibrio associate ai modi di instabilità, normalizzati in modo che $$\lvert\alpha_n(\ell_{\mathrm{R}})\rvert=\pi/4$$ per ogni $$n$$.*

5. Calcolo esatto delle branche biforcate. Per simmetria, $$\alpha[\mathcal{F},-\alpha_\ell]=-\alpha[\mathcal{F},\alpha_\ell]$$; studiamo quindi $$\alpha_\ell\in(0,\pi]$$. Moltiplicando la (4.16) per $$\alpha'(S)$$ otteniamo la derivata di un integrale primo:

$$
0= \mathrm{EI}\,\alpha''(S)\alpha'(S)+\mathcal{F}\sin(\alpha(S))\alpha'(S) = \frac{d}{d S}\left( \frac{1}{2}\mathrm{EI} (\alpha'(S))^2 - \mathcal{F}\cos(\alpha(S)) \right),\quad \forall S\in(0,\ell_R)
$$

La costante d’integrazione si esprime tramite i dati in $$\ell_R$$ e si ottiene una equazione tipo $$\alpha'^2 = \varphi(\alpha)$$:

$$
\mathrm{EI} (\alpha'(S))^2 = 2\mathcal{F}\left(\cos\alpha - \cos\alpha_\ell\right),\tag{4.20}
$$

equazione differenziale del primo ordine a variabili separabili. Si può rappresentare nel piano delle fasi $$(\alpha,\alpha')$$, la relazione fra $$\alpha$$ e $$\alpha'$$ fornendo una curva chiusa che dipende dal parametro di tiro $$\alpha_\ell$$ e dalla forza $$\mathcal{F}$$, vedi Figura 4.14.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-153.jpg)


*Figura 4.14 - Piano delle fasi: relazione fra $$\alpha'$$ e $$\alpha$$ per diversi valori del parametro di tiro $$\alpha_{\ell}$$; interpretazione grafica dell’integrazione dell’equazione differenziale per un valore assegnato di $$\alpha_{\ell}$$.*

Nel piano delle fasi percorriamo la curva in senso antiorario: $$\alpha$$ cresce quando $$\alpha'>0$$ e decresce quando $$\alpha'<0$$. La condizione $$\alpha(0)=0$$ individua i punti iniziali $$\mathbf{A}$$ e $$\mathbf{A}'$$, mentre $$\alpha(\ell_R)=\alpha_\ell$$ individua il punto finale $$\mathbf{B}$$. I percorsi successivi contengono un numero dispari di quarti di giro. A ogni quarto di giro corrisponde la lunghezza fisica

$$
\ell:= \sqrt{\frac{\mathrm{EI}}{\mathcal{F}}}K(\alpha_\ell)\qquad \text{con}\quad K(\alpha_\ell):= \int_0^{\alpha_\ell} \frac{d\alpha}{\sqrt{2(\cos\alpha - \cos\alpha_\ell)}}
$$

L’integrale $$K(\alpha_\ell)$$ è un integrale ellittico di prima specie. Con il cambio di variabile $$\sin(\alpha/2) = \sin(\alpha_\ell/2)\sin\theta$$ con $$\theta$$ da $$0$$ a $$\pi/2$$ quando $$\alpha$$ va da $$0$$ a $$\alpha_\ell$$, diventa

$$
K(\alpha_\ell) = \int_0^{\pi/2} \frac{d\theta}{\sqrt{1 - \sin^2(\alpha_\ell/2)\sin^2\theta}}
$$

In questa forma è chiaro che $$K(\alpha_\ell)$$ cresce da $$\pi/2$$ a $$+\infty$$ al crescere di $$\alpha_\ell$$ da $$0$$ a $$\pi$$.
Dato che nello spazio fisico occorre percorrere la distanza $$\ell_R$$ in $$(2n+1)$$ quarti dello spazio delle fasi, la $$n$$-esima branca soluzione del problema è allora $$(2n+1)\ell = \ell_R$$, che si traduce nella relazione tra forza e parametro di tiro:

$$
\mathcal{F} = (2n+1)^2 K(\alpha_\ell)^2 \frac{\mathrm{EI}}{\ell_R^2},\quad n \in \mathbb{N}, \,\alpha_\ell \in (-\pi, \pi)\tag{4.21}
$$

dove, per simmetria, si includono i valori negativi di $$\alpha_\ell$$. Poiché $$K(0) = \pi/2$$ si ritrovano, per $$\alpha_\ell$$, i valori dei punti di biforcazione $$\mathcal{F}_n$$ già calcolati. Così si sono ottenute le traiettorie esatte passanti per i punti di biforcazione, e in effetti tutte le branche possibili poiché la costruzione via tiro è esaustiva. Le prime cinque branche sono rappresentate nella Figura 4.15.
Si noti:

1. Non esistono branche per valori negativi di $$\mathcal{F}$$, cioè per trazione; il instabilità di un mezzo curvilineo avviene solo in compressione;
1. Ogni branca incontra la fondamentale nel punto di biforcazione calcolato nell’analisi lineare; il diagramma di biforcazione della figura 4.13 è uno “zoom” del vero diagramma vicino alla branca fondamentale;
1. Non ci sono biforcazioni secondarie sulle branche biforcate;
1. Le branche sono simmetriche: la trave può instabilizzarsi a destra o sinistra. Solo le imperfezioni o la dinamica potranno determinare il lato;
1. Tutte le branche convergono verso $$\alpha_\ell = \pm \pi$$ quando $$\mathcal{F}$$ tende a infinito. Vedremo che questo corrisponde a una configurazione d’equilibrio simile a quella di un filo inestensibile;
1. Resta da stabilire quali branche sono stabili: lo si vedrà nel capitolo 5 dopo aver dato un criterio di stabilità energetica.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-154.jpg)


*Figura 4.15 — Primi cinque rami esatti dell'elastica nel piano $$(\mathcal{F},\alpha_{\ell})$$.*

6. Configurazioni di equilibrio inflesse. Consideriamo un valore di $$\mathcal{F}$$ superiore al carico critico $$\mathcal{F}_0$$. Esistono due valori possibili $$\pm \alpha_\ell$$ dell’angolo tangente all’estremità $$\ell_R$$ che sono soluzioni di

$$
\mathcal{F}=K(\alpha_\ell)^2 \frac{\mathrm{EI}}{\ell_R^2} \qquad \text{(Relazione tra forza e angolo tangente a $$\ell_R$$)}\tag{4.22}
$$

e appartengono alla prima branca biforcata ($$n=0$$). Scegliamo $$\alpha_\ell\in(0,\pi)$$. Il problema di Cauchy (4.16) ha una sola soluzione per questo dato finale e, poiché la (4.22) garantisce $$\alpha(0)=0$$, tale soluzione soddisfa il problema ai limiti. Nel piano delle fasi essa percorre il primo quarto di giro da $$\mathbf{A}$$ a $$\mathbf{B}$$; pertanto $$\alpha'>0$$ e dalle (4.20) e (4.22) ricaviamo

$$
\frac{d \alpha}{\sqrt{2\left(\cos \alpha-\cos \alpha_{\ell}\right)}}=\mathrm{K}\left(\alpha_{\ell}\right) \frac{d S}{\ell_{\mathrm{R}}} \tag{4.23}
$$

Integrando e tenendo conto della condizione di incastro in $$S=0$$, si ottiene $$S$$ in funzione di $$\alpha$$, la vita $$\alpha \mapsto S(\alpha)$$, che è l'inversa della funzione $$S \mapsto \alpha(S)$$:

$$
S(\alpha)=\frac{\ell_{\mathrm{R}}}{\mathrm{~K}\left(\alpha_{\ell}\right)} \int_{0}^{\alpha} \frac{d \beta}{\sqrt{2\left(\cos \beta-\cos \alpha_{\ell}\right)}}
$$

l'integrale è un integrale ellittico di prima specie che può anche essere trasformato tramite il cambiamento di variabile $$\alpha \rightarrow \theta$$. Per determinare la posizione, si utilizza la definizione del vettore tangente $$\mathbf{x}^{\prime}=\cos \alpha \mathbf{e}_{1}+\sin \alpha \mathbf{e}_{2}$$ e anche qui si ottiene naturalmente una parametrizzazione della configurazione d'equilibrio non tramite l'ascissa curvilinea ma tramite l'angolo tangente. Infatti, utilizzando la (4.23) si ottiene

$$
\left\{\begin{array}{l}
d x_{1}=\cos \alpha\, d S=\frac{\ell_{\mathrm{R}}}{\mathrm{~K}\left(\alpha_{\ell}\right)} \frac{\cos \alpha\, d \alpha}{\sqrt{2\left(\cos \alpha-\cos \alpha_{\ell}\right)}} \\
d x_{2}=\sin \alpha\, d S=\frac{\ell_{\mathrm{R}}}{\mathrm{~K}\left(\alpha_{\ell}\right)} \frac{\sin \alpha\, d \alpha}{\sqrt{2\left(\cos \alpha-\cos \alpha_{\ell}\right)}}
\end{array}\right.
$$

Integrando e tenendo conto della condizione di fissaggio in $$\mathbf{O}$$, si ottiene la curva parametrizzata tramite l'angolo tangente:

$$
\mathbf{x}(\alpha)=\frac{\ell_{\mathrm{R}}}{\mathrm{~K}\left(\alpha_{\ell}\right)}\left(\int_{0}^{\alpha} \frac{\cos \beta d \beta}{\sqrt{2\left(\cos \beta-\cos \alpha_{\ell}\right)}} \mathbf{e}_{1}+\left(\sin \frac{\alpha_{\ell}}{2}-\sqrt{\sin ^{2} \frac{\alpha_{\ell}}{2}-\sin ^{2} \frac{\alpha}{2}}\right) \mathbf{e}_{2}\right), \tag{4.24}
$$

Il primo integrale (che fornisce $$x_{1}$$) può essere espresso in termini di integrali ellittici del primo e secondo tipo. In sintesi, a un valore della forza $$\mathcal{F}>\mathcal{F}_{0}$$ si associa il valore di $$\alpha_{\ell}>0$$ dato dalla (4.22) e la configurazione di equilibrio parametrizzata tramite $$\alpha$$ data dalla (4.24).

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-156.jpg)

*Figura 4.16 - A sinistra: configurazioni di equilibrio dell’elastica sul primo ramo biforcato per diversi valori della forza applicata, indicati in rapporto al carico critico $$\mathcal{F}_{0}$$. A destra: confronto fra configurazioni esatte, in linea continua, e approssimate, in linea tratteggiata, per valori della forza prossimi al carico critico. Le configurazioni approssimate si ottengono dalla (4.19) usando il valore esatto dell’angolo tangenziale all’estremità.*

La figura 4.16 mostra che il modo linearizzato approssima la configurazione inflessa quando la forza è prossima al carico critico. La deflessione cresce rapidamente oltre $$\mathcal{F}_{0}$$: per $$\mathcal{F}=1.1\mathcal{F}_{0}$$ si ha già $$x_{2}(\ell_{\mathrm{R}})\approx\ell_{\mathrm{R}}/2$$. All'aumentare della forza l'asta si orienta verso il semiasse negativo $$x_{1}$$, salvo una regione prossima all'incastro.

6. Comportamento asintotico per grandi valori di $$\mathcal{F}$$. Confrontiamo l'elastica con un filo inestensibile. Per il filo, $$\mathbf{R}(S)=-\mathcal{F}\mathbf{e}_{1}$$ e il momento flettente è nullo; l'equilibrio dei momenti impone quindi $$T=0$$:

$$
\text { Equilibrio di un filo inestensibile: } \forall S \in\left(0, \ell_{\mathrm{R}}\right), \quad\left\{\begin{array}{l}
N(S)=-\mathcal{F} \cos \alpha(S) \\
T(S)=\mathcal{F} \sin \alpha(S)=0
\end{array}\right. \text {, }
$$

Per il filo non imponiamo l'orientamento all'estremità. La condizione di stabilità $$N\geq0$$ seleziona $$\alpha(S)=\pi$$ e, fissando $$\mathbf{x}(0)=\mathbf{O}$$, otteniamo $$\mathbf{x}^{*}(S)=-S\mathbf{e}_{1}$$.

Per l'elastica, quando $$\mathcal{F}\gg\mathcal{F}_{0}$$, l'angolo tende a $$\pi$$ lontano dall'incastro, mentre la condizione $$\alpha(0)=0$$ produce uno strato limite. La figura 4.16 mostra questo comportamento per $$\mathcal{F}=50\mathcal{F}_{0}$$.
Associamo ad ogni valore di $$\mathcal{F}$$ della forza applicata una lunghezza caratteristica $$\ell$$ ponendo

$$
\ell:=\sqrt{\frac{\pi^{2} \mathrm{EI}}{4 \mathcal{F}}} \quad \text { (lunghezza caratteristica della forza applicata). }
$$

Ne consegue che $$\ell=\ell_{\mathrm{R}}$$ quando $$\mathcal{F}=\mathcal{F}_{0}$$, e quindi, maggiore è la forza applicata rispetto al carico critico, minore è la lunghezza caratteristica rispetto alla lunghezza della trave. Riscriviamo il problema ridotto dell'elastica (4.15) evidenziando $$\ell$$:

$$
\left\{\begin{array}{l}
\frac{4 \ell^{2}}{\pi^{2}} \frac{d^{2} \alpha}{d S^{2}}(S)+\sin \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \tag{4.25}\\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Quando $$\ell/\ell_{\mathrm{R}}$$ è piccolo, il parametro moltiplica la derivata di ordine più elevato e il problema è singolarmente perturbato. Il limite $$\ell\to0$$ restituisce il modello del filo, che non controlla la curvatura e non può soddisfare la condizione $$\alpha(0)=0$$ insieme con $$\alpha=\pi$$ nel tratto interno. Partendo dall'integrale primo (4.20) otteniamo

$$
\left\{\begin{array}{l}
\frac{\ell^{2}}{\pi^{2}} \alpha^{\prime 2}=\sin ^{2}\left(\alpha_{\ell} / 2\right)-\sin ^{2}(\alpha / 2) \quad \text { in } \quad\left(0, \ell_{\mathrm{R}}\right) \tag{4.26}\\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0, \quad \alpha\left(\ell_{\mathrm{R}}\right)=\alpha_{\ell}
\end{array}\right.
$$

con $$\alpha_{\ell}$$ legato a $$\ell$$ dalla relazione

$$
\int_{0}^{\pi / 2} \frac{d \theta}{\sqrt{1-\sin ^{2} \frac{\alpha_{\ell}}{2} \sin ^{2} \theta}}=\frac{\pi \ell_{R}}{2 \ell}
$$

Per studiare il fenomeno di strato limite, ci poniamo su scale di lunghezza dell'ordine di $$\ell$$. (Si potrebbe formalizzare ciò effettuando il cambio di variabile $$\zeta=S / \ell$$, ma questo
renderebbe inutilmente pesante la notazione e la presentazione.) Poiché $$\ell_{\mathrm{R}}$$ è molto maggiore di $$\ell$$, l'estremità $$S=\ell_{\mathrm{R}}$$ viene mandata all'infinito e si lavora sulla semiretta ( $$0, \infty$$ ). Poiché $$\alpha_{\ell}$$ tende a $$\pi$$ quando $$\ell$$ tende a zero, si sostituisce formalmente $$\alpha_{\ell}$$ con $$\pi$$ nelle relazioni precedenti ottenendo infine il

$$
\text { Problema di strato limite per l'elastica: }\left\{\begin{array}{l}
\ell^{2} \alpha^{\prime}(S)^{2}=\pi^{2} \cos ^{2}(\alpha(S) / 2), \quad \forall S \in(0,+\infty) \\
\alpha(0)=0, \quad \alpha(+\infty)=\pi
\end{array}\right.
$$

Nel piano delle fasi questo è il limite $$\alpha_{\ell}=\pi$$ della figura 4.14. Il percorso da $$\mathbf{A}$$ a $$\mathbf{B}$$ richiede una distanza fisica infinita e ha $$\alpha'>0$$; pertanto $$\ell\alpha'=\pi\cos(\alpha/2)$$. Integrando con $$\alpha(0)=0$$ otteniamo

$$
\alpha(S)=2 \arcsin \left(\operatorname{th} \frac{\pi S}{2 \ell}\right), \quad S \in(0,+\infty)
$$

La configurazione di equilibrio $$S \mapsto \mathbf{x}(S)$$ si ottiene per integrazione a partire dalla definizione del vettore tangente

$$
x_{1}^{\prime}(S)=\cos \alpha(S)=\left(1-2 \operatorname{th}^{2} \frac{\pi S}{2 \ell}\right), \quad x_{2}^{\prime}(S)=\sin \alpha(S)=\frac{2 \operatorname{sh} \frac{\pi S}{2 \ell}}{\operatorname{ch}^{2} \frac{\pi S}{2 \ell}}
$$

L'integrazione non presenta difficoltà e grazie alla condizione di vincolo $$\mathbf{x}(0)=\mathbf{0}$$ si ottiene infine

$$
\mathbf{x}(S)=\left(\boxed{-S}+\frac{4 \ell}{\pi} \operatorname{th} \frac{\pi S}{2 \ell}\right) \mathbf{e}_{1}+\left(0+\frac{4 \ell}{\pi}\left(1-\frac{1}{\operatorname{ch} \frac{\pi S}{2 \ell}}\right)\right) \mathbf{e}_{2}, \quad S \in(0,+\infty)
$$

Notiamo che si sono ottenute espressioni esplicite, contrariamente alla soluzione esatta che conteneva integrali ellittici da calcolare numericamente. Si riconosce nell'espressione della configurazione di equilibrio la configurazione corrispondente ad un filo inestensibile, che sono i termini racchiusi in verde: $$\mathbf{x}^{*}(S)=-S \mathbf{e}_{1}$$. Se si prende questa configurazione $$\mathbf{x}^{*}$$ come configurazione di riferimento, allora il campo di spostamento $$\boldsymbol{\xi}$$ corrisponde ai termini racchiusi in rosso e rappresenta il correttore dello strato limite:

$$
\boldsymbol{\xi}(S)=\frac{4 \ell}{\pi} \operatorname{th} \frac{\pi S}{2 \ell} \mathbf{e}_{1}+\frac{4 \ell}{\pi}\left(1-\frac{1}{\operatorname{ch} \frac{\pi S}{2 \ell}}\right) \mathbf{e}_{2}, \quad S \in(0,+\infty)
$$

La sua ampiezza è dell’ordine di $$\ell$$ e si può osservare che il vettore spostamento $$\boldsymbol{\xi}(S)$$ descrive un quarto di cerchio quando $$S$$ cresce da $$0$$ all’infinito. Precisamente, si ha

$$
w^{2}+\left(\frac{4 \ell}{\pi}-a_{2}\right)^{2}=\frac{16 \ell^{2}}{\pi^{2}}
$$

il vettore spostamento si trova sul cerchio di centro $$(0,4 \ell / \pi)$$ e raggio $$4 \ell / \pi$$. Descrive rapidamente tale quarto di cerchio poiché parte da $$(0,0)$$ per $$S=0$$ e arriva praticamente al punto $$(4 \ell / \pi, 4 \ell / \pi)$$
per $$S=4 \ell$$, vedi figura 4.17. In altre parole, la trave differisce praticamente dalla configurazione di equilibrio di un filo solamente per una traslazione globale $$\frac{4 \ell}{\pi}\left(\mathbf{e}_{1}+\mathbf{e}_{2}\right)$$ non appena $$S > 4 \ell$$.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-159.jpg)

*Figura 4.17 - Configurazione di equilibrio per grandi valori della forza applicata $$\mathcal{F}$$. A sinistra: campo di spostamento rispetto alla configurazione di un filo inestensibile; i segni rossi indicano l’ascissa curvilinea. A destra: confronto fra le configurazioni esatte, in rosso continuo, e quelle ottenute dal problema di strato limite, in blu tratteggiato.*

L'approssimazione di strato limite è costruita per $$\ell\ll\ell_{\mathrm{R}}$$. La figura 4.17 mostra che la differenza dalla soluzione esatta è già piccola per $$\ell<\ell_{\mathrm{R}}/2$$, cioè $$\mathcal{F}>4\mathcal{F}_{0}$$, e diventa trascurabile per $$\ell<\ell_{\mathrm{R}}/4$$, cioè $$\mathcal{F}>16\mathcal{F}_{0}$$.

### Influenza delle condizioni al contorno

I calcoli precedenti sono stati effettuati sotto l’ipotesi che la trave fosse incastrata a un’estremità e caricata all’altra. Ovviamente possono verificarsi altri tipi di condizioni al contorno e sia il valore del carico critico di instabilità (instabilità), sia i modi di instabilità ne dipendono. Limitiamoci qui a calcolare il primo carico critico $$\mathcal{F}_{1}$$ e il modo associato $$S \mapsto \alpha_1(S)$$ (oppure $$S \mapsto \mathbf{x}_{1}(S)$$) per alcune scelte di condizioni al contorno che sono riassunte nella tabella seguente.
| | | | |
| --- | --- | --- | --- |
| Tipo di C. C. | incastro-rotazione bloccata | incastro-carico | incastro-appoggio semplice |
| in $$S=0$$ | $$\mathbf{x}=\mathbf{0}, \alpha=0$$ | $$\mathbf{x}=\mathbf{0}, M=0$$ | $$\mathbf{x}=\mathbf{0}, \alpha=0$$ |
| in $$S=\ell_{\mathrm{R}}$$ | $$\mathbf{R}=-\mathcal{F} \mathbf{e}_{1}, \alpha=0$$ | $$\mathbf{R}=-\mathcal{F} \mathbf{e}_{1}, M=0$$ | $$R_{1}=-\mathcal{F}, x_{2}=0, M=0$$ |

1. Caso incastro-rotazione bloccata. In questo caso cambia solo una condizione su $$\ell_{\mathrm{R}}$$, la condizione $$\alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0$$ viene sostituita da $$\alpha\left(\ell_{\mathrm{R}}\right)=0$$. Il problema di biforcazione consiste quindi nel trovare $$\mathcal{F} \in \mathbb{R}$$ e $$S \mapsto \alpha(S) \not \equiv 0$$ tali che

$$
\left\{\begin{array}{l}
\mathrm{EI} \alpha^{\prime \prime}(S)+\mathcal{F} \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \tag{4.27}\\
\alpha(0)=\alpha\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Si può seguire lo stesso procedimento del caso incastro-carico. Si mostra inizialmente che $$\mathcal{F}>0$$, da cui si deduce che la soluzione generale dell’equazione differenziale è

$$
\alpha(S)=a \cos \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)+b \sin \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)
$$

La condizione al bordo in $$0$$ dà $$a=0$$ e, poiché $$b$$ non deve essere nullo, quella in $$\ell_{\mathrm{R}}$$ dà

$$
\sin \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}\right)=0
$$

Si ottiene così la famiglia dei punti di biforcazione e dei modi associati:

$$
\mathcal{F}_{n}=n^{2} \frac{\pi^{2} \mathrm{EI}}{\ell_{\mathrm{R}}^{2}}, \quad \alpha_{n}(S)=\alpha_{\ell} \sin \left(n \pi \frac{S}{\ell_{\mathrm{R}}}\right) \quad n \in \mathbb{N}^{*}, \quad \alpha_{\ell} \in \mathbb{R}
$$

Il valore $$n=0$$ è escluso perché produrrebbe $$\alpha\equiv0$$. Il carico critico e il modo associato corrispondono a $$n=1$$:

**Carico critico e primo modo:** $$\mathcal{F}_{1}=\frac{\pi^{2} \mathrm{EI}}{\ell_{\mathrm{R}}^{2}}, \alpha_1(S)=\alpha_{\ell} \sin \left(\frac{\pi S}{\ell_{\mathrm{R}}}\right)$$
Il carico di instabilità è quindi 4 volte maggiore di quello del caso incastro-carico, risultato che si poteva intuire tramite argomentazioni di simmetria. Infatti, se si suppone che il modo di instabilità sia simmetrico rispetto al centro della trave (ipotesi basata sul fatto che le condizioni al contorno sono simmetriche), allora si ha $$\alpha^{\prime}\left(\ell_{\mathrm{R}} / 2\right)=0$$ e ci si ritrova nella situazione di una trave incastrata e caricata di lunghezza dimezzata. Dal momento che il carico critico è inversamente proporzionale al quadrato della lunghezza, si ritrova il fattore 4. Va però notato che questa argomentazione vale per il primo modo (e in generale per i modi dispari), ma non per i modi pari, che non sono simmetrici.

2. Caso cerniera-carico. In questo caso le rotazioni alle estremità sono libere e i momenti flettenti sono nulli. Il problema di biforcazione è quindi quello di trovare $$\mathcal{F} \in \mathbb{R}$$ e $$S \mapsto \alpha(S) \not \equiv 0$$ tali che

$$
\left\{\begin{array}{l}
\mathrm{EI}\alpha^{\prime \prime}(S)+\mathcal{F} \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \tag{4.28}\\
\alpha^{\prime}(0)=\alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Per $$\mathcal{F}=0$$ ogni funzione costante $$\alpha$$ è soluzione: il sistema è ipostatico perché i vincoli non impediscono la rotazione rigida. Escludendo questo modo rigido, gli autovalori sono positivi e la soluzione generale è

$$
\alpha(S)=a \cos \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)+b \sin \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)
$$

La condizione al bordo in $$0$$ dà $$b=0$$ e, poiché $$a$$ non deve essere nullo, quella in $$\ell_{\mathrm{R}}$$ dà

$$
\sin \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}\right)=0
$$

Si ottiene infine la seguente famiglia di punti e modi di biforcazione (incluso il caso $$n=0$$):

$$
\mathcal{F}_{n}=n^{2} \frac{\pi^{2} \mathrm{EI}}{\ell_{\mathrm{R}}^{2}}, \quad \alpha_{n}(S)=\alpha_{\ell} \cos \left(n \pi \frac{S}{\ell_{\mathrm{R}}}\right) \quad n \in \mathbb{N}, \quad \alpha_{\ell} \in \mathbb{R}
$$

Lo spettro è lo stesso del caso incastro-rotazione bloccata tranne per il fatto che contiene in più l’autovalore 0, e i modi propri sono diversi. Il vero carico e modo di instabilità corrispondono a $$n=1$$:

$$
\text { Carico e modo di instabilità per il caso incastro-carico: } \quad \mathcal{F}_{1}=\frac{\pi^{2} \mathrm{EI}}{\ell_{\mathrm{R}}^{2}}, \quad \alpha_1(S)=\alpha_{\ell} \cos \left(\frac{\pi S}{\ell_{\mathrm{R}}}\right)
$$

1. Caso incastro-appoggio semplice. La presenza dell’appoggio semplice obbliga a ripetere tutto il procedimento per ottenere il problema di biforcazione. Ripartiamo dal problema ai limiti dell’elastica D-4.9 sostituendo le condizioni del caso incastro-appoggio semplice. L’equazione locale di equilibrio delle forze dice che la forza interna è costante, ma la condizione di appoggio semplice ne impone solo la componente $$R_{1}$$ e dunque

$$
\mathbf{R}(S)=-\mathcal{F} \mathbf{e}_{1}+T_{0} \mathbf{e}_{2}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right),
$$

dove $$T_{0}$$ è una costante ancora da determinare. L’azione di taglio si scrive ora $$T(S)=\mathcal{F} \sin \alpha(S)+ T_{0} \cos \alpha(S)$$ e sostituendo nell’equazione di equilibrio dei momenti si ottiene

$$
\mathrm{EI}\alpha^{\prime \prime}(S)+\mathcal{F} \sin \alpha(S)+T_{0} \cos \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right)
$$

Le condizioni di incastro in $$0$$ e di rotazione libera in $$\ell_{\mathrm{R}}$$ forniscono due condizioni per l’angolo tangente: $$\alpha(0)=0$$ e $$\alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0$$. La condizione di appoggio semplice fornisce la terza relazione necessaria per determinare la costante $$T_{0}$$. Infatti, poiché $$x_{2}^{\prime}(S)=\sin \alpha(S)$$ e $$x_{2}(0)= x_{2}\left(\ell_{\mathrm{R}}\right)=0$$, si ha

$$
0=x_{2}\left(\ell_{\mathrm{R}}\right)-x_{2}(0)=\int_{0}^{\ell_{\mathrm{R}}} x_{2}^{\prime}(S) d S=\int_{0}^{\ell_{\mathrm{R}}} \sin \alpha(S) d S
$$

che dunque è una condizione integrale sull’angolo tangente. Alla fine il problema ridotto dell’elastica nel nostro caso si scrive

$$
\begin{aligned}
& \text { Il problema ridotto dell’elastica } \\
& \text { nel caso incastro-appoggio semplice }
\end{aligned}\left\{\begin{array}{l}
\mathrm{EI} \alpha^{\prime \prime}(S)+\mathcal{F} \sin \alpha(S)+T_{0} \cos \alpha(S)=0, \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0, \quad \int_{0}^{\ell_{\mathrm{R}}} \sin \alpha(S) d S=0
\end{array}\right.
$$

Una volta determinato $$\alpha$$, integriamo $$\mathbf{x}'=\cos\alpha\,\mathbf{e}_{1}+\sin\alpha\,\mathbf{e}_{2}$$ a partire da $$\mathbf{x}(0)=\mathbf{O}$$; la condizione di appoggio è già incorporata nella relazione integrale. Per calcolare i punti e i modi di biforcazione linearizziamo con $$\sin\alpha\simeq\alpha$$ e $$\cos\alpha\simeq1$$. Cerchiamo quindi $$\alpha\not\equiv0$$, $$\mathcal{F}\in\mathbb{R}$$ e $$T_{0}\in\mathbb{R}$$ tali che

$$
\begin{array}{|c}
\hline \begin{array}{c}
\text { Problema di biforcazione dell’elastica } \\
\text { nel caso incastro-appoggio semplice }
\end{array}
\end{array}\left\{\begin{array}{l}
\mathrm{EI}\alpha^{\prime \prime}(S)+\mathcal{F} \alpha(S)+T_{0}=0, \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0, \quad \int_{0}^{\ell_{\mathrm{R}}} \alpha(S) d S=0
\end{array}\right.
$$

Moltiplicando l’equazione di equilibrio dei momenti per $$\alpha(S)$$, integrando su $$(0,\ell_{\mathrm{R}})$$, integrando per parti il termine $$\alpha'' \alpha$$ e tenendo conto delle condizioni al contorno e della condizione integrale, si ottiene nuovamente che $$\mathcal{F}>0$$. Di conseguenza, la soluzione generale dell’equazione differenziale risulta

$$
\alpha(S)=-\frac{T_{0}}{\mathcal{F}}+a \cos \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)+b \sin \left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} S\right)
$$

La condizione in $$0$$ fornisce $$T_{0}=a \mathcal{F}$$ e le altre due conducono a un sistema lineare omogeneo in $$a$$ e $$b$$:

$$
\left(\begin{array}{cc}
-\sin (\lambda \pi) & \cos (\lambda \pi) \\
-\lambda \pi+\sin (\lambda \pi) & 1-\cos (\lambda \pi)
\end{array}\right)\binom{a}{b}=\binom{0}{0}, \quad \lambda:=\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} \frac{\ell_{\mathrm{R}}}{\pi}.
$$

Cercando una soluzione non nulla, il determinante deve essere nullo, il che fornisce l’equazione per $$\mathcal{F}$$:

$$
\operatorname{tg}\left(\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}\right)=\sqrt{\frac{\mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}, \quad \mathcal{F}>0
$$

Cioè si devono cercare le soluzioni dell’equazione $$\operatorname{tg}(\lambda \pi)=\lambda \pi$$ con $$\lambda > 0$$. Le soluzioni costituiscono una successione crescente $$\lambda_{n}$$ tendente a infinito, $$\lambda_{n} \in (n, n+1/2)$$ per $$n \in \mathbb{N}^{*}$$. La prima radice $$\lambda_1\approx 1.4303$$ fornisce il carico critico $$\mathcal{F}_{1}$$ e il modo associato $$\alpha_1$$,

**Carico critico e primo modo nel caso incastro-appoggio semplice:**

$$
\mathcal{F}_{1}=\lambda_1^{2} \frac{\pi^{2} \mathrm{EI}}{\ell_{\mathrm{R}}^{2}}, \quad \alpha_1(S)=\alpha_{\ell}\left(\cos \left(\lambda_1 \pi\right)-\cos \left(\lambda_1 \pi\left(1-\frac{S}{\ell_{\mathrm{R}}}\right)\right)\right), \quad \alpha_{\ell} \in \mathbb{R}, \quad \lambda_1 \approx 1.4303
$$

La soluzione fondamentale $$\alpha\equiv0$$ esiste per ogni $$\mathcal{F}$$ e ha $$T_{0}=0$$.
La configurazione associata al modo critico è in prima approssimazione dato da

$$
\mathbf{x}_{1}(S) \approx S \mathbf{e}_{1}+\frac{\alpha_{\ell} \ell_{\mathrm{R}}}{\lambda_1 \pi}\left(\sin \left(\lambda_1 \pi\left(1-\frac{S}{\ell_{\mathrm{R}}}\right)\right)-\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \sin \left(\lambda_1 \pi\right)\right) \mathbf{e}_{2}
$$

Confrontando questo carico di instabilità con quello del caso incastro-carico, si vede che $$\mathcal{F}_{1}$$ è $$4\lambda_1^{2}\approx 8$$ volte più elevato di $$\mathcal{F}_{0}$$ dato in P-4.6; la condizione di appoggio semplice, impedendo ogni deflessione dell’estremità, irrigidisce il sistema e riduce sensibilmente il rischio di instabilità.

> **Esercizio 4.3.** Determinare i punti di biforcazione e i modi associati nel caso incastro-appoggio semplice dove le condizioni al contorno sono

$$
\mathbf{x}(0)=\mathbf{0}, \quad \alpha^{\prime}(0)=0, \quad R_{1}\left(\ell_{R}\right)=-\mathcal{F}, \quad x_{2}\left(\ell_{R}\right)=0, \quad \alpha^{\prime}\left(\ell_{R}\right)=0
$$

Verificare che coincidano con quelli del caso incastro-carico, salvo il fatto che $$\mathcal{F}_{0}=0$$ e $$\alpha_{0}(S)=\mathrm{costante}$$ non sono più soluzioni.

> **Esercizio 4.4.** Determinare i punti e i modi di biforcazione quando le condizioni al contorno sono

$$
\mathbf{x}(0)=\mathbf{0}, \quad \alpha(0)=0, \quad R_{1}\left(\ell_{R}\right)=-\mathcal{F}, \quad x_{2}\left(\ell_{R}\right)=0, \quad \alpha\left(\ell_{R}\right)=0.
$$

Confrontarli con quelli del caso incastro-appoggio semplice.

### Effetto dell'estensibilità

1. Riformulazione del problema ai limiti. Introduciamo l'estensibilità mediante una legge lineare e assumiamo disaccoppiate le risposte estensionale e flessionale:

$$
N(S)=\mathrm{EA}\left(\mathrm{s}^{\prime}(S)-1\right), \quad M(S)=\mathrm{EI}\alpha^{\prime}(S)
$$

dove $$s(S)$$ è l'ascissa curvilinea nella configurazione deformata e $$s(0)=0$$. Manteniamo le condizioni dell'elastica incastrata e caricata.

> **Definizione 4.10 (Il problema ai limiti dell’elastica con estensibilità).** Per $$\mathcal{F} \in \mathbb{R}$$ dato, si tratta di trovare $$S \mapsto(\mathrm{s}(S), \alpha(S), \mathbf{x}(S))$$ e $$S \mapsto(\mathbf{R}(S), M(S))$$ che verifichino

1. le relazioni geometriche su $$\left(0, \ell_{\mathbf{R}}\right) \quad: \quad\left\{\begin{array}{l}\mathbf{t}(S)=\cos \alpha(S) \mathbf{e}_{1}+\sin \alpha(S) \mathbf{e}_{2} \\ \mathbf{x}^{\prime}(S)=\mathrm{s}^{\prime}(S) \mathbf{t}(S), \quad \mathrm{s}^{\prime}(S)>0\end{array}\right.$$
1. gli sforzi interni su $$\left(0, \ell_{\mathbf{R}}\right) \quad: \quad \mathbf{R}(S)=N(S) \mathbf{t}(S)+T(S) \mathbf{e}_{3} \wedge \mathbf{t}(S)$$
1. le equazioni di equilibrio su $$\left(0, \ell_{\mathbf{R}}\right) \quad: \quad\left\{\begin{array}{l}\mathbf{R}^{\prime}(S)=\mathbf{0} \\ M^{\prime}(S)+\mathrm{s}^{\prime}(S) T(S)=0\end{array}\right.$$
1. le condizioni al contorno in $$0$$ e $$\ell_{\mathbf{R}} \quad: \quad\left\{\begin{array}{l}\mathbf{x}(0)=\mathbf{0} \\ \alpha(0)=0\end{array}, \quad\left\{\begin{array}{l}\mathbf{R}\left(\ell_{R}\right)=-\mathcal{F} \mathbf{e}_{1} \\ M\left(\ell_{R}\right)=0\end{array}\right.\right.$$
1. le relazioni costitutive su $$\left(0, \ell_{\mathbf{R}}\right):\left\{\begin{array}{l}N(S)=\mathrm{EA}\left(\mathrm{s}^{\prime}(S)-1\right) \\ M(S)=\mathrm{EI} \alpha^{\prime}(S)\end{array}\right.$$

Le differenze rispetto al caso inestensibile sono evidenziate. Le incognite principali sono ora $$S \mapsto(\mathrm{s}(S), \alpha(S))$$, mentre gli sforzi interni si deducono per derivazione e la posizione di equilibrio per integrazione

$$
\mathbf{x}(S)=\int_{0}^{S} \mathrm{s}^{\prime}(\zeta)\left(\cos \alpha(\zeta) \mathbf{e}_{1}+\sin \alpha(\zeta) \mathbf{e}_{2}\right) d \zeta
$$

Vedremo che è possibile "eliminare" anche $$s$$ e costruire un sistema differenziale "ridotto" che governa $$S \mapsto \alpha(S)$$ da solo. L’equazione locale di equilibrio delle forze e la condizione in $$\ell_{\mathrm{R}}$$ dicono che la forza interna è uguale alla forza applicata, $$\mathbf{R}(S)=-\mathcal{F} \mathbf{e}_{1}$$, da cui, proiettando, si ottengono ancora le espressioni dello sforzo normale e dello sforzo tagliante:

$$
N(S)=-\mathcal{F} \cos \alpha(S), \quad T(S)=\mathcal{F} \sin \alpha(S)
$$

Utilizzando la legge estensionale e l'espressione dello sforzo normale ricaviamo $$s'$$ in funzione di $$\alpha$$ e quindi $$s$$ per integrazione:

$$
\mathrm{s}(S)=S-\frac{\mathcal{F}}{\mathrm{EA}} \int_{0}^{S} \cos \alpha(\zeta) d \zeta
$$

La condizione di non degenerazione richiede che $$\mathcal{F} \cos \alpha(S)<\mathrm{EA}, \forall S \in\left(0, \ell_{\mathrm{R}}\right)$$ e quindi che $$\mathcal{F} \leq \mathrm{EA}$$ poiché $$\alpha(0)=0$$. Sostituendo nell’equazione locale di equilibrio dei momenti, tenendo conto della

> **Nota.** 1. Notiamo comunque che questo limite sulla forza applicata deriva dalla scelta di una legge di estensibilità lineare. È dunque possibile ridurre a zero la lunghezza di una tale asta esercitando una forza finita. Scegliendo una legge più realistica, si elimina tale vincolo, vedi l'esempio 3.3 del capitolo 3.

legge di flessibilità e delle condizioni al contorno di incastro in $$0$$ e momento flettente nullo in $$\ell_{\mathrm{R}}$$, si ottiene il sistema differenziale cercato:

$$
\begin{array}{|c|l|}
\hline \begin{array}{c}
\text{(Problema ridotto dell’elastica} \\
\text{nel caso estensibile)}
\end{array} & \left\{\begin{array}{l}
\mathrm{EI} \alpha^{\prime \prime}(S)+\mathcal{F} \sin \alpha(S)-\frac{\mathcal{F}^{2}}{2 \mathrm{EA}} \sin 2 \alpha(S) \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right. \\
\hline
\end{array}
$$

Notiamo che $$\alpha \equiv 0$$ è ancora soluzione per ogni valore ammissibile della forza, cambia solo la posizione di equilibrio a causa dell’estensibilità. Il ramo fondamentale è ora

$$
\alpha(S)=0, \quad \mathbf{x}(S)=\left(1-\frac{\mathcal{F}}{\mathrm{EA}}\right) S, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right), \quad \mathcal{F}<\mathrm{EA},
$$

il caso limite $$\mathcal{F}= \mathrm{EA}$$ è da escludere poiché porterebbe a $$\mathrm{s}^{\prime} \equiv 0$$. Per trovare le altre soluzioni, il problema ridotto si può risolvere seguendo esattamente lo stesso procedimento del caso inestensibile: si possono calcolare prima i punti di biforcazione e i modi associati, quindi ricavare un integrale primo e calcolare infine le branche biforcate esatte. Ci limitiamo a evidenziare le differenze più significative rispetto al caso inestensibile.

2. Carico e modo di instabilità. Linearizzando il problema ridotto intorno alla soluzione fondamentale, si ottiene il problema di biforcazione, che consiste nel trovare $$\alpha \not \equiv 0$$ e $$\mathcal{F}<$$ EA tali che

$$
\left\{\begin{array}{l}
\mathrm{EI} \alpha^{\prime \prime}(S)+(1-\mathcal{F} / \mathrm{EA}) \mathcal{F} \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Si vede che basta sostituire $$\mathcal{F}$$ con $$(1-\mathcal{F} / \mathrm{EA}) \mathcal{F}$$ nel problema inestensibile. Definendo il carico di instabilità come il primo punto di biforcazione, si ottiene per il carico di instabilità $$\mathcal{F}_{0}^{\mathrm{ex}}$$ nel caso estensibile

$$
\mathcal{F}_{0}^{\mathrm{ex}}=\left(1-\sqrt{1-\frac{4 \mathcal{F}_{0}}{\mathrm{EA}}}\right) \frac{\mathrm{EA}}{2}=\left(1-\sqrt{1-\frac{\pi^{2} \mathrm{I}}{\mathrm{A} \ell_{\mathrm{R}}^{2}}}\right) \frac{\mathrm{EA}}{2},
$$

purché $$\pi^{2}\mathrm{I}<\mathrm{A}\ell_{\mathrm{R}}^{2}$$; in caso contrario il modello lineare non produce punti di biforcazione. Per un mezzo curvilineo snello il rapporto $$\pi^{2} \mathrm{I} /\left(\mathrm{A} \ell_{\mathrm{R}}^{2}\right)= 4 \mathcal{F}_{0} / \mathrm{EA}$$ è molto minore di 1. Infatti $$\mathrm{I}/\mathrm{A}$$ è dell'ordine del quadrato della dimensione trasversale $$a$$, quindi $$\pi^{2} \mathrm{I} /\left(\mathrm{A} \ell_{\mathrm{R}}^{2}\right)$$ è dell’ordine di $$a^{2}/\ell_{\mathrm{R}}^{2}$$ che si suppone piccolo. Sviluppando in serie la radice nell’espressione di $$\mathcal{F}_{0}^{\mathrm{ex}}$$, si trova al secondo ordine

$$
\mathcal{F}_{0}^{\mathrm{ex}} \approx\left(1+\varepsilon_{0}\right) \mathcal{F}_{0} \quad \text{con} \quad \varepsilon_{0}:=\frac{\mathcal{F}_{0}}{\mathrm{EA}}=\frac{\pi^{2} \mathrm{I}}{4 \mathrm{A} \ell_{\mathrm{R}}^{2}},
$$

dove $$\varepsilon_{0}$$ rappresenta la deformazione di compressione semplice della trave dovuta alla forza di compressione $$\mathcal{F}_{0}$$. Di conseguenza, $$\mathcal{F}_{0}^{\mathrm{ex}}$$ è (leggermente) superiore a $$\mathcal{F}_{0}$$, si sottostima (un po’) il carico di instabilità se non si tiene conto dell’estensibilità. Ma la differenza è tanto più ridotta quanto più la trave è snella.
Ad esempio, se si considera una trave a sezione quadrata di lato $$a$$, si ha $$\pi^{2} \mathrm{I} /\left(\mathrm{A} \ell_{R}^{2}\right)=\pi^{2} a^{2}/\left(12 \ell_{R}^{2}\right)$$, che dà per un rapporto di snellezza $$\ell_{R}/a$$ pari a 20 un valore $$\pi^{2} \mathrm{I} /\left(\mathrm{A} \ell_{R}^{2}\right) \approx 2 \cdot 10^{-3}$$. La deformazione di compressione della trave relativa al valore $$\mathcal{F}_{0}$$ della forza è quindi $$\varepsilon_{0}=\mathcal{F}_{0}/\mathrm{EA} \approx 5 \cdot 10^{-4}$$, il che rende legittimo trascurare l'estensibilità nel calcolo del carico di instabilità.
Gli altri punti di biforcazione sono i valori di $$\mathcal{F}$$ tali che

$$
\mathcal{F}^{2}-\mathrm{EA} \mathcal{F}+(2 n+1)^{2} \mathrm{EA} \mathcal{F}_{0}=0, \quad n \in \mathbb{N}^{*}
$$

Ne esiste solo un numero finito a causa del comportamento linearmente elastico. Tuttavia il loro studio è inutile, dato che solo il primo ramo biforcato risulta stabile.

3. Il ramo instabilizzato esatto. L’integrale primo si ottiene moltiplicando l’equazione di equilibrio dei momenti per $$\alpha^{\prime}$$:

$$
0=\mathrm{EI} \alpha^{\prime \prime} \alpha^{\prime}+\mathcal{F} \sin \alpha \alpha^{\prime}-\frac{\mathcal{F}^{2}}{2 \mathrm{EA}} \sin 2 \alpha \alpha^{\prime}=\frac{d}{d S}\left(\frac{1}{2} \mathrm{EI} \alpha^{\prime 2}-\mathcal{F} \cos \alpha+\frac{\mathcal{F}^{2}}{4 \mathrm{EA}} \cos (2 \alpha)\right)
$$

Si ottiene così l’equazione differenziale del primo ordine a variabili separabili

$$
\mathrm{EI}\alpha^{\prime 2}=2 \mathcal{F}\left(\cos \alpha-\cos \alpha_{\ell}\right)-\frac{\mathcal{F}^{2}}{2 \mathrm{EA}}\left(\cos (2 \alpha)-\cos \left(2 \alpha_{\ell}\right)\right)
$$

che differisce da quella trovata nel caso inestensibile per il termine aggiuntivo. Si vede che finché $$\mathcal{F}/\mathrm{EA}$$ è piccolo rispetto a 1, il termine aggiuntivo è trascurabile e la soluzione inestensibile fornisce una buona approssimazione. Il termine diventa rilevante quando $$\mathcal{F}$$ si avvicina a $$\mathrm{EA}$$. In pratica, questo caso si verifica solo per materiali che possono subire grandi deformazioni restando elastici, come la gomma. Per gli altri materiali, avviene rottura o almeno un comportamento anelastico molto prima che $$\mathcal{F}$$ raggiunga valori vicini a $$\mathrm{EA}$$.

## 4.5.2 Varianti del problema del carico critico di Eulero

1. Instabilità sotto il peso proprio. Il peso proprio produce una forza distribuita lungo la trave. Per una trave inestensibile incastrata e libera, la configurazione rettilinea perde stabilità quando la lunghezza supera il valore critico $$\ell_{0}$$ determinato numericamente da

$$
\ell_{0}^{3}=7.837 \frac{\mathrm{EI}}{\rho_{\mathrm{m}} \mathrm{A} g}
$$

1. Instabilità termica. Se impediamo la dilatazione di una trave riscaldata dalla temperatura $$T_{0}$$ alla temperatura $$T$$, nasce uno sforzo di compressione. La configurazione rettilinea perde stabilità quando l'incremento $$\theta=T-T_{0}$$ supera un valore critico $$\theta_{c}$$. Il fenomeno è rilevante per strutture snelle, come le rotaie, e motiva l'impiego dei giunti di dilatazione.

Per modellare il fenomeno, si modifica la relazione costitutiva tra sforzo normale e deformazione estensionale per tener conto della dilatazione:

$$
N=\mathrm{EA}\left(\varepsilon-a\left(T-T_{0}\right)\right)
$$

mentre la relazione momento flettente-deformazione flessionale resta invariata $$M=\mathrm{EI} \kappa$$. Per ottenere l'incremento critico di temperatura $$\theta_{c}$$ oltre il quale la trave perde stabilità, si segue un procedimento del tutto analogo a quello che porta al carico critico di Eulero. Questo valore dipende ovviamente dal tipo di condizioni al contorno considerate.

1. Instabilità di un anello. Sottoponiamo un anello elastico, circolare nella configurazione naturale, a una forza lineare normale uniforme $$p$$ diretta verso l'interno. La soluzione circolare si contrae finché $$p$$ raggiunge il valore critico $$p_{c}$$; oltre tale valore compare una configurazione ovalizzata. Per un anello di raggio $$R$$ il problema di biforcazione fornisce

$$
p_{c}=\frac{3 \mathrm{EI}}{R^{3}}
$$

Viceversa, se si applica all'anello una forza lineica normale uniforme $$p$$ diretta verso l'esterno, esso si dilata mantenendo comunque la forma circolare, qualunque sia il valore di $$p$$. L'anello in trazione non perde stabilità.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-167%282%29.jpg)

*Configurazione di riferimento alla temperatura $$T_{0}$$.*

$$
T>T_{0}+\theta_{c}
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-167.jpg)

*Instabilità di una trave vincolata alle estremità per un incremento eccessivo della temperatura.*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-167%281%29.jpg)

*Ovalizzazione dell'anello oltre la pressione esterna critica.*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-167%283%29.jpg)

*Dilatazione uniforme dell'anello sotto pressione interna.*

## 4.5.3 Il problema della trave di Galileo

### Quadro dello studio e formulazione del problema ai limiti

Nel 1638 Galileo pubblica i *Discorsi e dimostrazioni matematiche intorno a due nuove scienze*, dedicati alla resistenza dei materiali e alla dinamica. Fra i problemi discussi compare una trave incastrata, soggetta al proprio peso e a una forza all'estremità. Il modello conduce alla stessa equazione non lineare del pendolo e permette di confrontare gli effetti di estensione e flessione.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-168.jpg)

*Ritratto di Galileo, Giusto Sustermans (1636).*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-168%281%29.jpg)


*Figura 4.18 — A sinistra, il disegno della trave di Galileo; a destra, il modello come mezzo curvilineo.*

Studiamo il problema della trave di Galileo sotto le ipotesi seguenti:

1. La trave è omogenea ed è costituita da un materiale linearmente elastico di densità di massa $$\rho_{\mathrm{m}}$$ e modulo di Young $$E$$. La sua configurazione di riferimento naturale è rettilinea, la lunghezza naturale è $$\ell_{\mathrm{R}}$$ e la sezione retta naturale è quadrata di lato $$a$$. Di conseguenza, si adotta come legge di comportamento del mezzo curvilineo quella di un'asta linearmente elastica con disaccoppiamento

tra flessione ed estensione, e le relazioni costitutive si scrivono

$$
N(S)=\mathrm{EA}\left(\mathrm{s}^{\prime}(S)-1\right), \quad M(S)=\mathrm{EI}\,\alpha^{\prime}(S) \quad \text{con} \quad \mathrm{A}=a^{2}, \quad \mathrm{I}=\frac{1}{12}a^{4}
$$

1. La trave è incastrata orizzontalmente nel punto $$\mathbf{O}$$ alla sua estremità $$S=0$$ e si assume come configurazione di riferimento (naturale)

$$
\mathbf{x}_{\mathrm{R}}(S)=S \mathbf{e}_{1}, \quad S \in\left(0, \ell_{\mathrm{R}}\right).
$$

1. Essa è posta in un campo di gravità uniforme $$-g\,\mathbf{e}_{2}$$ e la forza lineica dovuta al peso proprio si può scrivere

$$
\mathbf{f}=-\varrho_{\mathrm{R}} g \mathbf{e}_{2}, \quad \varrho_{\mathrm{R}}=\rho_{\mathrm{m}} \mathrm{~A}
$$

1. L'estremità $$S=\ell_{\mathrm{R}}$$ è soggetta a una forza di intensità $$\mathcal{F}>0$$ e orientazione $$\omega \in[-\pi,+\pi]$$,

$$
\mathcal{F}=\mathcal{F}\left(\cos \omega \mathbf{e}_{1}+\sin \omega \mathbf{e}_{2}\right)
$$

Il problema al contorno associato si formula dunque nel modo seguente:

> **Definizione 4.11 (Il problema al contorno della trave di Galileo).** Trovare $$S \mapsto(\mathrm{s}(S), \mathbf{x}(S), \alpha(S))$$ e $$S \mapsto(\mathbf{R}(S), M(S))$$ che verifichino (l'apice indica derivata rispetto a $$S$$):

1. le relazioni geometriche in $$\left(0,\ell_{\mathrm{R}}\right):\left\{\begin{array}{l}\mathbf{t}(S)=\cos \alpha(S)\,\mathbf{e}_{1}+\sin \alpha(S)\,\mathbf{e}_{2} \\[2mm] \mathbf{x}^{\prime}(S)=\mathrm{s}^{\prime}(S)\,\mathbf{t}(S), \quad \mathrm{s}^{\prime}(S)>0\end{array}\right.$$
1. gli sforzi interni in $$\left(0,\ell_{\mathrm{R}}\right) \quad: \quad \mathbf{R}(S)=N(S)\,\mathbf{t}(S)+T(S)\,\mathbf{e}_{3}\wedge\mathbf{t}(S)$$
1. le equazioni di equilibrio in $$\left(0,\ell_{\mathrm{R}}\right):\left\{\begin{array}{l}\mathbf{R}^{\prime}(S)=\rho_{\mathrm{m}}\mathrm{A}g\,\mathbf{e}_{2} \\[2mm] M^{\prime}(S)+\mathrm{s}^{\prime}(S)\,T(S)=0\end{array}\right.$$
1. le condizioni al contorno in $$0$$ e $$\ell_{\mathrm{R}}:\left\{\begin{array}{l}\mathrm{s}(0)=0 \\ \mathbf{x}(0)=\mathbf{0} \\ \alpha(0)=0\end{array},\quad\left\{\begin{array}{l}\mathbf{R}\left(\ell_{\mathrm{R}}\right)=\mathcal{F}\left(\cos\omega\,\mathbf{e}_{1}+\sin\omega\,\mathbf{e}_{2}\right) \\[2mm] M\left(\ell_{\mathrm{R}}\right)=0\end{array}\right.\right.$$
1. le relazioni costitutive in $$\left(0,\ell_{\mathrm{R}}\right):\left\{\begin{array}{l}N(S)=\mathrm{EA}\left(\mathrm{s}^{\prime}(S)-1\right) \\[2mm] M(S)=\mathrm{EI}\,\alpha^{\prime}(S)\end{array}\right.$$

Ponendo $$g=0$$ e $$\omega=\pi$$ recuperiamo l'elastica estensibile di Eulero; la configurazione del disegno di Galileo corrisponde invece a $$\omega=-\pi/2$$. Confronteremo il carico totale con le rigidezze estensionale e flessionale per stabilire quando possiamo trascurare l'estensibilità oppure la flessione.

### Il problema ridotto e classificazione in funzione dell'intensità del carico

L'equazione locale di equilibrio delle forze e la condizione al bordo in $$S=\ell_{\mathrm{R}}$$ permettono di determinare la distribuzione della forza interna (carattere isostatico del problema):

$$
\mathbf{R}(S)=\mathcal{F} \cos \omega \mathbf{e}_{1}+\left(\mathcal{F} \sin \omega-\mathcal{P}\left(1-S / \ell_{\mathrm{R}}\right)\right) \mathbf{e}_{2}, \quad \mathcal{P}:=\rho_{\mathrm{m}} \mathrm{~A} \ell_{\mathrm{R}} g,
$$

dove $$\mathcal{P}$$ indica il peso totale della trave. Proiettando sul riferimento locale, si ottiene la distribuzione dello sforzo normale e dello sforzo di taglio in funzione dell'angolo tangente:

$$
\left\{\begin{array}{l}
N(S)=\mathcal{F} \cos (\omega-\alpha(S))-\mathcal{P}\left(1-S / \ell_{\mathrm{R}}\right) \sin \alpha(S) \\
T(S)=\mathcal{F} \sin (\omega-\alpha(S))-\mathcal{P}\left(1-S / \ell_{\mathrm{R}}\right) \cos \alpha(S)
\end{array}\right.
$$

Grazie alla relazione di estensibilità si deduce la deformazione estensionale in funzione dell'angolo tangente

$$
\mathrm{s}^{\prime}(S)=1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha(S))-\frac{\mathcal{P}}{\mathrm{EA}}\left(1-S / \ell_{\mathrm{R}}\right) \sin \alpha(S)
$$

il che permette, usando la condizione $$s(0)=0$$, di determinare l'ascissa curvilinea in equilibrio in funzione dell'angolo tangente per semplice integrazione. Sostituendo nelle relazioni geometriche si ricava quindi la derivata della posizione in funzione dell'angolo tangente:

$$
\left\{\begin{array}{l}
x_{1}^{\prime}(S)=\left(1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha(S))-\frac{\mathcal{P}}{\mathrm{EA}}\left(1-S / \ell_{\mathrm{R}}\right) \sin \alpha(S)\right) \cos \alpha(S) \\
x_{2}^{\prime}(S)=\left(1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha(S))-\frac{\mathcal{P}}{\mathrm{EA}}\left(1-S / \ell_{\mathrm{R}}\right) \sin \alpha(S)\right) \sin \alpha(S)
\end{array}\right.
$$

il che permetterà anche in questo caso di ottenere la posizione di equilibrio per semplice integrazione utilizzando la condizione di incastro in $$0$$, $$\mathbf{x}(0)=\mathbf{0}$$.
Sostituiamo $$T$$ e $$s'$$ nell'equazione di equilibrio dei momenti e usiamo la relazione flessionale e le condizioni al contorno. Otteniamo il problema ridotto:
Problema ridotto della trave di Galileo

$$
\left\{\begin{array}{l}
\mathrm{EI}\alpha^{\prime\prime}(S)+\left(1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha)-\frac{\mathcal{P}}{\mathrm{EA}}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \sin \alpha\right)\left(\mathcal{F} \sin (\omega-\alpha)-\mathcal{P}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \cos \alpha\right)=0 \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Lo si può scrivere in forma adimensionale facendo comparire esplicitamente il carico critico di instabilità di Eulero $$\mathcal{F}_{0}$$ e sostituendo a $$S$$ il parametro adimensionale $$\zeta$$,

$$
\mathcal{F}_{0}=\frac{\pi^{2} \mathrm{EI}}{4 \ell_{\mathrm{R}}^{2}}, \quad \zeta=\frac{S}{\ell_{\mathrm{R}}} \in(0,1),
$$

per arrivare al
Problema adimensionalizzato della trave di Galileo:

$$
\left\{\begin{array}{l}
\frac{d^{2} \alpha}{d \zeta^{2}}+\frac{\pi^{2}}{4}\left(1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha)-\frac{\mathcal{P}}{\mathrm{EA}}(1-\zeta) \sin \alpha\right)\left(\frac{\mathcal{F}}{\mathcal{F}_{0}} \sin (\omega-\alpha)-\frac{\mathcal{P}}{\mathcal{F}_{0}}(1-\zeta) \cos \alpha\right)=0, \\
\alpha(0)=0, \quad \frac{d \alpha}{d \zeta}(1)=0.
\end{array}\right.
$$

Il problema dipende dai rapporti di $$\mathcal{F}$$ e $$\mathcal{P}$$ con le due scale di forza $$\mathcal{F}_{0}$$ ed $$\mathrm{EA}$$. Usiamo il carico critico di Eulero $$\mathcal{F}_{0}$$ come scala della flessione e $$\mathrm{EA}$$ come scala dell'estensione. Per una trave omogenea a sezione quadrata

$$
\frac{\mathcal{F}_{0}}{\mathrm{EA}}=\frac{\pi^{2} \mathrm{a}^{2}}{48 \ell_{\mathrm{R}}^{2}}.
$$

Per una trave snella $$a/\ell_{\mathrm{R}}\ll1$$, quindi $$\mathcal{F}_{0}/\mathrm{EA}\ll1$$. Se $$\ell_{\mathrm{R}}/a=10$$, per esempio, $$\mathcal{F}_{0}/\mathrm{EA}\approx2\cdot10^{-3}$$. Prendiamo come norma del carico la somma $$\mathcal{F}+\mathcal{P}$$ della forza applicata e del peso e introduciamo il parametro $$\lambda\in[0,1]$$ che dà il "peso" relativo di questi due carichi:

$$
\mathcal{F}=\lambda(\mathcal{F}+\mathcal{P}), \quad \mathcal{P}=(1-\lambda)(\mathcal{F}+\mathcal{P}), \quad \lambda \in[0,1]
$$

il che permette di considerare il caso $$\lambda=1$$, in cui il peso è trascurabile rispetto alla forza, e il caso $$\lambda=0$$, in cui agisce solo il peso, senza che questo cambi l'ordine di grandezza del carico, che in ogni caso è dato dalla somma. Ciò consente di ridurre il nostro studio ai quattro casi descritti nella tabella seguente:
| | | | |
| --- | --- | --- | --- |
| Carico debole | Carico moderato | Carico forte | Carico estremo |
| $$\mathcal{F}+\mathcal{P} \ll \mathcal{F}_{0} \ll \mathrm{EA}$$ | $$\mathcal{F}+\mathcal{P} \sim \mathcal{F}_{0} \ll \mathrm{EA}$$ | $$\mathcal{F}_{0} \ll \mathcal{F}+\mathcal{P} \ll \mathrm{EA}$$ | $$\mathcal{F}_{0} \ll \mathcal{F}+\mathcal{P} \sim \mathrm{EA}$$ |

*Tabella 4.4 - I diversi ordini di grandezza del carico per il problema della trave di Galileo.*

dove $$\ll$$ significa "molto più piccolo di" e $$\sim$$ "dello stesso ordine di grandezza". In pratica, poiché queste nozioni di ordine di grandezza e di "piccolezza" verranno utilizzate per trascurare certi termini, le loro definizioni dipendono
dal grado di accuratezza richiesto dall'utilizzatore. In un primo momento si ragionerà in modo qualitativo studiando separatamente ciascun caso, prima di passare a uno studio comparativo quantitativo.

### Carico debole

> **Proposizione 4.7 (Regime di carico debole per la trave di Galileo).** Se $$\mathcal{F}+\mathcal{P}\ll\mathcal{F}_{0}$$, l'angolo tangente e la freccia relativa sono dell'ordine di $$(\mathcal{F}+\mathcal{P})/\mathcal{F}_{0}$$. Al primo ordine la configurazione si ottiene dal problema linearizzato, mentre gli sforzi interni coincidono con quelli del modello rigido.

**Dimostrazione.** Poiché $$\mathcal{F}$$ e $$\mathcal{P}$$ sono piccoli rispetto a EA, i seni e i coseni sono compresi tra $$-1$$ e $$1$$ e $$\zeta$$ è compreso tra 0 e 1, si ha

$$
|\mathcal{F} \cos (\omega-\alpha)-\mathcal{P}(1-\zeta) \sin \alpha| \leq \mathcal{F}+\mathcal{P} \ll \mathrm{EA}
$$

Si può quindi trascurare la deformazione di estensione rispetto a 1 nell'equazione differenziale del problema adimensionalizzato. Introduciamo il parametro $$\epsilon$$:

$$
\epsilon:=\frac{\pi^{2}(\mathcal{F}+\mathcal{P})}{4 \mathcal{F}_{0}} \ll 1
$$

che per ipotesi è piccolo rispetto a 1. Rendiamo esplicita la dipendenza della (o delle) soluzione/i del problema adimensionalizzato da questo piccolo parametro indicandola con $$\alpha_{\epsilon}$$. Trascurando la deformazione di estensione, $$\alpha_{\epsilon}$$ verifica quindi

$$
\left\{\begin{array}{l}
\frac{d^{2} \alpha_{\epsilon}}{d \zeta^{2}}(\zeta)+\epsilon \lambda \sin \left(\omega-\alpha_{\epsilon}(\zeta)\right)-\boxed{\epsilon}(1-\lambda)(1-\zeta) \cos \alpha_{\epsilon}(\zeta)=0, \quad \forall \zeta \in(0,1) \\
\alpha_{\epsilon}(0)=0, \quad \frac{d \alpha_{\epsilon}}{d \zeta}(1)=0
\end{array}\right.
$$

Sempre grazie alle proprietà delle funzioni trigonometriche e di $$1-\zeta$$, si ha la stima seguente:

$$
\left|\frac{d^{2} \alpha_{\epsilon}}{d \zeta^{2}}(\zeta)\right| \leq \boxed{\epsilon} \lambda+\boxed{\epsilon}(1-\lambda)=\boxed{\epsilon}, \quad \forall \zeta \in(0,1)
$$

che afferma che la derivata seconda dell'angolo tangente è uniformemente limitata da $$\epsilon$$. Grazie alle condizioni al contorno $$\alpha_{\epsilon}(0)=0$$ e $$d\alpha_{\epsilon}/d\zeta(1)=0$$, si ricavano per integrazione le stime seguenti per l'angolo tangente e la sua derivata:

$$
\left|\frac{d \alpha_{\epsilon}}{d \zeta}(\zeta)\right| \leq(1-\zeta) \epsilon, \quad\left|\alpha_{\epsilon}(\zeta)\right| \leq \epsilon / 2, \quad \forall \zeta \in(0,1)
$$

L'angolo tangente è dell'ordine di $$\epsilon$$; perciò al primo ordine linearizziamo l'equazione. Introduciamo lo sviluppo asintotico seguente.

1. Si suppone che $$\alpha_{\epsilon}$$ possa svilupparsi in potenze intere di $$\epsilon$$:

$$
\alpha_{\epsilon}=\epsilon \alpha_1+\epsilon^{2} \alpha_{2}+\epsilon^{3} \alpha_3+\cdots
$$

il termine $$\alpha_{i}$$ è chiamato termine di ordine $$i$$. Si è tenuto conto sopra che $$\alpha_{\epsilon}$$ è almeno di ordine 1 e quindi il termine di ordine 0 è nullo.

2. Si sviluppano poi i diversi termini dell'equazione differenziale rispetto a $$\epsilon$$. (Si fa eventualmente lo stesso per le condizioni al contorno, qui è immediato.) Per esempio

$$
\sin \left(\omega-\alpha_{\epsilon}\right)=\sin \omega-\epsilon \cos \omega \alpha_1-\frac{1}{2} \epsilon^{2} \sin \omega \alpha_1^{2}+\cdots, \quad \cos \alpha_{\epsilon}=1-\frac{1}{2} \epsilon^{2} \alpha_1^{2}+\cdots
$$

1. Si identificano infine i termini di uguale potenza di $$\epsilon$$ per ottenere una successione di equazioni differenziali che governano i diversi termini dello sviluppo. (Si fa lo stesso per le condizioni al contorno.) Si ottiene così all'ordine 1

$$
\left\{\begin{array}{l}
\frac{d^{2} \alpha_1}{d \zeta^{2}}(\zeta)+\lambda \sin \omega-(1-\lambda)(1-\zeta)=0, \quad \forall \zeta \in(0,1) \\
\alpha_1(0)=0, \quad \frac{d \alpha_1}{d \zeta}(1)=0
\end{array}\right.
$$

Si vede immediatamente che ciò equivale a sostituire $$\sin \alpha$$ con 0 e $$\cos \alpha$$ con 1 nell'equazione differenziale. Tornando alle variabili fisiche, si ottiene così
Problema linearizzato della trave di Galileo

$$
\left\{\begin{array}{l}
\mathrm{EI} \alpha^{\prime \prime}(S)+\mathcal{F} \sin \omega-\mathcal{P}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\alpha(0)=0, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

La sua risoluzione è immediata, basta integrare due volte utilizzando le condizioni al contorno:

$$
\alpha(S)=\frac{\mathcal{F} \sin \omega}{2 \mathrm{EI}}\left(2 \ell_{\mathrm{R}}-S\right) S-\frac{\mathcal{P}}{6 \mathrm{EI}\ell_{\mathrm{R}}}\left(3 \ell_{\mathrm{R}}^{2}-3 \ell_{\mathrm{R}} S+S^{2}\right) S
$$

L'angolo tangente all'estremità $$\ell_{\mathrm{R}}$$ vale

$$
\alpha_{\ell}:=\alpha\left(\ell_{\mathrm{R}}\right)=\frac{\mathcal{F} \sin \omega \ell_{\mathrm{R}}^{2}}{2 \mathrm{EI}}-\frac{\mathcal{P} \ell_{\mathrm{R}}^{2}}{6 \mathrm{EI}}=\frac{\pi^{2}(3 \mathcal{F} \sin \omega-\mathcal{P})}{24 \mathcal{F}_{0}} \sim \epsilon, \tag{4.29}
$$

ed è quindi dell'ordine di $$\epsilon$$ come previsto. Si può anche costruire un'approssimazione della posizione di equilibrio $$S \mapsto \mathbf{x}(S)$$ procedendo allo stesso modo. Poiché $$\mathbf{x}^{\prime}=\cos \alpha\,\mathbf{e}_{1}+\sin \alpha\,\mathbf{e}_{2}$$ (dato che si trascura la deformazione di estensione), si ottiene al primo ordine:

$$
\mathbf{x}^{\prime}(S)=\mathbf{e}_{1}+\alpha(S) \mathbf{e}_{2}, \quad \mathbf{x}(0)=\mathbf{0}.
$$

Da cui, integrando

$$
\mathbf{x}(S)=S \mathbf{e}_{1}+\left(\frac{\mathcal{F} \sin \omega}{6 \mathrm{EI}}\left(3 \ell_{\mathrm{R}}-S\right) S^{2}-\frac{\mathcal{P}}{24 \mathrm{EI}\ell_{\mathrm{R}}}\left(6 \ell_{\mathrm{R}}^{2}-4 \ell_{\mathrm{R}} S+S^{2}\right) S^{2}\right) \mathbf{e}_{2}
$$

la freccia all'estremità vale

$$
w\left(\ell_{\mathrm{R}}\right)=\frac{\mathcal{F} \sin \omega \ell_{\mathrm{R}}^{3}}{3 \mathrm{EI}}-\frac{\mathcal{P} \ell_{\mathrm{R}}^{3}}{8 \mathrm{EI}} \sim \epsilon \ell_{\mathrm{R}}
$$

e $$w\left(\ell_{\mathrm{R}}\right) / \ell_{\mathrm{R}}$$ è quindi anch'esso dell'ordine di $$\epsilon$$. Se si torna al calcolo degli sforzi interni, poiché $$\alpha$$ è piccolo, si ottiene in prima approssimazione la stessa distribuzione che se il mezzo fosse rigido:

$$
N(S)=\cos \omega \mathcal{F}, \quad T(S)=\sin \omega \mathcal{F}-\left(1-S / \ell_{\mathrm{R}}\right) \mathcal{P}, \quad M(S)=\sin \omega \mathcal{F}\left(\ell_{\mathrm{R}}-S\right)-\frac{1}{2}\left(1-S / \ell_{\mathrm{R}}\right)^{2} \mathcal{P} \ell_{\mathrm{R}}.
$$

Si potrebbe raffinare l'approssimazione calcolando i termini successivi dello sviluppo asintotico. Questo è lasciato come esercizio.

> **Esercizio 4.5.** Calcolare il termine successivo $$\alpha_{2}$$ dello sviluppo asintotico dell'angolo tangente nel caso di un carico debole per il problema della trave di Galileo.

$$\square$$

### Carico moderato

Nel regime moderato $$\mathcal{F}+\mathcal{P}\sim\mathcal{F}_{0}\ll\mathrm{EA}$$, perciò trascuriamo l'estensione ma conserviamo la flessione e la cinematica non lineare. Se il peso è presente, l'equazione dipende esplicitamente da $$S$$ e la risoluzione è in generale numerica. Ponendo $$\mathcal{P}=0$$ otteniamo invece un integrale primo e studiamo

$$
\left\{
\begin{array}{l}
\mathrm{EI}\alpha^{\prime\prime}(S)-\mathcal{F}\sin(\alpha(S)-\omega)=0,\quad S\in(0,\ell_{\mathrm{R}}),\\
\alpha(0)=0,\qquad \alpha'(\ell_{\mathrm{R}})=0.
\end{array}
\right.
$$

Consideriamo $$\omega \in(-\pi, 0)$$, quindi la forza è orientata verso il basso. Questo non è limitativo perché

1. il caso $$\omega= \pm \pi$$ (compressione semplice) corrisponde al problema dell'elastica inestensibile;
1. il caso $$\omega=0$$ (trazione semplice) ammette come unica soluzione $$\alpha \equiv 0$$;
1. i casi $$\omega \in(0, \pi)$$ si deducono da quelli che tratteremo tramite simmetria.

**Integrale primo.** Moltiplicando l'equazione differenziale per $$\alpha'(S)$$ otteniamo

$$
0=\mathrm{EI} \alpha^{\prime \prime} \alpha^{\prime}-\mathcal{F} \sin (\alpha-\omega) \alpha^{\prime}=\frac{d}{d S}\left(\frac{1}{2} \mathrm{EI} \alpha^{\prime 2}+\mathcal{F} \cos (\alpha-\omega)\right)
$$

Di conseguenza, $$\frac{1}{2} \mathrm{EI} \alpha^{\prime 2}+\mathcal{F} \cos (\alpha-\omega)$$ è costante in $$\left(0, \ell_{\mathrm{R}}\right)$$ e poiché $$\alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0$$ si può scrivere l'integrale primo nella forma

$$
\mathrm{EI}\; \alpha^{\prime 2}=2 \mathcal{F}\left(\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)\right) \tag{4.30}
$$

dove $$\alpha_{\ell}\in(\omega,0)$$ è il parametro di tiro che determina la costante. L'angolo tangente $$\alpha(\ell_{\mathrm{R}})$$ assume il valore $$\alpha_{\ell}$$ oppure $$2\pi + 2\omega -\alpha_{\ell}$$ a seconda dei rami considerati, vedi Figura 4.19.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-175.jpg)


*Figura 4.19 - Costruzione nel piano delle fasi per la trave di Galileo con $$\omega<0$$ e gravità trascurata. Per $$\alpha_{\ell}\in(\omega,0)$$, il ramo principale si ottiene percorrendo l’arco $$\mathbf{AB}$$, il secondario l’arco $$\mathbf{CD}$$ e il terziario l’arco $$\mathbf{AD}$$. Gli altri rami si costruiscono allo stesso modo. Le curve rappresentate corrispondono a $$\omega=-3\pi/4$$ e $$\alpha_{\ell}=-\pi/4$$.*

Nello spazio delle fasi ciò corrisponde a una curva chiusa che passa per i punti $$\mathbf{B}=\left(\alpha_{\ell}, 0\right)$$ e $$\mathbf{D}=\left(2 \omega+2 \pi-\alpha_{\ell}, 0\right)$$, vedi figura 4.19. A causa dell'inclinazione $$\omega$$ della forza, questa curva non è centrata in $$\alpha=0$$ ma in $$\alpha=\omega+\pi>0$$. Per un dato $$\alpha_{\ell}$$, dato che $$\alpha(0)=0$$ e $$\alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0$$, si deve partire dai punti $$\mathbf{A}$$ o $$\mathbf{C}$$ per arrivare a $$\mathbf{B}$$ o $$\mathbf{D}$$ quando $$S=\ell_{\mathrm{R}}$$ La risoluzione grafica e la costruzione dei primi tre rami sono descritti nella figura 4.19. Una volta ottenuta la relazione tra $$\mathcal{F}$$ e $$\alpha\left(\ell_{\mathrm{R}}\right)$$, la configurazione di equilibrio si ottiene tramite semplice integrazione. Questa costruzione delle configurazioni di equilibrio viene descritta di seguito per i primi tre rami.
(a) Ramo principale. Quando $$\alpha_{\ell}=0$$, i punti $$\mathbf{A}$$ e $$\mathbf{B}$$ coincidono con $$\mathbf{O}$$ nello spazio delle fasi, soluzione è $$\alpha \equiv 0$$, la trave si trova nella sua configurazione naturale di riferimento che corrisponde al punto $$\mathbf{O}$$ nel piano ( $$\mathcal{F}, \alpha_{\ell}$$ ). Quando $$\alpha_{\ell} \in(\omega, 0)$$, il punto $$\mathbf{A}$$ nello spazio delle fasi corrisponde a $$S=0$$. Quando $$S$$ cresce da 0 a $$\ell_{\mathrm{R}}$$, si percorre l'arco $$\mathbf{A B}$$ nello spazio delle fasi, il punto $$\mathbf{B}$$ corrisponde a $$S=\ell_{\mathrm{R}}$$. Poiché $$\alpha$$ decresce da 0 a $$\alpha_{\ell}$$, la relazione tra $$\mathcal{F}$$ e $$\alpha_{\ell}$$ si ottiene per quadratura usando (4.30):

$$
\int_{\alpha_{\ell}}^{0} \frac{d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}=\sqrt{\frac{2 \mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}
$$

Quando $$\alpha_{\ell}$$ decresce da $$0$$ a $$\omega$$, $$\mathcal{F}$$ cresce da $$0$$ a $$+\infty$$. Integriamo quindi la tangente usando la (4.30) e la condizione $$\mathbf{x}(0)=\mathbf{O}$$:

$$
\left\{\begin{array}{l}
d x_{1}=\cos \alpha\, d S=-\sqrt{\frac{\mathrm{EI}}{2 \mathcal{F}}} \frac{\cos \alpha\, d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}} \\
d x_{2}=\sin \alpha\, d S=-\sqrt{\frac{\mathrm{EI}}{2 \mathcal{F}}} \frac{\sin \alpha\, d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}
\end{array}\right.
$$

Otteniamo così una curva parametrizzata dall'angolo tangente $$\alpha$$. Le configurazioni di equilibrio per $$\omega=-3 \pi / 4$$ e $$\alpha_{\ell}=-\pi / 4$$ oppure $$-3 \pi / 4+\pi / 180$$ sono rappresentate in rosso in figura 4.20.
(b) Ramo secondario. Quando $$\alpha_{\ell}=0$$, i punti $$\mathbf{C}$$ e $$\mathbf{D}$$ sono rispettivamente in $$\mathbf{O}$$ e $$\mathbf{D}_{0}= (2 \pi+2 \omega, 0)$$ nello spazio delle fasi. Bisogna esercitare una forza $$\mathcal{F}_{*}$$ perché l’equilibrio sia possibile, questa forza si calcola tramite la (4.30)

$$
\int_{0}^{\pi+\omega} \frac{2 d \alpha}{\sqrt{\cos \omega-\cos (\alpha-\omega)}}=\sqrt{\frac{2 \mathcal{F}_{*}}{\mathrm{EI}}} \ell_{\mathrm{R}}
$$

Quando $$\alpha_{\ell} \in(\omega, 0)$$, il punto $$\mathbf{C}$$ nello spazio delle fasi corrisponde a $$S=0$$. Quando $$S$$ cresce da 0 a $$\ell_{\mathrm{R}}$$, si percorre l’arco $$\mathbf{C D}$$ nello spazio delle fasi, il punto $$\mathbf{D}$$ corrisponde a $$S=\ell_{\mathrm{R}}$$. L’angolo tangente $$\alpha$$ cresce da 0 a $$2 \pi+2 \omega-\alpha_{\ell}$$ e la relazione tra $$\mathcal{F}$$ e $$\alpha_{\ell}$$ si ottiene per quadratura tramite la (4.30):

$$
\int_{0}^{2 \pi+2 \omega-\alpha_{\ell}} \frac{d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}=\sqrt{\frac{2 \mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}
$$

espressione che può anche essere scritta come un integrale ellittico di prima specie tramite un cambio di variabile. Quando $$\alpha_{\ell}$$ decresce da 0 a $$\omega$$, il punto ( $$\mathcal{F}, 2 \pi+2 \omega-\alpha_{\ell}$$) descrive il ramo secondario (in viola in figura 4.19). La configurazione di equilibrio della trave nello spazio fisico si ottiene per integrazione utilizzando la (4.30) e la condizione di incastro in $$\mathbf{O}$$:

$$
\left\{\begin{array}{l}
d x_{1}=\cos \alpha d S=\sqrt{\frac{\mathrm{EI}}{2 \mathcal{F}}} \frac{\cos \alpha d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}} \\
d x_{2}=\sin \alpha d S=\sqrt{\frac{\mathrm{EI}}{2 \mathcal{F}}} \frac{\sin \alpha d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}
\end{array}\right.
$$

Otteniamo anche in questo caso una curva parametrizzata dall'angolo tangente $$\alpha$$. Le configurazioni di equilibrio per $$\omega=-3 \pi / 4$$ e $$\alpha_{\ell}=-\pi / 4$$ oppure $$-3 \pi / 4+\pi / 180$$ sono rappresentate in violetto in figura 4.20.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-177.jpg)

*Figura 4.20 — Configurazioni di equilibrio dell’asta sui primi tre rami per $$\omega=-3\pi/4$$: linea continua per $$\alpha_{\ell}=-\pi/4$$, tratteggiata per $$\alpha_{\ell}=-3\pi/4+\pi/180$$. Rosso: arco $$\mathbf{AB}$$ del ramo principale; viola: arco $$\mathbf{CD}$$ del ramo secondario; blu: arco $$\mathbf{AD}$$ del ramo terziario. Sul ramo terziario compare un cappio.*

(c) Ramo terziario. Esso parte come il ramo secondario dal punto ( $$\mathcal{F}_{*}, 2 \pi+2 \omega$$ ) che corrisponde a $$\alpha_{\ell}=0$$. Quando $$\alpha_{\ell} \in(\omega, 0)$$, il punto $$\mathbf{A}$$ nello spazio delle fasi corrisponde a $$S=0$$. Quando $$S$$ cresce da 0 a $$\ell_{\mathrm{R}}$$, si percorre l’arco AD nello spazio delle fasi, il punto $$\mathbf{D}$$ corrisponde a $$S=\ell_{\mathrm{R}}$$. L’angolo tangente $$\alpha$$ decresce inizialmente da 0 a $$\alpha_{\ell}$$ prima di crescere fino a $$2 \pi+2 \omega-\alpha_{\ell}$$. La relazione tra
$$\mathcal{F}$$ e $$\alpha_{\ell}$$ si ottiene per quadratura tramite la (4.30):

$$
\int_{\alpha_{\ell}}^{0} \frac{d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}+\int_{\alpha_{\ell}}^{2 \pi+2 \omega-\alpha_{\ell}} \frac{d \alpha}{\sqrt{\cos \left(\alpha_{\ell}-\omega\right)-\cos (\alpha-\omega)}}=\sqrt{\frac{2 \mathcal{F}}{\mathrm{EI}}} \ell_{\mathrm{R}}
$$

Quando $$\alpha_{\ell}$$ decresce da 0 a $$\omega$$, il punto ( $$\mathcal{F}, 2 \pi+2 \omega-\alpha_{\ell}$$) descrive il ramo terziario (in blu nella figura 4.19). La configurazione di equilibrio della trave nello spazio fisico si ottiene mediante integrazione utilizzando la (4.30) e la condizione di incastro in $$\mathbf{O}$$. Le configurazioni di equilibrio per $$\omega=-3 \pi / 4$$ e $$\alpha_{\ell}=-\pi / 4$$ oppure $$-3 \pi / 4+\pi / 180$$ sono rappresentate in blu in figura 4.20.

2. **Influenza dell’orientazione della forza.** Per $$\omega$$ vicino a $$\pm\pi$$, il problema mostra la sensibilità alle imperfezioni del sistema perfetto di Eulero. La Figura 4.21 rappresenta i primi tre rami per $$\omega=-\pi+\pi/180$$, cioè per un disallineamento di un grado. Il ramo principale deriva dalla deformazione del ramo fondamentale e di una semibranca biforcata del sistema perfetto; il ramo secondario deriva dall’altra porzione del ramo fondamentale e dalla semibranca opposta. L’imperfezione modifica soprattutto la risposta in prossimità dei punti di biforcazione. Per una forza verticale, $$\omega=-\pi/2$$, l’imperfezione è grande e i rami differiscono sensibilmente da quelli perfetti, pur conservandone il numero.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-178.jpg)


*Figura 4.21a — Primi tre rami nel piano $$(\mathcal{F},\alpha(\ell_{\mathrm{R}}))$$ per $$\omega=-179^{\circ}$$; il tratteggio mostra i rami del sistema perfetto.*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-179.jpg)


*Figura 4.21b — Ramo principale per un disallineamento di $$1^{\circ}$$ e per una forza verticale; le linee tratteggiate indicano i corrispondenti rami del sistema perfetto e le asintoti.*

3. Influenza dell’intensità della forza. Per $$\omega=\pm\pi$$ la trave resta rettilinea finché la forza non supera il carico critico $$\mathcal{F}_{0}$$. Se la forza possiede una componente trasversale, la trave si flette per ogni valore di $$\mathcal{F}$$. L’entità della flessione dipende dall’intensità e dall’orientazione della forza. Le figure seguenti mostrano un disallineamento di $$1^{\circ}$$ e il caso di una forza verticale.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-179%281%29.jpg)

*Figura 4.21 - Caso $$\omega=179^{\circ}$$: disallineamento di $$1^{\circ}$$ della forza di compressione. Non si ha biforcazione, ma la configurazione di equilibrio varia rapidamente presso il carico critico. Per grandi valori di $$\mathcal{F}$$ la configurazione si avvicina al caso perfetto $$\omega=-\pi$$ del problema di Eulero.*

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-180.jpg)

*Figura 4.22 — Per $$\omega=-\pi/2$$ la trave si flette progressivamente verso la verticale al crescere della forza. Per grandi valori di $$\mathcal{F}$$ compare uno strato limite presso l'incastro.*

### Carico forte

Nel caso di carico forte si può comunque trascurare la deformazione di estensione rispetto a 1, il che equivale a considerare la trave come inestensibile. L’equazione differenziale che governa l’angolo tangente si può quindi scrivere

$$
\frac{4 \mathcal{F}_{0}}{\pi^{2} \mathcal{F}} \frac{d^{2} \alpha}{d \zeta^{2}}(\zeta)+\sin (\omega-\alpha(\zeta))-\frac{\mathcal{P}}{\mathcal{F}}(1-\zeta) \cos \alpha(\zeta)=0, \quad \forall \zeta \in(0,1)
$$

Il piccolo parametro $$\mathcal{F}_{0}/\mathcal{F}$$ moltiplica la derivata di ordine superiore. Nel limite trascuriamo la rigidezza flessionale e otteniamo l'equilibrio di un filo inestensibile:

$$
\left\{\begin{array}{l}
\mathcal{F} \sin (\omega-\alpha(S))-\mathcal{P}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \cos \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\mathbf{x}^{\prime}(S)=\cos \alpha(S) \mathbf{e}_{1}+\sin \alpha(S) \mathbf{e}_{2}, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\alpha(0)=0, \quad \mathbf{x}(0)=\mathbf{0}, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0
\end{array}\right.
$$

Questo problema coincide, nell'interno, con quello del filo pesante inestensibile trattato nella sezione 4.3.3, ma differisce per le condizioni al contorno e per la condizione di stabilità. Infatti, la prima equazione non è altro che l’annullamento dello sforzo di taglio, $$T(S)=0$$. Essa determina l’orientazione locale del filo tramite $$\operatorname{tg} \alpha(S)$$:

$$
\operatorname{tg} \alpha(S)=\operatorname{tg} \omega-\frac{\mathcal{P}\left(\ell_{\mathrm{R}}-S\right)}{\mathcal{F} \ell_{\mathrm{R}} \cos \omega}
$$

Questa equazione ammette sistematicamente due soluzioni, $$\alpha(S)$$ e $$\pi+\alpha(S)$$, e bisogna aggiungere la condizione di stabilità, cioè la positività della forza normale $$N(S) \geq 0$$, per discriminare tra le due possibilità. Per esempio, se si trascura il peso si ottiene

$$
\mathcal{P}=0, \quad \operatorname{tg} \alpha(S)=\operatorname{tg} \omega, \quad N(S)=\mathcal{F} \cos (\omega-\alpha(S))
$$

La condizione di stabilità permette di mantenere solo la soluzione per cui $$\alpha(S)=\omega$$ in ogni punto, escludendo tutte quelle in cui $$\alpha(S)=\omega-\pi$$ in certi punti.
La posizione di equilibrio stabile fornita dal modello di filo inestensibile generalmente non verifica nessuna delle due condizioni al contorno $${ }^{14}$$. Si avrà dunque la formazione di strati limite alle due estremità. Si potrebbero calcolare questi strati limite come fatto per il problema di instabilità di Eulero, per ottenere una migliore approssimazione della configurazione di equilibrio vicino alle estremità. Questi calcoli non vengono però qui sviluppati.

> **Risultato per il carico forte.** Trascurando la rigidezza flessionale e selezionando la configurazione con $$N(S)\geq0$$, approssimiamo la trave di Galileo mediante il filo pesante inestensibile della sezione 4.3.3:

$$
\left\{\begin{array}{l}
x_{1}(S)=\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \operatorname{argsh}\left(\frac{\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)}{\mathcal{F}_{1}}\right)-\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \operatorname{argsh}\left(\frac{\mathcal{F}_{2}-\varrho_{\mathrm{R}} g \ell_{\mathrm{R}}}{\mathcal{F}_{1}}\right) \\
x_{2}(S)=\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \sqrt{1+\frac{\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g\left(\ell_{\mathrm{R}}-S\right)\right)^{2}}{\mathcal{F}_{1}^{2}}}-\frac{\mathcal{F}_{1}}{\varrho_{\mathrm{R}} g} \sqrt{1+\frac{\left(\mathcal{F}_{2}-\varrho_{\mathrm{R}} g \ell_{\mathrm{R}}\right)^{2}}{\mathcal{F}_{1}^{2}}}
\end{array}\right.
$$

dove $$\mathcal{F}_{1}=\mathcal{F} \cos \omega$$, $$\mathcal{F}_{2}=\mathcal{F} \sin \omega$$. Questa soluzione approssimata, che in generale non verifica le condizioni al contorno di incastro per $$S=0$$ e di derivata nulla della rotazione per $$S=\ell_{\mathrm{R}}$$, può essere migliorata calcolando dei correttori di strato limite alle due estremità.

### Carico estremo

Quando $$\mathcal{F}+\mathcal{P}\sim\mathrm{EA}$$ non possiamo trascurare la deformazione estensionale, mentre la flessione rimane asintoticamente trascurabile. Otteniamo il problema di un filo estensibile:

$$
\left\{\begin{array}{l}
\mathcal{F} \sin (\omega-\alpha(S))-\mathcal{P}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \cos \alpha(S)=0, \quad \forall S \in\left(0, \ell_{\mathrm{R}}\right) \\
\mathbf{x}^{\prime}(S)=\left(1+\frac{\mathcal{F}}{\mathrm{EA}} \cos (\omega-\alpha(S))-\frac{\mathcal{P}}{\mathrm{EA}}\left(1-\frac{S}{\ell_{\mathrm{R}}}\right) \sin \alpha(S)\right)\left(\cos \alpha(S) \mathbf{e}_{1}+\sin \alpha(S) \mathbf{e}_{2}\right), \\
\alpha(0)=0, \quad \mathbf{x}(0)=\mathbf{0}, \quad \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)=0.
\end{array}\right.
$$

Si differenzia da quello ottenuto nel caso di carico forte solo per la considerazione della deformazione d’estensione. Anche qui, la posizione di equilibrio fornita dal modello di filo estensibile generalmente non verifica le condizioni al contorno; vi sarà quindi uno strato limite alle due estremità, che si potrebbe calcolare per avere una migliore approssimazione della configurazione di equilibrio vicino alle estremità. Questi strati limite sono diversi da quelli del caso di carico forte, proprio perché la deformazione di estensione ora non è trascurabile. Tali calcoli non vengono qui svolti.

> **Risultato per il carico estremo.** Selezionando le soluzioni con sforzo normale non negativo, approssimiamo la trave di Galileo mediante il filo pesante estensibile della sezione 4.3.3. Anche questa soluzione approssimata, che generalmente non verifica le condizioni di incastro in $$S=0$$ e di derivata nulla della rotazione in $$S=\ell_{\mathrm{R}}$$, può essere migliorata calcolando correttori di strato limite alle due estremità.

### Studio comparativo

Si può riassumere l’intero studio del problema della trave di Galileo con la seguente tabella, che indica il modello più adatto a seconda dell’ordine di grandezza dell’intensità del carico:
| | | | | |
| --- | --- | --- | --- | --- |
| Carico | debole $$\mathcal{F}+\mathcal{P} \ll \mathcal{F}_{0} \ll \mathrm{EA}$$ | moderato $$\mathcal{F}+\mathcal{P} \sim \mathcal{F}_{0} \ll \mathrm{EA}$$ | forte $$\mathcal{F}_{0} \ll \mathcal{F}+\mathcal{P} \ll \mathrm{EA}$$ | estremo $$\mathcal{F}_{0} \ll \mathcal{F}+\mathcal{P} \sim \mathrm{EA}$$ |
| Deflessione Estensione | piccolo spostamento trascurabile | grande spostamento trascurabile | grande spostamento trascurabile | grande spostamento non trascurabile |
| Modello | mezzo rigido con correzioni elastiche | trave inestensibile | <span>filo inestensibile<br>+ strati limite</span> | <span>filo elastico<br>+ strati limite</span> |

*Tabella 4.5 - I modelli più adatti a seconda dell’ordine di grandezza del carico per il problema della trave di Galileo.*

Confrontiamo ora le configurazioni previste dai modelli semplificati con la soluzione completa nel caso di forza verticale e peso trascurabile. La figura 4.23 mostra che il modello linearizzato è accurato per $$\mathcal{F}<\mathcal{F}_{0}/4$$, mentre il modello di filo con correttore di strato limite è accurato per $$\mathcal{F}>5\mathcal{F}_{0}$$. Fra questi regimi utilizziamo il modello non lineare di trave inestensibile.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-183.jpg)

*Figura 4.23 — Confronto dei modelli per $$\omega=-\pi/2$$: trave inestensibile in rosso, flessione linearizzata in verde tratteggiato, filo inestensibile con correttore di strato limite in blu tratteggiato.*

---

[← 4.4 Statica delle barre inflessibili o non flesse](4-4-statica-delle-barre-inflessibili-o-non-flesse.md) · [Indice](../README.md) · [4.6 Caso dei piccoli spostamenti →](4-6-caso-dei-piccoli-spostamenti.md)

