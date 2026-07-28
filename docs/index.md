---
layout: default
title: Introduzione al problema
nav_order: 1
---

# Implementazione di un sistema di Content-Based Image Retrieval (CBIR) basato sul dataset Clothing Co-Parsing.

**Corso**: Visione Artificiale  
**Studente**: Lorenzo Colletta  
**Dataset**: Clothing Co-Parsing

---

## 1. Introduzione al problema

Il presente progetto ha l'obiettivo di sviluppare un sistema per l'analisi automatica di capi di abbigliamento all'interno di immagini, definendo un motore di ricerca visiva basato sul paradigma del Content-Based Image Retrieval (CBIR). I sistemi CBIR ricercano immagini all'interno di un database in base al loro contenuto visivo (attraverso il paradigma query by example), senza fare uso di metadati testuali associati.

La sfida principale nello sviluppo di questi sistemi è il superamento del semantic gap (divario semantico), ovvero la discrepanza tra la rappresentazione numerica di basso livello delle feature estratte e il concetto di similarità di alto livello percepito dall'utente. Nel dominio dell'abbigliamento si aggiunge un ulteriore livello di complessità dovuto alla natura non strutturata delle immagini: i soggetti compaiono spesso su sfondi variabili o in presenza di elementi secondari che introducono rumore nell'analisi.

 Per limitare l'analisi visiva alle sole informazioni rilevanti, il sistema utilizza un modello YOLO per l'object detection, localizzando la persona in primo piano ed estraendo una regione di interesse (ROI). Successivamente, una rete U-Net esegue la segmentazione semantica per isolare e classificare a livello di pixel i singoli capi di abbigliamento, rimuovendo lo sfondo e gli elementi non pertinenti.

La fase centrale del progetto confronta l'efficacia di tre diversi paradigmi per l'estrazione e la rappresentazione delle caratteristiche visive dei capi isolati:

* Descrittori hand-crafted: basati sull'estrazione esplicita di caratteristiche globali quali colore, texture e forma.

* Descrittori locali e Bag of Visual Words (BoVW): basati sull'individuazione di punti salienti tramite algoritmi come SIFT o ORB, successivamente quantizzati e aggregati in un istogramma (vocabolario visivo) per ottenere una rappresentazione compatta.

* Representation learning (Deep Features): basato sull'estrazione automatica di caratteristiche ad alto livello di astrazione tramite reti neurali convoluzionali e tecniche di transfer learning.

Le rappresentazioni visive ottenute alimentano infine il motore di interrogazione del sistema CBIR, il quale calcola la distanza vettoriale per restituire gli indumenti del database più affini alla query di ingresso. L'obiettivo finale è la valutazione sperimentale e comparativa di questi approcci, al fine di evidenziare i punti di forza e i limiti di ciascun metodo nell'analisi dell'abbigliamento.


## Indice della Relazione
1. [Introduzione al problema](index.md)
2. [Stato dell'arte](1. Stato dell'arte.md)
3. [Approccio sviluppato](3.Approccio sviluppato.md)
4. [Valutazione Sperimentale](4.ValutazioneSperimentale.md)
5. [Conclusioni e Sviluppi futuri](5.Conclusioni e Sviluppi futuri.md)
