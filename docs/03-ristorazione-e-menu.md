---
title: "Ristorazione: portate, tipi bevanda e costruzione del menù"
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Configurazione del modulo ristorazione di Hyperetail con portate, tipi bevanda e costruzione del menù per palmare
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 3
prodotto_versione: "2026"
keywords:
  - modulo ristorazione
  - portate
  - tipi bevanda
  - menù
  - palmare
  - clonazione reparti
  - collegamento reparti
  - comande
  - Poldo Pocket
---

# Ristorazione: portate, tipi bevanda e costruzione del menù

## Perché serve un passaggio in più rispetto al retail

Nel modulo ristorazione, prima di creare gli articoli, è necessario definire
le **portate e i tipi bevanda**: sono l'equivalente ristorazione dei reparti
già creati lato vendita. Questo passaggio è specifico della versione
classica del modulo ristorazione (nelle versioni più recenti del prodotto
questo collegamento viene gestito in automatico).

![Configurazioni di ristorazione](assets/images/sala_tavoli_intro.png)

## Clonare i reparti in portate e tipi bevanda

Il software propone di default una serie di portate e tipi bevanda tipiche
del mondo ristorazione, ma quasi sempre conviene ripulire l'elenco e
ricrearlo clonando esattamente gli stessi reparti già definiti in
precedenza:

1. Andare in **Configurazioni ristorazione → Portate e tipi bevanda**.
2. Eliminare le voci proposte di default che non servono.
3. Ricreare le voci con **lo stesso nome dei reparti** già creati (panini,
   sfizi, toast, bibite, birre, varie).

![Elenco portate e tipi bevanda](assets/images/ristorazione_portate.png)

## Collegare i reparti alle portate/tipi bevanda

Fatto questo, si passa in **Reparti** e, per ciascun reparto, si sceglie dal
menù a tendina la portata o il tipo bevanda corrispondente:

- panini → panini
- sfizi → sfizi
- toast → toast
- bibite → bibite
- varie → varie

![Collegamento reparto → portata/tipo bevanda](assets/images/collegamento_reparti.png)

!!! warning "Perché questo collegamento è importante"
    Se il collegamento reparto → portata/tipo bevanda non viene fatto, ogni
    volta che si crea un nuovo articolo bisogna indicare manualmente a quale
    sezione della ristorazione appartiene. Con il collegamento già impostato,
    creando l'articolo dalla schermata semplificata degli articoli, la
    sezione di ristorazione viene assegnata automaticamente.

## Costruzione del menù per palmare

Una volta completato l'aggancio reparti/portate, si può costruire il
**menù** che verrà utilizzato sul palmare (o nella presa comanda a tavolo):

1. Andare in **Ristorazione → Menù → Configura**.
2. Eliminare eventuali voci di esempio e ripartire da zero.
3. Aggiungere le macro categorie del menù (es. "Panini") e trascinarle nella
   struttura.
4. Ripetere per ciascuna categoria (sfizi, toast, bibite, birre, varie).

![Costruzione del menù per il palmare](assets/images/costruzione_menu.png)

!!! tip "Menù del giorno e menù fissi"
    Il software mette a disposizione anche le funzioni **Menù di giornata**
    e **Menù fissi**, utili per proporre combinazioni promozionali (es. "menù
    del giorno") anche se non sempre necessarie per ogni tipo di cliente.
