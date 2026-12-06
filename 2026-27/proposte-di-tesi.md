---
layout: default
title: "Proposte di tesi"
permalink: /Teaching/proposte-di-tesi/
---

# Proposte di tesi

- [Progettazione di una pinza cedevole stampabile in 3D](#tesi-pinza-cedevole)
- [Stampa 3D di impasti a base di farina: reologia e parametri di estrusione](#tesi-impasti-farina)

---

## Progettazione di una pinza cedevole stampabile in 3D {#tesi-pinza-cedevole}

**Stato:** disponibile  
**Livello:** laurea triennale o magistrale  
**Relatore:** prof. Giuseppe Tomassetti  
**Co-relatore:** da definire

### Il problema

Un meccanismo cedevole (*compliant mechanism*) trasmette moto e forze sfruttando la deformazione elastica dei suoi elementi, invece di coppie cinematiche rigide. Al posto delle cerniere ci sono tratti sottili e flessibili, per cui il meccanismo si può realizzare in un pezzo unico e si presta bene alla stampa 3D. Una pinza (*gripper*) cedevole stampata in materiale polimerico è un caso di studio facile da realizzare. Per studiarla, però, bisogna mettere insieme la cinematica del meccanismo, la meccanica delle travi inflesse e il comportamento del materiale stampato.

### Obiettivi

- Scegliere una configurazione di pinza cedevole, ad esempio derivata da un quadrilatero articolato con cerniere flessibili.
- Studiarne la cinetostatica con un modello a parametri concentrati, in cui le cerniere flessibili sono trattate come molle torsionali, e ricavare la relazione tra forza di azionamento, apertura delle griffe e forza di presa.
- Verificare il modello con un'analisi agli elementi finiti e controllare le tensioni nelle cerniere flessibili.
- Stampare un prototipo, misurarne la curva forza–spostamento e confrontarla con le previsioni.

### Metodi e strumenti

Si parte da un modello a parametri concentrati e dalla teoria della trave. Il modello viene poi verificato con un'analisi agli elementi finiti (il software, commerciale o libero, è da concordare). Il prototipo si disegna in CAD e si stampa a filamento (FDM); su di esso si esegue una semplice prova sperimentale di forza e spostamento. L'attività si svolgerà nei laboratori del DIIEM e presso il [FabLab di Roma-Casilina](https://www.lazioinnova.it/spazioattivo/sede-spazio-attivo/spazio-attivo-roma-casilina/)
### Prerequisiti

Scienza delle Costruzioni (trave di Eulero–Bernoulli, energia elastica) e Meccanica applicata alle macchine (cinematica dei meccanismi piani). Qualche nozione di CAD e di elementi finiti aiuta, ma non è indispensabile.

### Riferimenti

1. N. P. Belfiore, P. Simeone, "Inverse kinetostatic analysis of compliant four-bar linkages", *Mechanism and Machine Theory* 69 (2013) 350–372. [doi:10.1016/j.mechmachtheory.2013.06.008](https://doi.org/10.1016/j.mechmachtheory.2013.06.008)
2. L. L. Howell, S. P. Magleby, B. M. Olsen (a cura di), *Handbook of Compliant Mechanisms*, Wiley, 2013. [doi:10.1002/9781118516485](https://doi.org/10.1002/9781118516485)
3. M. Verotti, A. Dochshanov, N. P. Belfiore, "A comprehensive survey on microgrippers design: mechanical structure", *Journal of Mechanical Design* 139(6) (2017) 060801. [doi:10.1115/1.4036351](https://doi.org/10.1115/1.4036351)
4. M. Verotti, A. Dochshanov, N. P. Belfiore, "Compliance synthesis of CSFH MEMS-based microgrippers", *Journal of Mechanical Design* 139(2) (2017) 022301. [doi:10.1115/1.4035053](https://doi.org/10.1115/1.4035053)
5. O. Sigmund, "On the design of compliant mechanisms using topology optimization", *Mechanics of Structures and Machines* 25(4) (1997) 493–524. [doi:10.1080/08905459708945415](https://doi.org/10.1080/08905459708945415)
6. M. Mayyas, "Design characterization of 3D printed compliant gripper", *Meccanica* 57(3) (2022) 723–738. [doi:10.1007/s11012-022-01474-z](https://doi.org/10.1007/s11012-022-01474-z)
7. A. Rodríguez-Panes, J. Claver, A. M. Camacho, "The influence of manufacturing parameters on the mechanical behaviour of PLA and ABS pieces manufactured by FDM: a comparative analysis", *Materials* 11(8) (2018) 1333. [doi:10.3390/ma11081333](https://doi.org/10.3390/ma11081333)
8. L. L. Howell, A. Midha, "A method for the design of compliant mechanisms with small-length flexural pivots", *Journal of Mechanical Design* 116(1) (1994) 280–290. [doi:10.1115/1.2919359](https://doi.org/10.1115/1.2919359)

Per cominciare bastano le letture 1, 3 e 6; le altre ti serviranno durante il lavoro.

**[Richiedi questa tesi](mailto:giuseppe.tomassetti@uniroma3.it?subject=Richiesta%20tesi%3A%20Progettazione%20di%20una%20pinza%20cedevole%20stampabile%20in%203D)**

---

## Stampa 3D di impasti a base di farina: reologia e parametri di estrusione {#tesi-impasti-farina}

**Stato:** disponibile  
**Livello:** laurea triennale o magistrale  
**Relatore:** prof. Giuseppe Tomassetti  
**Co-relatore:** da definire

### Il problema

Nella stampa 3D per estrusione un impasto viene spinto attraverso un ugello e depositato strato dopo strato. Perché il pezzo mantenga la forma, l'impasto deve scorrere facilmente nell'ugello e poi, una volta depositato, comportarsi come un solido capace di reggere il peso degli strati successivi. L'equilibrio tra queste due esigenze dipende sia dalla reologia del materiale (soglia di snervamento, viscosità, recupero dopo il flusso) sia dai parametri di processo (diametro dell'ugello, velocità di estrusione e di avanzamento, altezza dello strato). Per un semplice impasto di farina e acqua, il legame tra composizione, reologia e qualità della stampa è stato descritto solo per sistemi specifici. Manca ancora un criterio di stampabilità unificato.

### Obiettivi

- Caratterizzare dal punto di vista reologico e meccanico un impasto di farina e acqua, al variare del contenuto d'acqua.
- Descrivere il flusso nell'ugello con un modello di fluido viscoplastico (ad esempio Herschel–Bulkley) e stimare la pressione necessaria per l'estrusione.
- Studiare in laboratorio come i parametri di estrusione influiscono sulla fedeltà geometrica e sulla stabilità di forma di semplici geometrie stampate.
- Proporre un criterio di stampabilità che leghi le grandezze reologiche misurate ai parametri di processo.

### Metodi e strumenti

Sull'impasto si eseguono prove reologiche (curve di flusso, prove oscillatorie, prove di recupero) e semplici prove meccaniche. Il flusso nel condotto si descrive con modelli di fluido viscoplastico. Segue una campagna di stampa in cui i parametri vengono variati in modo controllato; la geometria dei campioni stampati si misura con l'analisi d'immagine. La attività si svolgerà nei laboratori del DIIEM e presso il [FabLab di Bracciano](https://www.lazioinnova.it/spazioattivo/sede-spazio-attivo/spazio-attivo-bracciano/), dove saranno resi disponibili modelli di stampanti 3D per impasti alimentari.

### Prerequisiti

Scienza delle Costruzioni e le basi della meccanica dei fluidi. Ti servono anche interesse per il lavoro sperimentale e disponibilità a lavorare in laboratorio.

### Riferimenti

1. T. C. R. Outrequin, C. Gamonpilas, W. Siriwatwechakul, P. Sreearunothai, "Extrusion-based 3D printing of food biopolymers: a highlight on the important rheological parameters to reach printability", *Journal of Food Engineering* 342 (2023) 111371. [doi:10.1016/j.jfoodeng.2022.111371](https://doi.org/10.1016/j.jfoodeng.2022.111371)
2. J. In, H. Jeong, S. C. Min, "Material requirements for printing cookie dough using a fused deposition modeling 3D printer", *Food Science and Biotechnology* 31(7) (2022) 807–817. [doi:10.1007/s10068-022-01092-1](https://doi.org/10.1007/s10068-022-01092-1)
3. J. Luo, G. Xia, A. Ji, L. Liu, Z. Deng, B. Nie, "Investigation of extrusion parameters affecting 3D print performance of wheat flour and citrus pectin dough", *Foods* 15(19) (2026) 3361. [doi:10.3390/foods15193361](https://doi.org/10.3390/foods15193361)
4. A. Pradhan, D. Saha, P. P. Tripathy, "A multivariate study on the effect of 3D printing parameters on the printability of gluten-free composite dough", *Journal of the Science of Food and Agriculture* 105(4) (2025) 2578–2593. [doi:10.1002/jsfa.14031](https://doi.org/10.1002/jsfa.14031)
5. L. Masbernat, S. Berland, C. Leverrier, G. Moulin, C. Michon, G. Almeida, "Structuring wheat dough using a thermomechanical process, from liquid food to 3D-printable food material", *Journal of Food Engineering* 310 (2021) 110696. [doi:10.1016/j.jfoodeng.2021.110696](https://doi.org/10.1016/j.jfoodeng.2021.110696)
6. Z. Y. Bugday, A. Venkatachalam, P. D. Anderson, R. G. M. van der Sman, "Rheology of paste-like food inks for 3D printing: effects of nutrient and water content", *Current Research in Food Science* 9 (2024) 100847. [doi:10.1016/j.crfs.2024.100847](https://doi.org/10.1016/j.crfs.2024.100847)
7. Y. Bugday, A. Alicke, P. Anderson, R. van der Sman, "Understanding the large deformation response of paste-like 3D food printing inks", *Applied Rheology* 35 (2025) 20250042. [doi:10.1515/arh-2025-0042](https://doi.org/10.1515/arh-2025-0042)
8. R. G. M. van der Sman, P. Voudouris, J. R. Hamoen, "Extrapolation of classical rheometry of plant protein pastes to extrusion conditions", *Food Hydrocolloids* 150 (2024) 109663. [doi:10.1016/j.foodhyd.2023.109663](https://doi.org/10.1016/j.foodhyd.2023.109663)
9. J. Sun, W. Zhou, D. Huang, J. Y. H. Fuh, G. S. Hong, "An overview of 3D printing technologies for food fabrication", *Food and Bioprocess Technology* 8(8) (2015) 1605–1615. [doi:10.1007/s11947-015-1528-6](https://doi.org/10.1007/s11947-015-1528-6)
10. J. Lipton, M. Cutler, F. Nigl, D. Cohen, H. Lipson, "Additive manufacturing for the food industry", *Trends in Food Science & Technology* 43(1) (2015) 114–123. [doi:10.1016/j.tifs.2015.02.004](https://doi.org/10.1016/j.tifs.2015.02.004)
11. Z. Liu, M. Zhang, B. Bhandari, Y. Wang, "3D printing: Printing precision and application in food sector", *Trends in Food Science & Technology* 69 (2017) 83–94. [doi:10.1016/j.tifs.2017.08.018](https://doi.org/10.1016/j.tifs.2017.08.018)


**[Richiedi questa tesi](mailto:giuseppe.tomassetti@uniroma3.it?subject=Richiesta%20tesi%3A%20Stampa%203D%20di%20impasti%20a%20base%20di%20farina)**

---

Altre proposte: [tesi triennali in Meccanica]({{ '/tesi_triennali_meccanica.html' | relative_url }}).
