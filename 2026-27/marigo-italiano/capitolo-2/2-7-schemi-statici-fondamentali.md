---
title: "2.7 Schemi statici fondamentali"
versione: 1
stato: revisione editoriale
---

# 2.7 Schemi statici fondamentali

[Convenzioni di notazione](../concordanza-notazione.md)

[← 2.6 Equazioni locali di equilibrio](2-6-equazioni-locali-di-equilibrio.md) · [Indice](../README.md) · [3.1 Introduzione →](../capitolo-3/3-1-introduzione.md)

---

## Orientamento

La sezione applica a quattro travi rettilinee i procedimenti generali dei §§2.4 e 2.6: determinazione delle azioni mediante il metodo delle sezioni e integrazione delle equazioni locali, con verifica di bordi e salti.

**Contenuti**

- 2.7.1 Mensola con forza verticale al capo libero
- 2.7.2 Trave appoggiata con carico uniforme e forza concentrata
- 2.7.3 Trave appoggiata con coppia concentrata
- 2.7.4 Trave con sbalzo e carico al capo libero

Si assume una trave rettilinea orizzontale nella configurazione assegnata $$s\mapsto\mathbf x(s)$$, con $$s\in[0,\ell]$$, $$\mathbf t=\mathbf e_1$$ orientato da sinistra a destra e $$\mathbf n=\mathbf e_2$$ verso l'alto. Per la densità di forza $$\mathbf f(s)$$ poniamo $$f_1(s)=\mathbf f(s)\cdot\mathbf e_1$$ e $$f_2(s)=\mathbf f(s)\cdot\mathbf e_2$$. Il carico esterno comprende le reazioni concentrate agli estremi $$\mathcal F_0$$ e $$\mathcal F_{\ell}$$, la forza concentrata $$\mathcal F_a$$ applicata in un punto interno della trave quando presente e il momento concentrato $$\mathcal M_b$$ nella variante corrispondente. Queste azioni esterne sono distinte dalle azioni interne dirette, descritte da $$\mathbf R(s)=N(s)\mathbf e_1+T(s)\mathbf e_2$$ e dal momento flettente $$M(s)$$. Secondo la convenzione di Marigo, $$\mathbf R(s)$$ e $$M(s)$$ sono esercitati dalla parte che segue $$s$$ sulla parte che precede $$s$$; nei tagli considerati sotto si isola la parte sinistra. Nei casi con carico uniforme la densità è $$\mathbf f(s)=-q\mathbf e_2$$. I momenti esterni antiorari sono positivi. Si assumono vincoli ideali e le reazioni sono determinate dalle equazioni di equilibrio globale: tutti e quattro gli schemi, incluso lo sbalzo con vincoli bilaterali, sono isostatici nel modello adottato.

Nei quattro schemi non agisce alcuna coppia distribuita, quindi $$m(s)=0$$. Fuori dai punti di azione concentrata le equazioni locali di §2.6 diventano $$N'=-f_1$$, $$T'=-f_2$$ e $$M'+T=0$$. In un punto $$s=c$$, i salti sono $$[[\mathbf R]]=-\mathcal F_c$$ e $$[[M]]=-\mathcal M_c$$. I valori nei punti sono intesi con la convenzione di continuità a sinistra. Il §2.4 fornisce le equazioni integrali del metodo delle sezioni; qui i due metodi sono applicati allo stesso schema e confrontati.

## 2.7.1 Mensola con forza verticale al capo libero

Sia l'incastro in $$A=0$$ e il capo libero in $$\ell$$. Sul capo agisce la forza concentrata $$\mathcal F_{\ell}=-P\mathbf e_2$$, con $$P>0$$. Dall'equilibrio globale, scrivendo $$\mathcal F_0=A_x\mathbf e_1+A_y\mathbf e_2$$ e $$\mathcal M_0=C_A$$ per le reazioni:

$$
A_x=0,\qquad A_y-P=0,\qquad C_A-P\ell=0,
$$

quindi $$A_y=P$$ e $$C_A=P\ell$$. Il momento è scritto positivo antiorario.

*Metodo delle sezioni.* Isoliamo il tratto $$[0,s]$$, con $$0<s<\ell$$. Sul tratto agiscono la reazione $$P\mathbf e_2$$ in $$0$$ e l'azione diretta $$(N,T,M)$$ sulla sezione in $$s$$. Le equazioni di equilibrio sono

$$
N=0,\qquad P+T=0,\qquad P\ell-Ps+M=0.
$$

Dunque $$N(s)=0$$, $$T(s)=-P$$, $$M(s)=-P(\ell-s)$$. Il termine $$-Ps$$ è il momento della reazione rispetto alla sezione; il segno negativo del momento flettente è coerente con la flessione a mensola.

*Equazioni locali.* Sul tratto aperto $$(0,\ell)$$, $$f_1=f_2=0$$, dunque $$N'=T'=0$$ e $$M'=-T$$. Al bordo libero, il bilancio della parte adiacente al capo richiede $$N(\ell^-)=0$$, $$T(\ell^-)=-P$$, $$M(\ell^-)=0$$. Integrando da $$\ell$$ verso sinistra,

$$
N(s)=0,\qquad T(s)=-P,\qquad M(s)=-\int_\ell^s T(\xi)\,d\xi=-P(\ell-s).
$$

Al bordo dell'incastro le azioni interne sono $$T(0^+)=-P$$ e $$M(0^+)=-P\ell$$; bilanciano rispettivamente la reazione verticale e la coppia dell'incastro sul tratto isolato. Non vi sono discontinuità interne. Entrambi i procedimenti danno gli stessi diagrammi: $$T$$ costante negativo e $$M$$ lineare, da $$-P\ell$$ in $$0$$ a zero in $$\ell$$.

![Mensola: schema dei carichi e diagrammi di N, T e M](../attachments/2-7-mensola-diagrammi.svg)

### Variante: forza terminale obliqua

Per rendere esplicita anche l'azione assiale, sostituiamo la forza terminale con $$\mathcal F_\ell=-Q\mathbf e_1-P\mathbf e_2$$, dove $$Q,P>0$$. Le reazioni globali sono $$A_x=Q$$, $$A_y=P$$, $$C_A=P\ell$$. Sul tratto sinistro tagliato in $$s$$, l'equilibrio dà

$$
A_x+N=0,\qquad A_y+T=0,\qquad C_A-A_ys+M=0,
$$

quindi $$N=-Q$$, $$T=-P$$, $$M=-P(\ell-s)$$. Verifichiamo anche per integrazione locale. Poiché $$f_1=f_2=0$$ e $$m=0$$, valgono $$N'=0$$, $$T'=0$$ e $$M'=-T$$. Con i dati terminali $$N(\ell^-)=-Q$$, $$T(\ell^-)=-P$$ e $$M(\ell^-)=0$$, integriamo da $$\ell$$:

$$
N(s)=N(\ell^-)-\int_{\ell}^{s}0\,d\xi=-Q,\qquad T(s)=T(\ell^-)-\int_{\ell}^{s}0\,d\xi=-P,
$$

$$
M(s)=M(\ell^-)-\int_{\ell}^{s}T(\xi)\,d\xi=-\int_{\ell}^{s}(-P)\,d\xi=-P(\ell-s).
$$

I diagrammi sono: normale costante $$-Q$$, taglio costante $$-P$$, momento lineare da $$-P\ell$$ a zero. Al bordo d'incastro, i valori e le reazioni verificano nuovamente i bilanci. La figura seguente mostra separatamente i diagrammi della variante obliqua.

![Mensola con forza obliqua al capo libero: diagrammi di N, T e M](../attachments/2-7-mensola-obliqua-diagrammi.svg)


## 2.7.2 Trave appoggiata con carico uniforme e forza concentrata

Una cerniera in $$A=0$$ e un carrello in $$B=\ell$$ sostengono la trave. Agiscono la densità di forza $$\mathbf f(s)=-q\mathbf e_2$$, con $$q>0$$, e la forza concentrata $$\mathcal F_a=-P\mathbf e_2$$ in $$s=a$$, con $$0<a<\ell$$. Le azioni di reazione sono $$\mathcal F_0=A_y\mathbf e_2$$ e $$\mathcal F_{\ell}=B_y\mathbf e_2$$; le reazioni orizzontali sono nulle. Equilibrio globale:

$$
A_y+B_y=q\ell+P,\qquad B_y\ell-\frac{q\ell^2}{2}-Pa=0,
$$

perciò

$$
B_y=\frac{q\ell}{2}+\frac{Pa}{\ell},\qquad A_y=\frac{q\ell}{2}+P\left(1-\frac a\ell\right).
$$

*Metodo delle sezioni.* Tagliamo prima di $$a$$. Per $$0<s<a$$, dall'equilibrio del tratto sinistro,

$$
N=0,\qquad A_y-qs+T=0,\qquad -A_ys+\frac{qs^2}{2}+M=0,
$$

quindi $$T=-A_y+qs$$ e $$M=A_ys-qs^2/2$$. Per $$a<s<\ell$$ il carico concentrato entra nell'equilibrio:

$$
N=0,\qquad A_y-qs-P+T=0,\qquad -A_ys+\frac{qs^2}{2}+P(s-a)+M=0,
$$

quindi $$T=-A_y+qs+P$$ e $$M=A_ys-qs^2/2-P(s-a)$$.

*Equazioni locali.* Fuori da $$a$$, $$f_2=-q$$, quindi $$T'=q$$ e $$M'=-T$$. Al punto $$a$$, la forza applicata è $$-P\mathbf e_2$$: $$[[T]]=-(-P)=P$$, mentre $$[[M]]=0$$. Le condizioni ai semplici appoggi sono $$M(0^+)=0$$ e $$M(\ell^-)=0$$; al bordo sinistro la relazione tra azione interna e reazione dà $$T(0^+)=-A_y$$. Integrando il tratto $$0<s<a$$:

$$
T(s)=-A_y+qs,\qquad M(s)=A_ys-\frac{qs^2}{2}.
$$

Il salto dà $$T(a^+)=T(a^-)+P=-A_y+qa+P$$ e la continuità dà $$M(a^+)=M(a^-)=A_ya-\frac{qa^2}{2}$$. Per $$a<s<\ell$$ integriamo da $$a$$:

$$
T(s)=T(a^+)+\int_a^s q\,d\xi=-A_y+qa+P+q(s-a)=-A_y+qs+P,
$$

$$
M(s)=M(a^+)-\int_a^s T(\xi)\,d\xi=A_ya-\frac{qa^2}{2}-\int_a^s(-A_y+q\xi+P)\,d\xi=A_ys-\frac{qs^2}{2}-P(s-a),\qquad a<s<\ell.
$$

I due tratti hanno $$N=0$$. La continuità del momento in $$a$$ è verificata sostituendo $$s=a$$ nelle due espressioni; il taglio salta di $$P$$. La formula delle reazioni implica $$M(\ell^-)=0$$ e $$T(\ell^-)=B_y$$, dunque il bordo destro è equilibrato. I due procedimenti coincidono.

![Trave appoggiata: carichi e diagrammi di N, T e M](../attachments/2-7-appoggi-diagrammi.svg)

## 2.7.3 Trave appoggiata con coppia concentrata

Manteniamo la configurazione precedente e aggiungiamo in $$s=b$$, con $$b\ne a$$ e $$0<b<\ell$$, il momento concentrato $$\mathcal M_b=C$$, con $$C>0$$ antiorario. La risultante delle forze non cambia. Per rappresentare i due appoggi semplici con reazioni verso l'alto, assumiamo $$0<C\leq q\ell^2/2+Pa$$: così $$A_y>0$$ e $$B_y\geq0$$. Per valori maggiori di $$C$$ le stesse formule di equilibrio restano valide, ma $$B_y<0$$ richiede un vincolo bilaterale in $$B$$; la figura mostra il caso con reazioni ammissibili per appoggi unilaterali. L'equilibrio dei momenti globali diventa

$$
B_y\ell-\frac{q\ell^2}{2}-Pa+C=0,
$$

perciò

$$
B_y=\frac{q\ell}{2}+\frac{Pa-C}{\ell},\qquad A_y=\frac{q\ell}{2}+P\left(1-\frac a\ell\right)+\frac C\ell.
$$

Definiamo $$H_c(s)=0$$ per $$s<c$$ e $$H_c(s)=1$$ per $$s>c$$; i valori esatti nei punti concentrati sono le tracce sinistre. Per ogni tratto aperto che non contiene $$a$$ o $$b$$, i risultati sono

$$
N=0,\qquad A_y-qs-PH_a(s)+T=0,\qquad -A_ys+\frac{qs^2}{2}+P(s-a)H_a(s)+C H_b(s)+M=0.
$$

Risolvendo le equazioni della sezione si ottengono le funzioni complete su tutti i tratti:

$$
N(s)=0,\qquad T(s)=-A_y+qs+PH_a(s),\qquad M(s)=A_ys-\frac{qs^2}{2}-P(s-a)H_a(s)-CH_b(s).
$$

*Metodo delle sezioni.* Le formule seguono dal bilancio della parte sinistra: oltre $$a$$ il momento della forza $$-P\mathbf e_2$$ rispetto alla sezione contribuisce $$P(s-a)$$ al momento esterno; oltre $$b$$ la coppia esterna contribuisce $$+C$$. Il momento interno è l'opposto del momento esterno risultante, da cui i termini $$-P(s-a)$$ e $$-C$$. In equilibrio verticale la forza concentrata cambia il taglio di $$+P$$; la coppia non modifica il bilancio delle forze.

*Equazioni locali.* Tra i punti di carico concentrato $$T'=q$$ e $$M'=-T$$. In $$a$$, $$[[T]]=P$$ e $$[[M]]=0$$; in $$b$$, $$[[T]]=0$$ e $$[[M]]=-C$$. Integrando il taglio da $$0$$ e imponendo il salto in $$a$$,

$$
T(s)=T(0^+)+\int_0^s q\,d\xi+PH_a(s)=-A_y+qs+PH_a(s).
$$

Per il momento usiamo $$M(0^+)=0$$, integriamo $$M'=-T$$ a tratti e imponiamo il salto in $$b$$:

$$
\begin{aligned}
M(s)&=-\int_0^s\bigl(-A_y+q\xi+PH_a(\xi)\bigr)\,d\xi-CH_b(s)\\
&=A_ys-\frac{qs^2}{2}-P\int_0^s H_a(\xi)\,d\xi-CH_b(s)\\
&=A_ys-\frac{qs^2}{2}-P(s-a)H_a(s)-CH_b(s).
\end{aligned}
$$

Questi passaggi danno le stesse funzioni ricavate con il metodo delle sezioni.

Per il controllo al bordo destro si usa l'equilibrio globale: $$T(\ell^-)=B_y$$ e $$M(\ell^-)=0$$. Il primo segue da $$A_y+B_y=q\ell+P$$; il secondo da $$B_y\ell=q\ell^2/2+Pa-C$$. Ai due appoggi il momento è nullo. Si assume esplicitamente $$a\ne b$$; le tracce nei due punti seguono la convenzione di continuità a sinistra.

![Trave appoggiata con coppia: carichi e diagrammi di N, T e M](../attachments/2-7-coppia-diagrammi.svg)

## 2.7.4 Trave con sbalzo e carico al capo libero

La trave occupa $$[0,\ell]$$; i supporti semplici sono in $$A=0$$ e $$B=a$$, con $$0<a<\ell$$, e il tratto $$(a,\ell]$$ è lo sbalzo. Le azioni concentrate sono $$\mathcal F_0=A_y\mathbf e_2$$, $$\mathcal F_a=B_y\mathbf e_2$$ e $$\mathcal F_{\ell}=-P\mathbf e_2$$, con $$P>0$$. Per il momento rispetto ad $$A$$:

$$
B_y a-P\ell=0,
$$

mentre l'equilibrio verticale dà $$A_y+B_y=P$$. Pertanto

$$
B_y=\frac{P\ell}{a},\qquad A_y=P\left(1-\frac{\ell}{a}\right)<0.
$$

La componente verticale della reazione $$\mathcal F_0$$ in $$A$$ è negativa e quindi diretta verso il basso. Questo schema richiede supporti ideali bilaterali, capaci di esercitare una reazione in entrambi i versi; un appoggio unilaterale che può soltanto spingere perderebbe il contatto in $$A$$, quindi il modello e le reazioni non sarebbero ammissibili per quel vincolo.

*Metodo delle sezioni.* Per $$0<s<a$$, il tratto sinistro contiene solo la reazione $$A_y$$:

$$
N=0,\qquad A_y+T=0,\qquad -A_ys+M=0,
$$

perciò $$T=-A_y$$, $$M=A_ys$$. Per $$a<s<\ell$$ contiene entrambe le reazioni:

$$
N=0,\qquad A_y+B_y+T=0,\qquad -A_ys-B_y(s-a)+M=0,
$$

quindi $$T=-P$$ e $$M=A_ys+B_y(s-a)=P(s-\ell)$$.

*Equazioni locali.* Nel tratto libero da carichi distribuiti, $$T'=0$$ e $$M'=-T$$. La condizione al capo libero è $$T(\ell^-)=-P$$, $$M(\ell^-)=0$$. Integrando all'indietro sullo sbalzo si trova $$T=-P$$, $$M=P(s-\ell)$$. In $$a$$ la reazione concentrata $$B_y\mathbf e_2$$ produce $$[[T]]=-B_y$$ e $$[[M]]=0$$. Quindi sul tratto $$0<s<a$$, $$T(a^-)=-P+B_y=-A_y$$. Dopo il salto, integriamo $$M'=-T$$ dal punto $$a$$ verso sinistra, usando $$M(a^-)=A_ya=P(a-\ell)$$:

$$
M(s)=M(a^-)-\int_s^a A_y\,d\xi=A_ya-A_y(a-s)=A_ys,\qquad 0<s<a.
$$

Al bordo $$0$$, $$M(0^+)=0$$ e $$T(0^+)=-A_y$$, in accordo con la reazione; al capo libero valgono i dati usati nell'integrazione. I due metodi forniscono così

$$
N(s)=0,\qquad (T(s),M(s))=\begin{cases}(-A_y,A_ys),&0<s<a,\\(-P,P(s-\ell)),&a<s<\ell.\end{cases}
$$

Il taglio salta in $$a$$ di $$-B_y$$, mentre il momento resta continuo. L'equilibrio globale dà inoltre $$T(0^+)+A_y=0$$ e $$T(\ell^-)-(-P)=0$$.

![Trave con sbalzo: carichi e diagrammi di N, T e M](../attachments/2-7-sbalzo-diagrammi.svg)

## Riepilogo dei controlli

In ogni schema il diagramma di $$N$$ è nullo. I carichi distribuiti rendono lineare il taglio e quadratico il momento; una forza concentrata produce un salto del taglio e non del momento; una coppia concentrata produce un salto del momento e non del taglio. Gli appoggi semplici impongono momento nullo nel punto di appoggio, mentre al capo libero privo di coppia applicata il momento è nullo. Le reazioni ottenute dall'equilibrio globale coincidono con i valori di bordo necessari all'integrazione locale, e le formule del metodo delle sezioni soddisfano gli stessi dati e salti.

Questa sezione determina le azioni interne nella configurazione assegnata. La determinazione di configurazioni deformate e dei problemi iperstatici richiede le relazioni costitutive e le condizioni cinematiche sviluppate nei capitoli successivi.

Per domande, dubbi o segnalazioni, scrivere a scienzadellecostruzioniromatre@gmail.com.

---

[← 2.6 Equazioni locali di equilibrio](2-6-equazioni-locali-di-equilibrio.md) · [Indice](../README.md) · [3.1 Introduzione →](../capitolo-3/3-1-introduzione.md)
