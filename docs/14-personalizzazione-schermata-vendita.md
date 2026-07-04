---
title: Personalizzazione della schermata di vendita
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Personalizzazione della schermata di vendita di Hyperetail con forme di pagamento, gestione pre-conto e tasti funzione dedicati
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-02
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 14
prodotto_versione: "2026"
keywords:
  - schermata di vendita
  - tasti funzione
  - forme di pagamento
  - carta di credito
  - pre-conto
  - dettaglio scontrini emessi
  - venduto prodotti
  - chiusura fiscale
  - listino prodotti
  - preventivi
  - personalizzazione pagina
---

# Personalizzazione della schermata di vendita

La schermata di vendita va adattata alle esigenze del cliente: forme di
pagamento, gestione del pre-conto e tasti operativi diretti, in modo che
l'operatore **non debba mai entrare nella pagina di amministrazione**.

![Schermata di vendita con forme di pagamento e tasti operativi](assets/images/schermata_vendita_pagamenti.png)

## Forme di pagamento

Nella schermata sono già presenti **Contanti** e **Bancomat**; si possono
aggiungere tutte le forme di pagamento necessarie (es. **Carta di
credito**).

## Pre-conto: stampa vs chiusura

Sono due funzioni distinte:

- **Stampa preconto** — stampa il conto provvisorio senza chiudere;
- **Chiudi preconto** — chiude il conto come *addestramento personale*
  (non fiscale).

I pre-conti non si azzerano da soli alla chiusura serale: nella **lettura
finanziaria** la giornata compare completa, addestramento incluso. Per
cancellarli si può aggiungere un tasto dedicato (**Elimina preventivo**),
eventualmente protetto da password e senza testo visibile.

## Aggiungere tasti funzione personalizzati

L'area dinamica della pagina si modifica con **doppio clic tasto destro**
sul tasto/area da cambiare: da **Funzione tasto** si sceglie la funzione da
associare tra quelle disponibili (documenti, statistiche e stampe,
operazioni di cassa, ecc.).

![Menù di selezione della funzione tasto](assets/images/funzioni_tasto_menu.png)

Tasti aggiunti durante la sessione:

- **Dettaglio scontrini emessi** — elenco scontrino per scontrino, con
  filtri in alto (fiscali, preventivi, forme di pagamento, ecc.);
- **Venduto prodotti** — statistica degli articoli venduti con tutte le
  selezioni e i filtri (inclusa la visualizzazione dei preventivi);
- **Chiusura fiscale** — chiusura giornaliera direttamente dalla pagina di
  vendita, senza passare dall'amministrazione;
- **Listino prodotti** — modifica prezzi e inserimento di nuovi articoli
  direttamente dalla vendita.

![Dettaglio scontrini emessi con filtri](assets/images/dettaglio_scontrini_filtri.png)

Nel *Dettaglio scontrini*, i **preventivi** non compaiono di default: va
attivato il flag corrispondente nei filtri; togliendo il flag "fiscali" si
vedono solo i preventivi. La cancellazione si esegue dal puntino in alto a
sinistra della finestra.

![Statistica venduto per prodotti con filtri](assets/images/venduto_prodotti.png)

!!! tip "Meno amministrazione, meno errori"
    Portare in pagina di vendita solo le funzioni che servono davvero
    all'operatore (chiusura, dettaglio scontrini, listino) evita che il
    personale entri in amministrazione, dove "meno entrano, meglio è".

![Schermata di vendita finale con i nuovi tasti in alto](assets/images/schermata_vendita_finale.png)
