---
title: "5.1 Movimenti virtuali"
versione: 2
stato: revisione editoriale completa
---

# 5.1 Movimenti virtuali

[Convenzioni di notazione](../concordanza-notazione.md)

[← 4.6 Caso dei piccoli spostamenti](../capitolo-4/4-6-caso-dei-piccoli-spostamenti.md) · [Indice](../README.md) · [5.2 Il principio delle potenze virtuali →](5-2-il-principio-delle-potenze-virtuali.md)

---

## Orientamento

La sezione introduce i movimenti virtuali e le velocità virtuali associate.

> **Nota editoriale sulle formule.** Le formule sono conservate dalla fonte digitale; eventuali etichette testuali anomale non sono ricostruite per congettura.

Il primo obiettivo del capitolo è caratterizzare gli sforzi interni all’equilibrio mediante una formulazione equivalente alle equazioni locali. La nuova caratterizzazione usa i movimenti virtuali e la potenza delle forze interne ed esterne. Non richiede ipotesi sulla legge costitutiva del mezzo curvilineo né sull’origine delle forze esterne. Poiché coinvolge un insieme di movimenti virtuali, prende il nome di principio delle potenze virtuali, abbreviato PPV.
Il secondo obiettivo è ricavare proprietà energetiche degli stati di equilibrio. A questo scopo introduciamo nel PPV le informazioni proprie del problema ai limiti: legge costitutiva, natura dei carichi e condizioni di vincolo. Quando il sistema è conservativo, tali informazioni permettono di definire l’energia potenziale e di formulare un criterio di stabilità per selezionare gli stati di equilibrio.
L’approccio variazionale fornisce così un quadro matematico e fisico generale per formulare e studiare i problemi statici. Su di esso si fondano anche metodi di discretizzazione quali il metodo degli elementi finiti.
Lagrange sviluppò con Eulero il calcolo delle variazioni e ne fece uno strumento della meccanica analitica. Molte nozioni impiegate nel seguito portano il suo nome, fra cui le equazioni di Eulero--Lagrange e i moltiplicatori di Lagrange.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-199%281%29.jpg)

*Ritratto di Joseph Louis Lagrange (1736-1813)*

Introduciamo ora i movimenti virtuali del mezzo curvilineo. Il formalismo coincide con quello impiegato nel capitolo 1 per i moti effettivi, ma qui serve a enunciare il principio delle potenze virtuali e a studiare le proprietà energetiche dell’equilibrio.
Fissiamo una configurazione $$s\mapsto\mathbf{x}(s)$$, parametrizzata mediante la sua ascissa curvilinea, e consideriamo piccoli movimenti virtuali attorno ad essa. La configurazione di partenza può essere una configurazione di equilibrio, una configurazione occupata durante un moto effettivo oppure una configurazione puramente virtuale. Il parametro $$s$$ svolge qui il ruolo che il parametro materiale $$S$$ aveva nella descrizione lagrangiana; si parla talvolta di descrizione lagrangiana aggiornata.
Descriviamo il movimento virtuale mediante un parametro reale $$h$$. Le configurazioni virtuali formano una famiglia di curve piane

$$
(h, s) \mapsto \mathbf{x}_{h}(s) \quad \text {(movimenti virtuali)}
$$

dove $$h$$ varia in un intervallo contenente lo zero. Richiediamo le proprietà seguenti.

![Figura](../attachments/2025_11_11_f95fc5c925293eacb360g-199.jpg)

1. Il movimento virtuale passa per la configurazione di riferimento quando $$h=0$$: $$\mathbf{x}_{h=0}(s)=\mathbf{x}(s)$$.
2. La dipendenza da $$h$$ è regolare quanto richiesto dal contesto. In particolare, la derivata rispetto a $$h$$ in $$h=0$$ definisce il campo di velocità virtuale:

$$
\stackrel{*}{\mathbf{x}}(s)=\left.\frac{d \mathbf{x}_{h}}{d h}(s)\right|_{h=0} \quad(\text {Velocità virtuale di movimento})
$$

3. Il campo $$s\mapsto\stackrel{*}{\mathbf{x}}(s)$$ è regolare a tratti. La regolarità necessaria sarà precisata di volta in volta.

Durante il movimento virtuale, le grandezze geometriche e cinematiche dipendono da $$h$$.
Per ogni $$h$$ definiamo i versori tangente e normale $$\mathbf{t}_{h}$$ e $$\mathbf{n}_{h}$$, l’angolo della tangente $$\alpha_{h}$$, l’ascissa curvilinea $$s_{h}$$ e la curvatura $$\mathrm{C}_{h}$$. Le formule della sezione 1.3.1 forniscono le espressioni raccolte nella Tabella 5.1.
| | | |
| --- | --- | --- |
| Grandezza | Simbolo | Relazione |
| Versore tangente virtuale | $$\mathbf{t}_{h}$$ | $$\mathbf{t}_{h}=\frac{\mathbf{x}_{h}^{\prime}}{\|\mathbf{x}_{h}^{\prime}\|}$$ |
| Versore normale virtuale | $$\mathbf{n}_{h}$$ | $$\mathbf{n}_{h}=\mathbf{e}_{3}\wedge\mathbf{t}_{h}$$ |
| Angolo della tangente virtuale | $$\alpha_{h}$$ | $$\cos\alpha_{h}=\mathbf{t}_{h}\cdot\mathbf{e}_{1},\quad\sin\alpha_{h}=\mathbf{t}_{h}\cdot\mathbf{e}_{2}$$ |
| Ascissa curvilinea virtuale | $$s_{h}$$ | $$s_{h}^{\prime}=\|\mathbf{x}_{h}^{\prime}\|$$ |
| Curvatura virtuale | $$\mathrm{C}_{h}$$ | $$\alpha_{h}^{\prime}/s_{h}^{\prime}$$ |

*Tabella 5.1 — Grandezze geometriche associate alla configurazione virtuale $$s\mapsto\mathbf{x}_{h}(s)$$; l’apice indica la derivata rispetto a $$s$$.*

Usando $$s\mapsto\mathbf{x}(s)$$ come configurazione di riferimento e $$s\mapsto\mathbf{x}_{h}(s)$$ come configurazione deformata, definiamo lo spostamento virtuale $$\boldsymbol{\xi}_{h}$$, le sue componenti tangenziale $$u_{h}$$ e normale $$w_{h}$$, la rotazione virtuale $$\omega_{h}$$ e le deformazioni virtuali estensionale $$\varepsilon_{h}$$ e flessionale $$\kappa_{h}$$. Le relazioni della sezione 1.3 si adattano come nella Tabella 5.2.

> **Osservazione.** Spostamenti, rotazioni e deformazioni sono qui misurati rispetto alla configurazione $$s\mapsto\mathbf{x}(s)$$. Nella sezione 5.4 li misureremo rispetto alla configurazione di riferimento $$S\mapsto\mathbf{x}_{\mathrm{R}}(S)$$.

| | | |
| --- | --- | --- |
| Grandezza | Simbolo | Relazione |
| Spostamento virtuale | $$\boldsymbol{\xi}_{h}$$ | $$\boldsymbol{\xi}_{h}=\mathbf{x}_{h}-\mathbf{x}$$ |
| Componente tangenziale dello spostamento virtuale | $$u_{h}$$ | $$u_{h}=\boldsymbol{\xi}_{h}\cdot\mathbf{t}$$ |
| Componente normale dello spostamento virtuale | $$w_{h}$$ | $$w_{h}=\boldsymbol{\xi}_{h}\cdot\mathbf{n}$$ |
| Rotazione virtuale | $$\omega_{h}$$ | $$\cos\omega_{h}=\mathbf{t}_{h}\cdot\mathbf{t},\quad\sin\omega_{h}=\mathbf{t}_{h}\cdot\mathbf{n}$$ |
| Deformazione estensionale virtuale | $$\varepsilon_{h}$$ | $$\varepsilon_{h}=s_{h}^{\prime}-1$$ |
| Deformazione flessionale virtuale | $$\kappa_{h}$$ | $$\kappa_{h}=\omega_{h}^{\prime}$$ |

*Tabella 5.2 — Spostamenti e deformazioni nel passaggio dalla configurazione di riferimento $$s\mapsto\mathbf{x}(s)$$ alla configurazione virtuale $$s\mapsto\mathbf{x}_{h}(s)$$.*

Consideriamo ora le derivate rispetto a $$h$$ in $$h=0$$. Indichiamo la velocità virtuale associata a una grandezza $$\mathrm{G}_{h}$$ con un asterisco:

$$
\stackrel{*}{\mathrm{G}}:=\left.\frac{d \mathrm{G}_{h}}{d h}\right|_{h=0} \quad \text {velocità di virtuale} \mathrm{G}
$$

| | | |
| --- | --- | --- |
| Grandezza | Simbolo | Relazione |
| Velocità virtuale | $$\stackrel{*}{\boldsymbol{\xi}}$$ | $$\stackrel{*}{\boldsymbol{\xi}}=\stackrel{*}{\mathbf{x}}$$ |
| Componente tangenziale della velocità virtuale | $$\stackrel{*}{u}$$ | $$\stackrel{*}{u}=\stackrel{*}{\boldsymbol{\xi}}\cdot\mathbf{t}$$ |
| Componente normale della velocità virtuale | $$\stackrel{*}{w}$$ | $$\stackrel{*}{w}=\stackrel{*}{\boldsymbol{\xi}}\cdot\mathbf{n}$$ |
| Velocità angolare virtuale | $$\stackrel{*}{\omega}$$ | $$\stackrel{*}{\omega}=\frac{d\stackrel{*}{\boldsymbol{\xi}}}{ds}\cdot\mathbf{n}$$ |
| Velocità di deformazione estensionale virtuale | $$\stackrel{*}{\varepsilon}$$ | $$\stackrel{*}{\varepsilon}=\frac{d\stackrel{*}{s}}{ds}=\frac{d\stackrel{*}{\boldsymbol{\xi}}}{ds}\cdot\mathbf{t}$$ |
| Velocità di deformazione flessionale virtuale | $$\stackrel{*}{\kappa}$$ | $$\stackrel{*}{\kappa}=\frac{d}{ds}\left(\frac{d\stackrel{*}{\boldsymbol{\xi}}}{ds}\cdot\mathbf{n}\right)$$ |

*Tabella 5.3 — Velocità virtuali delle principali grandezze geometriche e cinematiche.*

Le relazioni della tabella seguono dalle definizioni. Nel calcolo useremo la proprietà seguente.

> **Esercizio 5.1.** Mostrare che la derivazione rispetto al parametro virtuale commuta con la derivazione rispetto a $$s$$, ossia

$$
(\stackrel{*}{\mathrm{G}})^{\prime}=\left(\stackrel{*}{\mathrm{G}^{\prime}}\right)
$$

- **Velocità virtuale.** Da $$\mathbf{x}_{h}=\mathbf{x}+\boldsymbol{\xi}_{h}$$, derivando rispetto a $$h$$ in $$h=0$$, otteniamo $$\stackrel{*}{\boldsymbol{\xi}}=\stackrel{*}{\mathbf{x}}$$.
- **Componenti tangenziale e normale.** Da $$\boldsymbol{\xi}_{h}=u_{h}\mathbf{t}+w_{h}\mathbf{n}$$ segue $$\stackrel{*}{\boldsymbol{\xi}}=\stackrel{*}{u}\mathbf{t}+\stackrel{*}{w}\mathbf{n}$$. Proiettando sulla base locale $$(\mathbf{t},\mathbf{n})$$ otteniamo le due componenti.
- **Velocità di deformazione estensionale.** Da $$1+\varepsilon_{h}=s_{h}^{\prime}=\|\mathbf{x}_{h}^{\prime}\|$$, derivando rispetto a $$h$$ in $$h=0$$, ricaviamo $$\stackrel{*}{\varepsilon}=(\stackrel{*}{s})^{\prime}=(\stackrel{*}{\boldsymbol{\xi}})^{\prime}\cdot\mathbf{t}$$, poiché $$\mathbf{x}^{\prime}=\mathbf{t}$$ e $$\|\mathbf{x}^{\prime}\|=1$$.
- **Velocità angolare virtuale.** Da $$\sin\omega_{h}=\mathbf{n}\cdot\mathbf{t}_{h}=\mathbf{n}\cdot\mathbf{x}_{h}^{\prime}/s_{h}^{\prime}$$ otteniamo $$\stackrel{*}{\omega}=\mathbf{n}\cdot(\stackrel{*}{\boldsymbol{\xi}})^{\prime}$$, usando $$\omega_{0}=0$$ e $$\mathbf{x}_{0}^{\prime}=\mathbf{t}$$.
- **Velocità di deformazione flessionale.** Basta derivare $$\kappa_{h}=\omega_{h}^{\prime}$$ rispetto a $$h$$ in $$h=0$$.

> **Esercizio 5.2.** Stabilire le relazioni seguenti tra velocità di deformazione e velocità di spostamento virtuali, quindi confrontarle con le relazioni linearizzate fra deformazioni e spostamenti ottenute nella Proposizione 1.3:

$$
\stackrel{*}{\varepsilon}=\frac{d \stackrel{*}{u}}{d s}-\mathrm{C} \stackrel{*}{w}, \quad \stackrel{*}{\omega}=\frac{d \stackrel{*}{w}}{d s}+\mathrm{C} \stackrel{*}{u}, \quad \stackrel{*}{\kappa}=\frac{d}{d s}\left(\frac{d \stackrel{*}{w}}{d s}+\mathrm{C} \stackrel{*}{u}\right). \tag{5.1}
$$

---

[← 4.6 Caso dei piccoli spostamenti](../capitolo-4/4-6-caso-dei-piccoli-spostamenti.md) · [Indice](../README.md) · [5.2 Il principio delle potenze virtuali →](5-2-il-principio-delle-potenze-virtuali.md)

