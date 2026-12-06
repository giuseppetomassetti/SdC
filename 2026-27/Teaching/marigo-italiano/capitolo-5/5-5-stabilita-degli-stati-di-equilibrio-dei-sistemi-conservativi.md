---
title: "5.5 Stabilità degli stati di equilibrio dei sistemi conservativi"
versione: 2
stato: revisione editoriale completa
---

# 5.5 Stabilità degli stati di equilibrio dei sistemi conservativi

[Convenzioni di notazione](../concordanza-notazione.md)

[← 5.4 Proprietà energetiche degli stati di equilibrio dei sistemi conservativi](5-4-proprieta-energetiche-degli-stati-di-equilibrio-dei-sistemi-conservativi.md) · [Indice](../README.md) · [6.1 Cinematica dei mezzi curvilinei →](../capitolo-6/6-1-cinematica-dei-mezzi-curvilinei.md)

---

## Orientamento

La sezione formula il criterio energetico di stabilità e ne ricava condizioni necessarie per barre rettilinee, fili estensibili ed elastica di Eulero.

**Contenuti**

- 5.5.1 Il criterio di stabilità energetica
- 5.5.2 Condizioni di stabilità necessarie per barre non inflesse
- 5.5.3 Condizioni di stabilità necessarie per i fili estensibili
- 5.5.4 Stabilità delle configurazioni di equilibrio dell'elastica

> **Nota editoriale sulle formule.** Alcune etichette testuali interne alle formule risultano corrotte nella fonte digitale. Sono conservate senza ricostruzioni congetturali; i pedici ripetuti ex sono stati ricondotti a un solo ex.

Nel capitolo 4 abbiamo incontrato sistemi con più configurazioni di equilibrio sotto lo stesso carico: l’asta rigida soggetta a gravità e forza centrifuga, l’anello caricato, i fili e l’elastica di Eulero. In alcuni casi abbiamo selezionato empiricamente gli equilibri fisicamente rilevanti, imponendo per esempio che un filo sia teso oppure verificando il carattere restitutivo del momento risultante. Vogliamo ora giustificare tali scelte mediante un criterio generale basato sull’energia potenziale dei sistemi conservativi.

## 5.5.1 Il criterio di stabilità energetica

Cominciamo da una formulazione informale.

> **Definizione 5.6 (Criterio energetico di stabilità).** Una configurazione cinematicamente ammissibile di un sistema conservativo è stabile se nessuna configurazione ammissibile sufficientemente vicina possiede energia potenziale minore. Ogni piccola perturbazione ammissibile di uno stato stabile richiede dunque un apporto di energia.

Le configurazioni stabili sono quindi minimi locali dell’energia potenziale. Per punti materiali e corpi rigidi questa proprietà può essere dedotta da una definizione dinamica di stabilità; per i mezzi curvilinei deformabili la assumiamo qui come criterio.
Formalizziamo la vicinanza mediante movimenti virtuali. Sia $$\mathcal{C}_{\mathrm{ad}}$$ l’insieme delle configurazioni cinematicamente ammissibili ed sia $$\mathcal{P}_{\mathrm{Tot.}}:\mathcal{C}_{\mathrm{ad}}\to\mathbb{R}$$ l’energia potenziale. Data $$\mathbf{x}\in\mathcal{C}_{\mathrm{ad}}$$, consideriamo un movimento virtuale $$\{\mathbf{x}_{h}\circ\mathrm{s}\}_{|h|\leq\bar h}$$ interamente contenuto in $$\mathcal{C}_{\mathrm{ad}}$$. La stabilità richiede

$$
\mathcal{P}_{\mathrm{tot}}(\mathbf{x}) \leq \mathcal{P}_{\mathrm{tot}}\left(\mathbf{x}_{h} \circ \mathrm{s}\right) \quad \text {per}|h| \text {piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo piccolo} \tag{5.43}
$$

La disuguaglianza deve valere per ogni movimento virtuale ammissibile. Supponiamo che la dipendenza da $$h$$ sia almeno due volte differenziabile in $$h=0$$ e indichiamo con $$\stackrel{*}{\boldsymbol{\xi}}$$ e $$\stackrel{**}{\boldsymbol{\xi}}$$ la velocità e l’accelerazione virtuali:

$$
\stackrel{*}{\boldsymbol{\xi}}(s)=\left.\frac{d}{d h}\left(\mathbf{x}_{h}(s)\right)\right|_{h=0}, \quad \stackrel{* *}{\boldsymbol{\xi}}(s)=\left.\frac{d^{2}}{d h^{2}}\left(\mathbf{x}_{h}(s)\right)\right|_{h=0}
$$

Dalla (5.43) ricaviamo condizioni necessarie di stabilità. Sviluppiamo la configurazione al secondo ordine in $$h$$:

$$
\mathbf{x}_{h} \circ \mathrm{s}(S)=\mathbf{x}(S)+h \stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s}(S)+\frac{1}{2} h^{2} \stackrel{* *}{\boldsymbol{\xi}} \circ \mathrm{s}(S)+o\left(h^{2}\right)
$$

Sviluppando anche l’energia potenziale otteniamo

$$
\mathcal{P}_{\mathrm{tot}}\left(\mathbf{x}_{h} \circ \mathrm{s}\right)=\mathcal{P}_{\mathrm{tot}}(\mathbf{x})+h \mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+\frac{1}{2} h^{2} \mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{* *}{\boldsymbol{\xi}})+\frac{1}{2} h^{2} \mathcal{P}_{\mathrm{tot}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+o\left(h^{2}\right)
$$

La (5.43) implica

$$
0 \leq h \mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+\frac{1}{2} h^{2} \mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{* *}{\boldsymbol{\xi}})+\frac{1}{2} h^{2} \mathcal{P}_{\mathrm{tot}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+o\left(h^{2}\right) \tag{5.44}
$$

Per $$h>0$$, dividendo (5.44) per $$h$$ e passando al limite otteniamo $$\mathcal{P}_{\mathrm{Tot.}}^{\prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})\geq0$$; con $$h<0$$ otteniamo la disuguaglianza opposta. Poiché le velocità virtuali sono arbitrarie,

$$
\mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})=0, \quad \forall \stackrel{*}{\boldsymbol{\xi}} \in \mathcal{V}_{\text {Ad esempio,}}(\mathbf{x}) \tag{5.45}
$$

Ogni configurazione stabile rende dunque stazionaria l’energia potenziale e, per il teorema precedente, è una configurazione di equilibrio. La stazionarietà è una condizione necessaria del primo ordine, ma non è in generale sufficiente. Sostituendola nella (5.44), dividendo per $$h^{2}$$ e passando al limite ricaviamo la condizione necessaria del secondo ordine

$$
\mathcal{P}_{\mathrm{tot}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+\mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{* *}{\boldsymbol{\xi}}) \geq 0
$$

Quando l’accelerazione virtuale appartiene allo spazio tangente $$\mathcal{V}_{\mathrm{ad}}(\mathbf{x})$$, la stazionarietà annulla il secondo termine e la condizione si riduce alla non negatività della seconda variazione.

> **Proposizione 5.14 (Condizioni necessarie di stabilità).** Se $$\mathbf{x}\in\mathcal{C}_{\mathrm{ad}}$$ è stabile, allora è una configurazione di equilibrio e soddisfa la condizione del secondo ordine

$$
\mathcal{P}_{\mathrm{tot}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})+\mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{* *}{\boldsymbol{\xi}}) \geq 0 \tag{5.46}
$$

per ogni coppia ammissibile formata da velocità e accelerazione virtuali.

**Dimostrazione.** Per ogni curva ammissibile $$h\mapsto\mathbf{x}_h$$, la minimalità locale fornisce la disuguaglianza (5.44). Dividendo per $$h$$ e facendo tendere $$h$$ a zero dai due lati otteniamo la stazionarietà, dunque l'equilibrio. Sottraendo il termine lineare ormai nullo, dividendo per $$h^2$$ e passando al limite si ottiene (5.46). $$\square$$

Applichiamo ora il criterio ad alcuni esempi.

## 5.5.2 Condizioni di stabilità necessarie per barre non inflesse

Consideriamo il problema della barra rettilinea della sezione 5.4.2. Poiché $$\mathcal{C}_{\mathrm{ad}}$$ è uno spazio vettoriale, una configurazione di equilibrio $$u$$ soddisfa $$\mathcal{P}_{\mathrm{Tot.}}^{\prime}(u)(\stackrel{*}{u}\circ\mathrm{s})=0$$ per ogni $$\stackrel{*}{u}\circ\mathrm{s}\in\mathcal{C}_{\mathrm{ad}}$$. Scegliamo

$$
\mathbf{u}_{h} \circ \mathrm{s}=\mathbf{u}+h \stackrel{*}{\mathbf{u}} \circ \mathrm{s} \quad \text {— sì,} \quad \stackrel{*}{\mathbf{u}} \circ \mathrm{s} \in \mathcal{C}_{\mathrm{ad}}.
$$

L’accelerazione virtuale è nulla; la condizione necessaria di stabilità diventa

$$
\mathcal{P}_{\mathrm{tot}}^{\prime \prime}(u)(\stackrel{*}{u} \circ \mathrm{~s}) \geq 0, \quad \forall \stackrel{*}{u} \circ \mathrm{~s} \in \mathcal{C}_{\mathrm{ad}}
$$

Il calcolo della seconda variazione è diretto. Il potenziale dei carichi morti dipende linearmente da $$u$$ e ha seconda variazione nulla. Restano l’energia elastica e il potenziale delle forze distribuite:

$$
0 \leq \int_{0}^{\ell_{\mathrm{R}}}\left(\mathrm{~W}_{\mathrm{ex}}^{\prime \prime}\left(u^{\prime}(S)\right) \frac{d \stackrel{*}{u}}{d s}(s)^{2} \mathrm{~s}^{\prime}(S)^{2}+\varrho_{\mathrm{R}}(S) \Phi^{\prime \prime}(s) \stackrel{*}{u}(s)^{2}\right) d S, \quad \forall \stackrel{*}{u} \circ \mathrm{~s} \in \mathcal{C}_{\mathrm{ad}} \tag{5.47}
$$

Qui $$s=\mathrm{s}(S)=S+u(S)$$. Il primo termine contiene il modulo tangente $$\mathrm{W}_{\mathrm{ex}}^{\prime\prime}(\varepsilon)$$ moltiplicato per il quadrato della velocità virtuale di deformazione estensionale.
Mostriamo che il modulo tangente deve essere non negativo in ogni punto $$S_{0}$$ nel quale la deformazione $$\varepsilon=u^{\prime}$$ è definita e continua. Scegliamo un campo virtuale localizzato attorno a $$S_{0}$$:

$$
\stackrel{*}{u}(0)=0, \quad \frac{d \stackrel{*}{u} \circ \mathrm{~s}}{d S}(S)=\left\{\begin{array}{lll}
+1 & \text {S} S \in\left(S_{0}-\epsilon, S_{0}\right) & \stackrel{*}{u} \circ \mathrm{~s} \\
-1 & \text {S} S \in\left(S_{0}, S_{0}+\epsilon\right), & \uparrow \\
0 & \text {se non} & 0 \\
\epsilon>0 \text {è un narametro netit fiatio a tendere verso} 0 & \overbrace{\epsilon}^{\epsilon} \underbrace{}_{S_{0}} & \ell_{\mathrm{R}} S
\end{array}\right.
$$

Il campo è nullo fuori da $$(S_{0}-\epsilon,S_{0}+\epsilon)$$, lineare a tratti nell’intervallo e vale $$\epsilon$$ in $$S_{0}$$. Sostituendolo nella (5.47) otteniamo

$$
0 \leq \int_{S_{0}-\epsilon}^{S_{0}+\epsilon}\left(\mathrm{W}_{\mathrm{ex}}^{\prime \prime}(\varepsilon(S))+\varrho_{\mathrm{R}}(S) \Phi^{\prime \prime}(\mathrm{s}(S)) \stackrel{*}{u}(\mathrm{s}(S))^{2}\right) d S
$$

Dividendo per $$\epsilon$$ e passando al limite per $$\epsilon\to0$$, usando $$\lvert\stackrel{*}{u}\rvert^{2}\leq\epsilon^{2}$$ e la continuità di $$\varepsilon$$ in $$S_{0}$$, segue $$\mathrm{W}_{\mathrm{ex}}^{\prime\prime}(\varepsilon(S_{0}))\geq0$$.

> **Proposizione 5.15.** In una configurazione di equilibrio stabile di una barra elastica soggetta a forze conservative, il modulo tangente estensionale è non negativo in ogni punto nel quale la deformazione estensionale è definita e continua:

$$
\mathrm{W}_{\mathrm{ex}}^{\prime \prime}\left(u^{\prime}(S)\right) \geq 0, \quad \forall S \in\left(0, \ell_{R}\right) \backslash \mathbb{P}_{R}
$$

dove $$\mathbb{P}_{\mathrm{R}}$$ è l’insieme dei punti nei quali $$u^{\prime}$$ non è definita o non è continua.

**Dimostrazione.** Fissiamo $$S_{0}\notin\mathbb{P}_R$$ e usiamo nella disuguaglianza (5.47) il campo triangolare localizzato costruito sopra. Dividendo per $$\epsilon$$ e passando al limite, il termine di carico scompare perché il campo è $$O(\epsilon)$$, mentre il termine elastico converge a un multiplo positivo di $$\mathrm{W}_{\mathrm{ex}}''(u'(S_{0}))$$. Ne segue la non negatività. $$\square$$

La condizione è automatica se il potenziale elastico è convesso, equivalemente se la legge $$N=\mathrm{W}_{\mathrm{ex}}^{\prime}(\varepsilon)$$ è monotona crescente. Ciò accade per il materiale linearmente elastico, per il quale $$\mathrm{W}_{\mathrm{ex}}^{\prime\prime}=\mathrm{EA}>0$$. La condizione resta soltanto necessaria: il termine contenente $$\Phi^{\prime\prime}$$ nella (5.47) può influire sulla stabilità complessiva.
Se invece la legge forza–deformazione non è monotona, una configurazione stabile può attraversare soltanto stati nei quali la pendenza $$dN/d\varepsilon$$ è non negativa. Nei materiali a memoria di forma, per esempio, il ramo discendente della curva costitutiva non può comparire in una configurazione stabile.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-243.jpg)

## 5.5.3 Condizioni di stabilità necessarie per i fili estensibili

Riprendiamo il filo della sezione 5.4.3 e supponiamo che la forza distribuita sia la gravità uniforme $$-g\mathbf{e}_{2}$$. Tutte le forze esterne sono allora carichi morti e

$$
\mathcal{P}_{\mathrm{ela}}(\tilde{\mathbf{x}})=\int_{0}^{\ell_{\mathrm{R}}} \mathrm{~W}_{\mathrm{ex}}(\tilde{\varepsilon}(S)) d S, \quad \mathcal{P}_{\mathrm{ext}}(\tilde{\mathbf{x}})=\int_{0}^{\ell_{\mathrm{R}}} \varrho_{\mathrm{R}}(S) g \tilde{x_{2}}(S) d S-\sum_{i=1}^{n} \mathcal{F}_{i} \cdot \tilde{\mathbf{x}}\left(S_{i}\right)-\mathcal{F}_{\ell} \cdot \tilde{\mathbf{x}}\left(\ell_{\mathrm{R}}\right)
$$

Le configurazioni ammissibili formano lo spazio affine $$\mathcal{C}_{\mathrm{ad}}$$, il cui spazio vettoriale associato è $$\mathcal{V}_{\mathrm{ad}}$$:

$$
\mathcal{C}_{\mathrm{ad}}=\left\{S \mapsto \tilde{\mathbf{x}}(S) \text {regolare regolare}: \tilde{\mathbf{x}}(0)=\mathbf{x}_{0}\right\}, \quad \mathcal{V}_{\mathrm{ad}}=\{S \mapsto \mathbf{v}(S) \text {regolare regolare}: \mathbf{v}(0)=\mathbf{0}\}.
$$

Richiediamo che $$\mathbf{x}$$ sia continua e derivabile a tratti; la derivata può avere salti. Studiamo una configurazione di equilibrio $$\mathbf{x}$$, che per stabilità deve rendere stazionaria l’energia potenziale:

$$
\mathcal{P}_{\mathrm{tot}}^{\prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s})=0, \quad \forall \stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s} \in \mathcal{V}_{\mathrm{ad}}.
$$

Consideriamo $$\mathbf{x}_{h}\circ\mathrm{s}=\mathbf{x}+h\stackrel{*}{\boldsymbol{\xi}}\circ\mathrm{s}$$ con $$\stackrel{*}{\boldsymbol{\xi}}\circ\mathrm{s}\in\mathcal{V}_{\mathrm{ad}}$$. Poiché il potenziale dei carichi esterni è lineare, la sua seconda variazione è nulla e la condizione (5.46) diventa

$$
\mathcal{P}_{\mathrm{ela}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s}) \geq 0, \quad \forall \stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s} \in \mathcal{V}_{\mathrm{ad}}.
$$

Per calcolare la seconda variazione ripartiamo dalla definizione

$$
\mathcal{P}_{\text {E' un'altra cosa.}}^{\prime \prime}(\mathbf{x})(\stackrel{*}{\boldsymbol{\xi}})=\left.\frac{d^{2}}{d h^{2}}\left(\mathcal{P}_{\text {E' un'altra cosa.}}(\mathbf{x}+h \stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s})\right)\right|_{h=0}=\left.\int_{0}^{\ell_{\mathrm{R}}} \frac{d^{2}}{d h^{2}}\left(\mathrm{~W}_{\text {ex}}\left(\varepsilon_{h}^{\mathrm{R}}(S)\right)\right)\right|_{h=0} d S
$$

dove $$\varepsilon_{h}^{\mathrm{R}}=\|d\mathbf{x}/d S+h\,d(\stackrel{*}{\boldsymbol{\xi}}\circ\mathrm{s})/d S\|-1$$. La regola della catena dà

$$
\left.\frac{d^{2}}{d h^{2}}\left(\mathrm{~W}_{\mathrm{ex}}\left(\varepsilon_{h}^{\mathrm{R}}\right)\right)\right|_{h=0}=\left.\mathrm{W}_{\mathrm{ex}}^{\prime}(\varepsilon) \frac{d^{2} \varepsilon_{h}^{\mathrm{R}}}{d h^{2}}\right|_{h=0}+\mathrm{W}_{\mathrm{ex}}^{\prime \prime}(\varepsilon)\left(\left.\frac{d \varepsilon_{h}^{\mathrm{R}}}{d h}\right|_{h=0}\right)^{2}.
$$

Indicando con l’apice la derivata rispetto a $$S$$, calcoliamo

$$
\frac{d \varepsilon_{h}^{\mathrm{R}}}{d h}=\frac{\left(\mathbf{x}^{\prime}+h(\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s})^{\prime}\right) \cdot(\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s})^{\prime}}{\left\|\mathbf{x}^{\prime}+h(\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s})^{\prime}\right\|}
$$

Poiché $$\mathrm{s}^{\prime}(S)=\|\mathbf{x}^{\prime}(S)\|$$ e $$\mathbf{t}(S)=\mathbf{x}^{\prime}(S)/\|\mathbf{x}^{\prime}(S)\|$$,

$$
\begin{cases}\left.\frac{d \varepsilon_{h}^{\mathrm{R}}(S)}{d h}\right|_{h=0} & =\mathrm{s}^{\prime}(S) \frac{d \stackrel{*}{\boldsymbol{\xi}}}{d s}(s) \cdot \mathbf{t}(S)=\mathrm{s}^{\prime}(S) \stackrel{*}{\varepsilon}(s) \\ \left.\frac{d^{2} \varepsilon_{h}^{\mathrm{R}}(S)}{d h^{2}}\right|_{h=0} & =\mathrm{s}^{\prime}(S)\left\|\frac{d \stackrel{*}{\boldsymbol{\xi}}}{d s}(s)\right\|^{2}-\mathrm{s}^{\prime}(S)\left(\frac{d \stackrel{*}{\boldsymbol{\xi}}}{d s}(s) \cdot \mathbf{t}(S)\right)^{2}=\mathrm{s}^{\prime}(S) \stackrel{*}{\omega}(s)^{2}\end{cases}
$$

Sostituendo nell’espressione della seconda variazione e usando $$N=\mathrm{W}_{\mathrm{ex}}^{\prime}(\varepsilon)$$, la condizione necessaria di stabilità si scrive

$$
0 \leq \int_{0}^{\ell} N(s) \stackrel{*}{\omega}(s)^{2} d s+\int_{0}^{\ell_{\mathrm{R}}} \stackrel{\mathrm{~W}_{\mathrm{ex}}^{\prime \prime}(\varepsilon(S))}{\stackrel{*}{\varepsilon}(\mathrm{s}(S))^{2} \mathrm{s}^{\prime}(S)^{2}} d S, \quad \forall \stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s} \in \mathcal{V}_{\mathrm{ad}} \tag{5.48}
$$

La seconda variazione contiene lo sforzo normale moltiplicato per il quadrato della velocità angolare virtuale e il modulo tangente estensionale moltiplicato per il quadrato della velocità virtuale di deformazione. Se $$N\geq0$$ e $$\mathrm{W}_{\mathrm{ex}}^{\prime\prime}(\varepsilon)\geq0$$ ovunque, la disuguaglianza è soddisfatta. Se una delle due quantità è negativa su un intervallo, costruiamo una perturbazione che viola (5.48).

1. Supponiamo $$N(s)<0$$ in $$(s_{0},s_{1})$$. Nella descrizione euleriana scegliamo

$$
\stackrel{*}{\boldsymbol{\xi}}(s)= \begin{cases}\mathbf{0} & \text {S} 0 \leq s \leq s_{0} \\ \mathbf{e}_{3} \wedge\left(\mathbf{x}(s)-\mathbf{x}\left(s_{0}\right)\right) & \text {S} s_{0} \leq s \leq s_{1} \\ \mathbf{e}_{3} \wedge\left(\mathbf{x}\left(s_{1}\right)-\mathbf{x}\left(s_{0}\right)\right) & \text {S} s_{1} \leq s \leq \ell\end{cases}
$$

Il campo è continuo, si annulla in $$s=0$$ e ha la regolarità richiesta. La sua derivata è nulla fuori da $$(s_{0},s_{1})$$ e vale $$\mathbf{e}_{3}\wedge\mathbf{t}=\mathbf{n}$$ nell’intervallo. Dunque $$\stackrel{*}{\varepsilon}=0$$ ovunque, mentre $$\stackrel{*}{\omega}=1$$ dove $$N<0$$. La (5.48) è violata e la configurazione è instabile.

2. Supponiamo $$\mathrm{W}_{\mathrm{ex}}^{\prime\prime}(\varepsilon(S))<0$$ in $$(S_{0},S_{1})$$. Nella descrizione lagrangiana scegliamo

$$
\stackrel{*}{\boldsymbol{\xi}} \circ \mathrm{s}(S)= \begin{cases}\mathbf{0} & \text {S} 0 \leq S \leq S_{0} \\ \mathbf{x}(S)-\mathbf{x}\left(S_{0}\right) & \text {S} S_{0} \leq S \leq S_{1} \\ \left.\mathbf{x}\left(S_{1}\right)-\mathbf{x}\left(S_{0}\right)\right) & \text {S} S_{1} \leq S \leq \ell_{\mathrm{R}}\end{cases}
$$

Anche questo campo è ammissibile. La sua derivata è non nulla soltanto nell’intervallo in cui il modulo tangente è negativo e risulta parallela a $$\mathbf{t}$$. Quindi $$\stackrel{*}{\omega}=0$$ ovunque e $$\stackrel{*}{\varepsilon}=1$$ nell’intervallo. La (5.48) è nuovamente violata.
Poiché in una configurazione di equilibrio lo sforzo normale è continuo a tratti e la deformazione estensionale è definita e continua a tratti, abbiamo dimostrato il risultato seguente.

> **Proposizione 5.16.** Una configurazione di equilibrio stabile di un filo elastico estensibile soggetto a forze conservative deve essere priva di tratti compressi e deve avere modulo tangente estensionale non negativo nei punti nei quali la deformazione è definita e continua:

$$
N(S) \geq 0, \quad \forall S \in \mathbb{C}_{R}, \quad \mathrm{~W}_{\mathrm{ex}}^{\prime \prime}(\varepsilon(S)) \geq 0, \quad \forall S \in \mathbb{C}_{R} \backslash \mathbb{P}_{R}
$$

dove $$\mathbb{P}_{\mathrm{R}}$$ è l’insieme dei punti nei quali $$\varepsilon$$ non è definita o non è continua.

**Dimostrazione.** Se $$N<0$$ su un intervallo, la rotazione rigida virtuale localizzata costruita sopra ha $$\stackrel{*}{\varepsilon}=0$$ e $$\stackrel{*}{\omega}=1$$ proprio su quell'intervallo, in contrasto con (5.48). Se invece $$\mathrm{W}_{\mathrm{ex}}''(\varepsilon)<0$$, la perturbazione longitudinale localizzata ha $$\stackrel{*}{\omega}=0$$ e deformazione virtuale non nulla soltanto nell'intervallo considerato, e contraddice ancora (5.48). La continuità a tratti permette di passare dalla negatività in un punto a quella in un piccolo intervallo. $$\square$$

Il risultato si estende ai fili inestensibili; in quel caso scompare naturalmente la condizione sul modulo tangente. La dimostrazione è più delicata perché occorre trattare il vincolo di inestensibilità.
Rispetto alla barra rettilinea, per il filo compare anche la condizione $$N\geq0$$. I campi virtuali usati nella dimostrazione possono avere velocità angolare discontinua, perché il filo non possiede rigidezza flessionale. La stessa costruzione non è ammissibile per un’asta flessibile: un salto della tangente renderebbe infinita l’energia elastica.
Il problema dell’elastica mostra precisamente l’effetto stabilizzante della rigidezza flessionale.

## 5.5.4 Stabilità delle configurazioni di equilibrio dell'elastica

Consideriamo il problema di instabilità di Eulero della Definizione 4.9, limitandoci a un’asta inestensibile incastrata e soggetta a un carico morto. Ogni configurazione è descritta dall’angolo della tangente $$s\mapsto\alpha(s)$$, con $$s\in(0,\ell_{\mathrm{R}})$$. La posizione si ricava per integrazione:

$$
\mathbf{x}(s)=\int_{0}^{s} \cos \alpha(\zeta) d \zeta \mathbf{e}_{1}+\int_{0}^{s} \sin \alpha(\zeta) d \zeta \mathbf{e}_{2}
$$

L’energia elastica coincide con l’energia flessionale:

$$
\mathcal{P}_{\mathrm{ela}}(\alpha)=\int_{0}^{\ell_{\mathrm{R}}} \frac{1}{2} \mathrm{El} \alpha^{\prime}(s)^{2} d s
$$

Il potenziale del carico morto $$-\mathcal{F}\mathbf{e}_{1}$$ è

$$
\mathcal{P}_{\text {ex}}(\alpha)=\mathcal{F} x_{1}\left(\ell_{\mathrm{R}}\right)=\int_{0}^{\ell_{\mathrm{R}}} \mathcal{F} \cos \alpha(s) d s
$$

L’energia potenziale totale è dunque il funzionale

$$
\mathcal{P}_{\mathrm{tot}}(\alpha)=\int_{0}^{\ell_{\mathrm{R}}}\left(\frac{1}{2} \mathrm{El}^{\prime}(S)^{2}+\mathcal{F} \cos \alpha(s)\right) d s
$$

Poiché $$\alpha$$ deve soddisfare il vincolo in $$s=0$$ e avere energia finita, lo spazio naturale delle configurazioni ammissibili è $$H^{1}(0,\ell_{\mathrm{R}})$$, formato dalle funzioni quadrato integrabili con derivata debole quadrato integrabile:

$$
\mathcal{C}_{\mathrm{ad}}=\left\{s \mapsto \alpha(s) \in H^{1}\left(0, \ell_{\mathrm{R}}\right): \alpha(0)=0\right\}
$$

Lo studio completo di questo spazio esula dal corso. Nei calcoli useremo funzioni continue e derivabili a tratti, ricordando però che risultati quali l’esistenza di un minimo richiedono il quadro funzionale $$H^{1}$$. L’insieme $$\mathcal{C}_{\mathrm{ad}}$$ è uno spazio vettoriale e coincide con lo spazio delle velocità angolari virtuali ammissibili.
Siamo nel problema standard del calcolo delle variazioni dell’Appendice B: l’integrando, o lagrangiana, non dipende esplicitamente da $$s$$, ma soltanto da $$\alpha(s)$$ e $$\alpha^{\prime}(s)$$:

$$
\mathcal{L}\left(\alpha, \alpha^{\prime}\right)=: \frac{1}{2} \mathrm{El}^{\prime} \alpha^{\prime 2}+\mathcal{F} \cos \alpha
$$

I punti stazionari soddisfano l’equazione di Eulero–Lagrange, il vincolo essenziale in $$s=0$$ e la condizione naturale in $$s=\ell_{\mathrm{R}}$$. Qui l’equazione di Eulero–Lagrange è

$$
0=\frac{d}{d s}\left(\frac{\partial \mathcal{L}}{\partial \alpha^{\prime}}\left(\alpha(s), \alpha^{\prime}(s)\right)\right)-\frac{\partial \mathcal{L}}{\partial \alpha}\left(\alpha(s), \alpha^{\prime}(s)\right)=\mathrm{El}^{\prime \prime}(s)+\mathcal{F} \sin \alpha(s)
$$

che coincide con l’equazione di equilibrio dei momenti. La condizione naturale all’estremo libero è

$$
0=\frac{\partial \mathcal{L}}{\partial \alpha^{\prime}}\left(\alpha\left(\ell_{\mathrm{R}}\right), \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)\right)=\mathrm{El}^{\prime} \alpha^{\prime}\left(\ell_{\mathrm{R}}\right)
$$

I punti stazionari dell’energia coincidono quindi con le soluzioni del problema ai limiti ridotto dell’elastica, dato in (4.15).
Nel capitolo 4 abbiamo risolto il problema usando un primo integrale. Ora ne riconosciamo l’origine: l’equazione è di Eulero–Lagrange e la lagrangiana non dipende esplicitamente da $$s$$. Il primo integrale $$\alpha^{\prime}\,\partial\mathcal{L}/\partial\alpha^{\prime}-\mathcal{L}$$ è infatti

$$
\operatorname{cte}=\alpha^{\prime}(s) \frac{\partial \mathcal{L}}{\partial \alpha^{\prime}}\left(\alpha(s), \alpha^{\prime}(s)\right)-\mathcal{L}\left(\alpha(s), \alpha^{\prime}(s)\right)=\frac{1}{2} \operatorname{El} \alpha^{\prime}(s)^{2}-\mathcal{F} \cos \alpha(s)
$$

in accordo con (4.20).
Studiamo ora la stabilità delle configurazioni di equilibrio combinando argomenti qualitativi e calcoli analitici o numerici.

1. **Esistenza di un minimo.** Il problema di minimizzare $$\mathcal{P}_{\mathrm{Tot}}$$ su $$\mathcal{C}_{\mathrm{ad}}$$ ammette almeno una soluzione. La dimostrazione richiede proprietà dello spazio $$H^{1}(0,\ell_{\mathrm{R}})$$ e viene qui assunta.
2. **Esistenza di una configurazione stabile.** Per ogni valore di $$\mathcal{F}$$ esiste almeno un minimizzatore globale dell’energia potenziale. Esso è stabile e, in quanto punto stazionario, è anche una configurazione di equilibrio.
3. **Stabilità della configurazione rettilinea per $$\mathcal{F}\leq\mathcal{F}_{0}$$.** Se l’asta è tesa, oppure compressa da una forza non superiore al primo carico critico, la configurazione $$\alpha=0$$ è l’unico minimizzatore dell’energia potenziale e quindi l’unica configurazione stabile.
4. **Instabilità della configurazione rettilinea per $$\mathcal{F}>\mathcal{F}_{0}$$.** Scegliamo come velocità angolare virtuale il primo modo di instabilità:

$$
\stackrel{*}{\omega}(s)=\sin \left(\frac{\pi s}{2 \ell_{R}}\right)
$$

L’ampiezza unitaria non ha rilievo. Poiché $$\stackrel{*}{\omega}(0)=0$$, il campo appartiene a $$\mathcal{C}_{\mathrm{ad}}$$. Per il movimento $$\alpha_h=h\stackrel{*}{\omega}$$ l’accelerazione virtuale è nulla; basta dunque mostrare che $$\mathcal{P}_{\mathrm{Tot.}}^{\prime\prime}(0)(\stackrel{*}{\omega})<0$$. La seconda variazione vale

$$
\mathcal{P}_{\mathrm{tot}}^{\prime \prime}(0)(\stackrel{*}{\omega})=\int_{0}^{\ell_{\mathrm{R}}}\left(\mathrm{EI} \stackrel{*}{\omega}^{\prime}(s)^{2}-\mathcal{F} \stackrel{*}{\omega}(s)^{2}\right) d s
$$

Un calcolo diretto dà

$$
\mathcal{P}_{\mathrm{tot}}^{\prime \prime}(0)(\stackrel{*}{\omega})=\left(\mathcal{F}_{0}-\mathcal{F}\right) \frac{\ell_{\mathrm{R}}}{2} \quad \text {Dove?} \quad \mathcal{F}_{0}=\frac{\pi^{2} \mathrm{EI}}{4 \ell_{\mathrm{R}}^{2}}.
$$

Pertanto la seconda variazione è negativa quando $$\mathcal{F}>\mathcal{F}_{0}$$: il primo modo di instabilità fornisce una perturbazione che prova l’instabilità della configurazione rettilinea.

5. **Stabilità del primo ramo biforcato.** Se $$\mathcal{F}_{0}<\mathcal{F}\leq\mathcal{F}_{1}$$, esistono tre configurazioni di equilibrio: quella rettilinea e le due configurazioni simmetriche $$\pm\alpha_{0}$$ del primo ramo. La configurazione rettilinea è instabile; per simmetria, $$\alpha_{0}$$ e $$-\alpha_{0}$$ hanno la stessa energia. Poiché esiste un minimo globale, entrambe minimizzano l’energia. Per carichi maggiori confrontiamo le energie di tutti i rami.

Sia $$\mathcal{F}\in(\mathcal{F}_{n},\mathcal{F}_{n+1}]$$, con $$n\geq0$$. Vi sono $$2n+3$$ configurazioni di equilibrio: quella rettilinea e le coppie simmetriche $$\pm\alpha_i$$, $$0\leq i\leq n$$, appartenenti ai diversi rami. Escludiamo la configurazione rettilinea, già instabile, e consideriamo le $$n+1$$ configurazioni $$\alpha_i$$. Come nella sezione 4.5.1, esse sono caratterizzate dall’angolo terminale $$\alpha_i(\ell_{\mathrm{R}})\in(0,\pi)$$, legato al carico dalla (4.21):

$$
\mathrm{K}\left(\alpha_{i}\left(\ell_{\mathrm{R}}\right)\right)=\frac{1}{2 i+1} \sqrt{\frac{\mathcal{F} \ell_{\mathrm{R}}^{2}}{\mathrm{EI}}} \quad \text {Dove?} \quad \mathrm{K}(\alpha)=\int_{0}^{\pi / 2} \frac{d \theta}{\sqrt{1-\sin ^{2}\left(\frac{\alpha}{2}\right) \sin ^{2} \theta}}. \tag{5.49}
$$

Poiché $$\mathrm{K}(\alpha)$$ è strettamente crescente in $$(0,\pi)$$, gli angoli terminali sono ordinati:

$$
\alpha_{0}\left(\ell_{\mathrm{R}}\right)>\cdots>\alpha_{i}\left(\ell_{\mathrm{R}}\right)>\cdots>\alpha_{n}\left(\ell_{\mathrm{R}}\right) \geq 0 \tag{5.50}
$$

Questa proprietà corrisponde alla gerarchia dei rami nel piano $$(\mathcal{F},\alpha(\ell_{\mathrm{R}}))$$, mostrata a sinistra nella Figura 5.4.
Per calcolare $$\mathcal{P}_{\mathrm{Tot.}}(\alpha_i)$$ usiamo il primo integrale soddisfatto da $$\alpha_i$$:

$$
\text {Lui} \alpha_{i}^{\prime}(s)^{2}=4 \mathcal{F}\left(\sin ^{2}\left(\frac{\alpha_{i}\left(\ell_{\mathrm{R}}\right)}{2}\right)-\sin ^{2}\left(\frac{\alpha_{i}(s)}{2}\right)\right), \quad s \in\left(0, \ell_{\mathrm{R}}\right). \tag{5.51}
$$

Esso permette di riscrivere l’energia nella forma

$$
\begin{aligned}
\mathcal{P}_{\mathrm{tot}}\left(\alpha_{i}\right) & =\int_{0}^{\ell_{\mathrm{R}}}\left(\frac{1}{2} \operatorname{El}_{i}^{\prime}(s)^{2}+\mathcal{F} \cos \alpha_{i}(s)\right) d s \\
& =\mathcal{F} \ell_{\mathrm{R}} \cos \alpha_{i}\left(\ell_{\mathrm{R}}\right)+4 \mathcal{F} \int_{0}^{\ell_{\mathrm{R}}}\left(\sin ^{2}\left(\frac{\alpha_{i}\left(\ell_{\mathrm{R}}\right)}{2}\right)-\sin ^{2}\left(\frac{\alpha_{i}(s)}{2}\right) d s\right.
\end{aligned}
$$

La traiettoria $$(\alpha_i,\alpha_i^{\prime})$$ percorre $$2i+1$$ quarti di giro nel piano delle fasi. Per simmetria, ciascun quarto fornisce lo stesso contributo. Cambiando variabile da $$s$$ ad $$\alpha_i$$ mediante (5.51), otteniamo

$$
\mathcal{P}_{\mathrm{tot}}\left(\alpha_{i}\right)=\mathcal{F} \ell_{\mathrm{R}} \cos \alpha_{i}\left(\ell_{\mathrm{R}}\right)+2 \mathcal{F}(2 i+1) \sqrt{\frac{\mathrm{EI}}{\mathcal{F}}} \int_{0}^{\alpha_{i}\left(\ell_{\mathrm{R}}\right)} \sqrt{\sin ^{2}\left(\frac{\alpha_{i}\left(\ell_{\mathrm{R}}\right)}{2}\right)-\sin ^{2}\left(\frac{\alpha}{2}\right)} d \alpha.
$$

Ponendo $$\sin(\alpha/2)=\sin(\alpha_i(\ell_{\mathrm{R}})/2)\sin\theta$$ e usando (5.49), segue

$$
\mathcal{P}_{\mathrm{tot}}\left(\alpha_{i}\right)=\varphi\left(\alpha_{i}\left(\ell_{\mathrm{R}}\right)\right) \mathcal{F} \ell_{\mathrm{R}} \quad \text {— sì,} \quad \varphi(\alpha):=-3+2 \sin ^{2}\left(\frac{\alpha}{2}\right)+\frac{4 \mathrm{~J}(\alpha)}{\mathrm{K}(\alpha)},
$$

dove $$\mathrm{J}(\alpha)$$ è l’integrale ellittico di seconda specie

$$
\mathrm{J}(\alpha):=\int_{0}^{\pi / 2} \sqrt{1-\sin ^{2}\left(\frac{\alpha}{2}\right) \sin ^{2} \theta} d \theta
$$

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-249.jpg)


*Figura 5.4 — A sinistra: configurazioni di equilibrio per $$\mathcal{F}>\mathcal{F}_{0}$$; nell’esempio $$\mathcal{F}=36\mathcal{F}_{0}$$ e vi sono sette configurazioni. A destra: grafico di $$\alpha\mapsto\varphi(\alpha)$$ e valori dell’energia potenziale delle sette configurazioni.*

La funzione $$\varphi$$, mostrata a destra nella Figura 5.4, decresce da $$1$$ a $$-1$$ quando $$\alpha$$ cresce da $$0$$ a $$\pi$$. Usando (5.50) possiamo quindi ordinare le energie:

$$
\mathcal{P}_{\mathrm{tot}}\left(\alpha_{0}\right)<\cdots<\mathcal{P}_{\mathrm{tot}}\left(\alpha_{i}\right)<\cdots \mathcal{P}_{\mathrm{tot}}\left(\alpha_{n}\right) \leq \mathcal{P}_{\mathrm{tot}}(0)=\mathcal{F} \ell_{R}
$$

Ne segue che $$\pm\alpha_{0}$$ minimizzano l’energia potenziale su $$\mathcal{C}_{\mathrm{ad}}$$.

> **Proposizione 5.17 (Stabilità nell’instabilità di Eulero).** Se $$\mathcal{F}\leq\mathcal{F}_{0}$$, la configurazione rettilinea $$\alpha=0$$ è l’unico equilibrio, minimizza l’energia potenziale ed è stabile. Se $$\mathcal{F}>\mathcal{F}_{0}$$, la configurazione rettilinea è instabile e le due configurazioni $$\pm\alpha_{0}$$ del primo ramo biforcato minimizzano l’energia potenziale e sono stabili.

**Dimostrazione.** Per $$\mathcal{F}\leq\mathcal{F}_0$$, la disuguaglianza di Wirtinger applicata all'energia mostra che $$\alpha=0$$ ne è il minimo e l'analisi del problema ai limiti mostra che è l'unico equilibrio. Per $$\mathcal{F}>\mathcal{F}_0$$, la seconda variazione in $$\alpha=0$$ è negativa nella direzione del primo modo, quindi la configurazione rettilinea è instabile. Il calcolo (5.51) e l'ordinamento successivo delle energie mostrano che $$\mathcal{P}_{\mathrm{Tot.}}(\alpha_0)$$ è minore dell'energia di ogni altro equilibrio; per simmetria lo stesso vale per $$-\alpha_0$$. Essi sono pertanto minimi e configurazioni stabili. $$\square$$

6. **Altri rami.** Il confronto precedente non determina da solo la stabilità delle configurazioni $$\pm\alpha_i$$ con $$i>0$$. Dal punto di vista sperimentale, aumentando progressivamente il carico, l’asta resta rettilinea fino a $$\mathcal{F}_{0}$$ e poi segue il primo ramo biforcato, mantenendosi in una configurazione di energia minima.

---

[← 5.4 Proprietà energetiche degli stati di equilibrio dei sistemi conservativi](5-4-proprieta-energetiche-degli-stati-di-equilibrio-dei-sistemi-conservativi.md) · [Indice](../README.md) · [6.1 Cinematica dei mezzi curvilinei →](../capitolo-6/6-1-cinematica-dei-mezzi-curvilinei.md)

