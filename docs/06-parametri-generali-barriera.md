---
title: Parametri generali e parametri di barriera
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Impostazione dei parametri generali, dei parametri di barriera, delle forme di pagamento e dei codici movimento in Hyperetail
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 6
prodotto_versione: "2026"
keywords:
  - parametri generali
  - parametri di barriera
  - forme di pagamento
  - codici movimento
  - magazzino
  - configurazione cassa
  - parametri avanzati
---

# Parametri generali e parametri di barriera

## Parametri generali

La sezione **Parametri generali** contiene una grande quantità di flag di
configurazione. L'indicazione operativa emersa in formazione è chiara:

!!! tip "Come approcciare questa sezione"
    Non è necessario conoscere a memoria ogni singolo flag: si entra in
    questa sezione solo quando c'è un motivo specifico per farlo, ad esempio
    una richiesta particolare del cliente, oppure un'indicazione ricevuta dal
    supporto tecnico Custom.

![Parametri generali del software](assets/images/parametri_generali.png)

Un esempio concreto discusso in demo: il flag che vincola la consultazione
delle statistiche al giorno solare. In un locale che lavora oltre la
mezzanotte (ad esempio dalle 20:00 alle 2:00), disattivare questo vincolo
permette di consultare le statistiche in base all'effettivo orario
lavorativo del locale, e non al giorno di calendario.

!!! note "Approfondimenti settoriali"
    Custom mette a disposizione webinar registrati (circa un'ora ciascuno)
    dedicati a specifiche verticalizzazioni del prodotto (es. moda/tessile,
    tabacchi), utili come riferimento quando si incontrano configurazioni di
    settore non trattate in questa formazione generale.

## Parametri di barriera

I **parametri di barriera** definiscono come deve operare la cassa
all'interno dell'infrastruttura del cliente.

Il software è nativamente **multi-azienda, multi-magazzino,
multi-postazione e multi-negozio**: più casse dello stesso locale possono
essere collegate tra loro, così come più punti vendita sul territorio
nazionale. L'ambiente di lavoro e le interconnessioni tra postazioni sono
definiti dal **gruppo POS**.

![Parametri di barriera e impostazioni avanzate](assets/images/parametri_avanzati.png)

Per un cliente stand-alone con cassa singola (come nell'esempio della demo),
il gruppo POS può essere lasciato con la configurazione di base, personalizzando
solo alcuni dettagli pratici:

- magazzino di riferimento e listino di partenza;
- rimozione dell'obbligo di cliccare "Totale" prima di stampare uno
  scontrino/pre-conto (utile in ristorazione);
- possibilità di collegare un operatore automatico, per evitare di inserire
  la password a ogni accesso in cassa.

### Impostazioni avanzate

Nella sezione **Avanzate** si trovano ulteriori personalizzazioni, tra cui:

- gestione degli articoli a prezzo zero;
- personalizzazione del **piè di scontrino**: si può stampare un messaggio
  promozionale (es. un'anticipazione su un evento del weekend) o, con
  stampanti fiscali Custom, anche un'immagine;
- gestione del piè di scontrino con codice a barre, più utile nel mondo
  fashion/retail che in ristorazione.

!!! tip "Testata vs. piè di scontrino"
    Un'immagine in testata allo scontrino resta una scelta comune (es. logo
    del locale); l'immagine in coda è ormai poco utilizzata per motivi di
    risparmio carta, mentre la coda si presta bene a messaggi informativi o
    promozionali testuali.

## Forme di pagamento

Le forme di pagamento più comuni sono già impostate di default. È comunque
possibile aggiungere forme di pagamento personalizzate, ad esempio per
gestire ticket restaurant, buoni pasto o un "non riscosso", agganciandole al
corrispettivo/tender corretto della stampante fiscale.

![Configurazione delle forme di pagamento](assets/images/forme_pagamento.png)

## Codici movimento di magazzino

Il software gestisce in modo molto granulare tutti i documenti di magazzino
previsti dalla normativa italiana (carico, scarico, trasferimenti tra
magazzini, ecc.), con la possibilità di personalizzare l'effetto di ogni
singolo documento su contabilità, giacenze e scadenzario.

!!! warning "Attenzione al magazzino in ristorazione"
    L'indicazione emersa più volte in formazione è di **non addentrarsi nella
    gestione di magazzino della ristorazione** (distinta base, consumo
    ingredienti articolo per articolo), perché è un lavoro lungo e con scarso
    ritorno pratico. Esistono strumenti alternativi per ottenere gli stessi
    risultati senza dover gestire il magazzino a livello di singolo
    ingrediente.
