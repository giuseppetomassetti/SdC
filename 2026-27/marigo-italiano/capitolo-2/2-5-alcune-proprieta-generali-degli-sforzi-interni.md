---
title: "2.5 Alcune proprietà generali degli sforzi interni"
versione: 2
stato: revisione editoriale completa
---

# 2.5 Alcune proprietà generali degli sforzi interni

[Convenzioni di notazione](../concordanza-notazione.md)

[← 2.4 Verifica dell'equilibrio con il metodo delle sezioni di taglio](2-4-verifica-dell-equilibrio-con-il-metodo-delle-sezioni-di-taglio.md) · [Indice](../README.md) · [2.6 Equazioni locali di equilibrio →](2-6-equazioni-locali-di-equilibrio.md)

---

## Orientamento

La sezione sviluppa 2.5.1 il principio di azione e reazione, 2.5.2 le proprietà di continuità.

**Contenuti**

- 2.5.1 Il principio di azione e reazione
- 2.5.2 Le proprietà di continuità

## 2.5.1 Il principio di azione e reazione

> **Proposizione 2.1 (Relazioni tra gli sforzi interni diretti e reciproci).**

1. In un punto di un mezzo continuo curvilineo non soggetto a sforzi esterni concentrati, si applica il principio di azione e reazione e gli sforzi interni reciproci sono gli opposti degli sforzi interni diretti.
1. In un punto soggetto a sforzi esterni concentrati, invece, la somma degli sforzi interni diretti e reciproci non è nulla, ma è uguale agli sforzi esterni concentrati applicati in quel punto.

In sintesi,

$$
\mathbf{R}^{r}(s)+\mathbf{R}(s)=\left\{\begin{array}{ll}
\mathbf{0} & \text { se } s \notin \mathbb{P} \tag{2.15}\\
\mathcal{F}_{s} & \text { se } s \in \mathbb{P}
\end{array}, \quad M^{r}(s)+M(s)= \begin{cases}\mathbf{0} & \text { se } s \notin \mathbb{P} \\
\mathcal{M}_{s} & \text { se } s \in \mathbb{P}\end{cases}\right.
$$

dove $$\mathbb{P}$$ indica l'insieme dei punti $$s$$ in cui sono applicati sforzi esterni concentrati.

**Dimostrazione.** Sappiamo calcolare gli sforzi interni ``diretti'' $$(\mathbf{R}(s),M(s))$$ e ``reciproci'' $$(\mathbf{R}^{r}(s),M(s))$$ in ogni punto del mezzo in equilibrio, per una configurazione e sforzi esterni assegnati: esattamente nel caso di un mezzo con estremità, a meno di un vettore forza e di un momento nel caso di una curva chiusa. Possiamo quindi confrontarli e verificare se si applica il principio di azione e reazione. Consideriamo un mezzo con estremità; sommando le (2.4) e (2.6) otteniamo

$$
\mathbf{R}^{r}(s)+\mathbf{R}(s)=-\mathcal{F}_{0}-\int_{0}^{\ell} \mathbf{f}(\tilde{s}) d \tilde{s}-\sum_{s_{i} \in \mathbb{P}} \mathcal{F}_{s_{i}}+\sum_{s_{i} \in \mathbb{P} \cap\{s\}} \mathcal{F}_{s_{i}}-\mathcal{F}_{\ell}
$$

Tenendo conto della (2.2), otteniamo

$$
\mathbf{R}^{r}(s)+\mathbf{R}(s)=\sum_{s_{i} \in \mathbb{P} \cap\{s\}} \mathcal{F}_{s_{i}}= \begin{cases}\mathbf{0} & \text { se } s \notin \mathbb{P} \\ \mathcal{F}_{s} & \text { se } s \in \mathbb{P}\end{cases}
$$

Procedendo allo stesso modo per i momenti e sommando le (2.5) e (2.7), otteniamo

$$
\begin{aligned}
0 & =M^{r}(s)+M(s)+\mathcal{M}_{0}+(\mathbf{x}(0)-\mathbf{x}(s)) \mathbin{\wedge_2} \mathcal{F}_{0}+\int_{0}^{\ell} m(\tilde{s}) d \tilde{s}+\int_{0}^{\ell}(\mathbf{x}(\tilde{s})-\mathbf{x}(s)) \mathbin{\wedge_2} \mathbf{f}(\tilde{s}) d \tilde{s} \\
& +\sum_{s_{i} \in \mathbb{P}} \mathcal{M}_{s_{i}}-\sum_{s_{i} \in \mathbb{P} \cap\{s\}} \mathcal{M}_{s_{i}}+\sum_{s_{i} \in \mathbb{P}}\left(\mathbf{x}\left(s_{i}\right)-\mathbf{x}(s)\right) \mathbin{\wedge_2} \mathcal{F}_{s_{i}}+\mathcal{M}_{\ell}+(\mathbf{x}(\ell)-\mathbf{x}(s)) \mathbin{\wedge_2} \mathcal{F}_{\ell}
\end{aligned}
$$

Tenendo conto delle (2.2) e (2.3), la relazione precedente si semplifica e otteniamo

$$
M^{r}(s)+M(s)=\sum_{s_{i} \in \mathbb{P} \cap\{s\}} \mathcal{M}_{s_{i}}= \begin{cases}\mathbf{0} & \text { se } s \notin \mathbb{P} \\ \mathcal{M}_{s} & \text { se } s \in \mathbb{P}\end{cases}
$$

Il principio di azione e reazione si applica dunque soltanto nei punti in cui non agiscono sforzi esterni concentrati. Nei punti in cui agiscono tali sforzi, la somma
dello sforzo interno diretto e dello sforzo reciproco è uguale allo sforzo esterno concentrato applicato. Questo risultato, qui stabilito per un mezzo curvilineo aperto, vale anche per un mezzo chiuso; lasciamo la verifica come esercizio.

> **Esercizio 2.5.** Verificare che il risultato enunciato in P-2.1 vale nel caso di un mezzo curvilineo chiuso.

## 2.5.2 Le proprietà di continuità

> **Proposizione 2.2 (Discontinuità degli sforzi interni nei punti $$s_i\in\mathbb{P}$$).** In un punto $$s_i$$ in cui agiscono sforzi esterni concentrati, gli sforzi interni diretti sono continui a sinistra, ma non a destra, e il loro salto è l'opposto dello sforzo concentrato applicato:

$$
\left\{\begin{array}{llc}
\mathbf{R}^{-}\left(s_{i}\right)=\mathbf{R}\left(s_{i}\right), & \mathbf{R}^{+}\left(s_{i}\right)=\mathbf{R}\left(s_{i}\right)-\mathcal{F}_{s_{i}}, & \left[\!\left[ \mathbf{R} \right]\!\right]\left(s_{i}\right)=-\mathcal{F}_{s_{i}} \\
M^{-}\left(s_{i}\right)=M\left(s_{i}\right), & M^{+}\left(s_{i}\right)=M\left(s_{i}\right)-\mathcal{M}_{s_{i}}, & \left[\!\left[ M \right]\!\right]\left(s_{i}\right)=-\mathcal{M}_{s_{i}}
\end{array}\right.
$$

**Dimostrazione.** Esaminiamo se la dipendenza degli sforzi interni dall'ascissa curvilinea è continua. Per semplicità ragioniamo sulle relazioni stabilite per un mezzo con estremità. Dalle (2.4)–(2.7) segue che tutti gli sforzi interni sono continui nei punti $$s\notin\mathbb{P}$$.
Consideriamo ora un punto $$s_i\in\mathbb{P}$$ e i punti poco a destra di esso, cioè $$s=s_i+h$$ con $$h>0$$ piccolo. Poiché $$\mathbb{P}\cap(s_i,\ell)=\mathbb{P}\cap(s_i+h,\ell)$$ per $$h$$ sufficientemente piccolo, dalle (2.4) e (2.5) otteniamo

$$
\mathbf{R}^{r+}\left(s_{i}\right):=\lim _{h \downarrow 0} \mathbf{R}^{r}\left(s_{i}+h\right)=\mathbf{R}^{r}\left(s_{i}\right), \quad M^{r+}\left(s_{i}\right):=\lim _{h \downarrow 0} M^{r}\left(s_{i}+h\right)=M^{r}\left(s_{i}\right),
$$

Gli sforzi interni reciproci sono quindi continui a destra. Se invece consideriamo i punti poco a sinistra, cioè $$s=s_i-h$$ con $$h>0$$ piccolo, l'insieme $$\mathbb{P}\cap(s_i-h,\ell)$$ contiene, rispetto a $$\mathbb{P}\cap(s_i,\ell)$$, anche il punto $$s_i$$. Di conseguenza, ancora dalle (2.4) e (2.5), otteniamo

$$
\mathbf{R}^{r-}\left(s_{i}\right):=\lim _{h \downarrow 0} \mathbf{R}^{r}\left(s_{i}-h\right)=\mathbf{R}^{r}\left(s_{i}\right)-\mathcal{F}_{s_{i}}, \quad M^{r-}\left(s_{i}\right):=\lim _{h \downarrow 0} M^{r}\left(s_{i}-h\right)=M^{r}\left(s_{i}\right)-\mathcal{M}_{s_{i}}
$$

Gli sforzi interni reciproci non sono quindi continui a sinistra in $$s_i$$. Essi sono dunque discontinui e il loro salto è uguale allo sforzo esterno concentrato applicato in quel punto:

$$
\left[\!\left[ \mathbf{R}^{r} \right]\!\right]\left(s_{i}\right):=\mathbf{R}^{r+}\left(s_{i}\right)-\mathbf{R}^{r-}\left(s_{i}\right)=\mathcal{F}_{s_{i}}, \quad \left[\!\left[ M^{r} \right]\!\right]\left(s_{i}\right):=M^{r+}\left(s_{i}\right)-M^{r-}\left(s_{i}\right)=\mathcal{M}_{s_{i}}.
$$

Possiamo seguire lo stesso procedimento per gli sforzi interni diretti usando le (2.6) e (2.7); si ottengono così le relazioni enunciate.

## Note della lezione del 2026-10-20

### Asta rettilinea con una forza concentrata interna

Questo esempio illustra le Proposizioni 2.1 e 2.2 in un caso in cui tutti i calcoli sono espliciti. Il punto delicato è il ruolo degli intervalli **aperti** $(0,s)$ e $(s,\ell)$ nelle formule delle sezioni di taglio (2.4) e (2.6).

> **Esempio (dati del problema).** Mezzo curvilineo con estremità, rettilineo, privo di azioni distribuite e caricato da una forza concentrata nel punto medio.

La configurazione è

$$
\mathbf{x}(s)=s\,\mathbf{e}_1,\qquad s\in(0,\ell),\qquad \mathbf{t}(s)=\mathbf{e}_1 .
$$

Le azioni distribuite sono nulle, $\mathbf f=\mathbf 0$ e $m=0$, e non agiscono coppie concentrate. Fissato $F\gt 0$, siano $s_1=\ell/2$ e $\mathbb P=\lbrace s_1\rbrace$; le forze applicate sono

$$
\mathcal{F}_0=-F\,\mathbf{e}_1,\qquad \mathcal{F}_{s_1}=F\,\mathbf{e}_1,\qquad \mathcal{F}_\ell=\mathbf{0}.
$$

![Asta rettilinea con forza concentrata nel punto medio e porzioni aperte (0,s)](../attachments/2026-10-20-asta-carico-puntuale.svg)

*Asta rettilinea aperta con forza concentrata nel punto medio; la porzione aperta $(0,s)$ contiene $s_1$ soltanto se $s\gt s_1$.*

Le forze esterne soddisfano l'equilibrio globale delle forze (2.2), perché $\mathcal F_0+\mathcal F_{s_1}+\mathcal F_\ell=\mathbf 0$. Anche l'equilibrio globale dei momenti (2.3) è soddisfatto: tutte le forze sono parallele a $\mathbf e_1$ e sono applicate in punti dell'asse $\mathbf x(s)=s\,\mathbf e_1$, quindi i loro momenti rispetto a $\mathbf x(0)$ sono nulli.

> **Lemma (intersezioni con gli intervalli aperti).** Per ogni $s\in(0,\ell)$ valgono le relazioni seguenti.

$$
\mathbb{P}\cap(0,s)=\begin{cases}\varnothing, & 0<s\le s_1,\\ \lbrace s_1\rbrace, & s_1<s<\ell,\end{cases}
\qquad
\mathbb{P}\cap(s,\ell)=\begin{cases}\lbrace s_1\rbrace, & 0<s<s_1,\\ \varnothing, & s_1\le s<\ell.\end{cases}
$$

**Dimostrazione.** Poiché $0\lt s_1\lt \ell$, si ha $s_1\in(0,s)$ se e solo se $s_1\lt s$, e $s_1\in(s,\ell)$ se e solo se $s\lt s_1$. In particolare, per $s=s_1$ il punto $s_1$ non appartiene né a $(0,s_1)$ né a $(s_1,\ell)$. $\square$

> **Proposizione (sforzi interni diretti e reciproci dell'asta).** Nelle ipotesi dell'esempio, gli sforzi interni diretti e reciproci sono dati da

$$
\mathbf{R}(s)=\begin{cases}F\,\mathbf{e}_1, & 0<s\le s_1,\\ \mathbf{0}, & s_1<s<\ell,\end{cases}
\qquad
\mathbf{R}^{r}(s)=\begin{cases}-F\,\mathbf{e}_1, & 0<s<s_1,\\ \mathbf{0}, & s_1\le s<\ell,\end{cases}
$$

lo sforzo normale $N(s)=\mathbf R(s)\cdot\mathbf t(s)$ vale $F$ su $(0,s_1]$ e $0$ su $(s_1,\ell)$, e i momenti interni $M$ e $M^r$ sono identicamente nulli.

**Dimostrazione.** Con $\mathbf f=\mathbf 0$ la (2.6) si riduce a

$$
\mathbf{0}=\mathcal{F}_0+\sum_{s_i\in\mathbb{P}\cap(0,s)}\mathcal{F}_{s_i}+\mathbf{R}(s).
$$

Per il lemma, se $0\lt s\le s_1$ la somma è vuota e $\mathbf R(s)=-\mathcal F_0=F\,\mathbf e_1$; se $s_1\lt s\lt \ell$ la somma vale $\mathcal F_{s_1}$ e $\mathbf R(s)=-\mathcal F_0-\mathcal F_{s_1}=\mathbf 0$. Analogamente la (2.4) si riduce a

$$
\mathbf{0}=\mathbf{R}^{r}(s)+\sum_{s_i\in\mathbb{P}\cap(s,\ell)}\mathcal{F}_{s_i}+\mathcal{F}_\ell ,
$$

da cui, per il lemma e per $\mathcal F_\ell=\mathbf 0$, si ottiene $\mathbf R^{r}(s)=-\mathcal F_{s_1}=-F\,\mathbf e_1$ se $0\lt s\lt s_1$ e $\mathbf R^{r}(s)=\mathbf 0$ se $s_1\le s\lt \ell$. Poiché $\mathbf t=\mathbf e_1$, segue l'espressione di $N$. Infine, nelle (2.5) e (2.7) compaiono soltanto coppie nulle e momenti di forze parallele a $\mathbf e_1$ con bracci $\mathbf x(\tilde s)-\mathbf x(s)$ anch'essi paralleli a $\mathbf e_1$: tutti questi termini sono nulli, dunque $M=M^r=0$. $\square$

> **Osservazione (verifica delle Proposizioni 2.1 e 2.2).** La proposizione precedente permette di controllare direttamente i risultati generali della sezione.

1. Per $s\neq s_1$ si ha $\mathbf R^{r}(s)+\mathbf R(s)=\mathbf 0$, in accordo con il principio di azione e reazione.
2. Nel punto caricato i **valori puntuali** sono $\mathbf R(s_1)=F\,\mathbf e_1$ e $\mathbf R^{r}(s_1)=\mathbf 0$; quindi $\mathbf R^{r}(s_1)+\mathbf R(s_1)=F\,\mathbf e_1=\mathcal F_{s_1}$, come prevede la (2.15).
3. Le **tracce laterali** dello sforzo diretto sono $\mathbf R^{-}(s_1)=F\,\mathbf e_1=\mathbf R(s_1)$ e $\mathbf R^{+}(s_1)=\mathbf 0$: lo sforzo diretto è continuo a sinistra. Lo sforzo reciproco è continuo a destra, $\mathbf R^{r+}(s_1)=\mathbf 0=\mathbf R^{r}(s_1)$.
4. Il salto dello sforzo diretto è l'opposto della forza concentrata, come afferma la Proposizione 2.2:

$$
\left[\!\left[ \mathbf{R} \right]\!\right](s_1)=\mathbf{R}^{+}(s_1)-\mathbf{R}^{-}(s_1)=-F\,\mathbf{e}_1=-\mathcal{F}_{s_1}.
$$

La parte $(0,s_1]$ dell'asta è tesa, con $N=F\gt 0$, mentre la parte $(s_1,\ell)$ è scarica. La forza concentrata è applicata nel punto di taglio $s_1$ stesso e non appartiene a nessuna delle due porzioni aperte $(0,s_1)$ e $(s_1,\ell)$: per questo i valori puntuali in $s_1$ coincidono con una sola delle due tracce laterali.

---

[← 2.4 Verifica dell'equilibrio con il metodo delle sezioni di taglio](2-4-verifica-dell-equilibrio-con-il-metodo-delle-sezioni-di-taglio.md) · [Indice](../README.md) · [2.6 Equazioni locali di equilibrio →](2-6-equazioni-locali-di-equilibrio.md)

