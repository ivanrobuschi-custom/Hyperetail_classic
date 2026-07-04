---
title: Stampanti comande e magazzino della ristorazione
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Configurazione delle stampanti comande, dei modelli di stampa e dell'instradamento delle comande al magazzino in Hyperetail
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 9
prodotto_versione: "2026"
keywords:
  - stampanti comande
  - postazioni comanda
  - ePOS
  - stampante di rete
  - modelli di stampa
  - magazzino
  - scarico magazzino
  - instradamento comande
  - cucina
---

# Stampanti comande e magazzino della ristorazione

## Postazioni comanda

Per stampare le comande in cucina è necessario configurare una **postazione
comando**. Al primo accesso a questa sezione, il software può segnalare che
manca il **Poldo Server**, la suite che gestisce le stampe delle comande: se
mancante, va scaricata da Hyperside (vedi la pagina dedicata ai
[moduli Hyperside](07-moduli-hyperside.md)).

![Configurazione della postazione comande](assets/images/stampante_comande.png)

## Stampante fisica vs. stampante di rete (ePOS)

Per la stampa delle comande sono disponibili due approcci:

- **Stampante di rete (ePOS/export)**: basta indicare l'indirizzo IP della
  stampante collegata; configurazione rapida ma con possibilità di
  personalizzazione del layout limitate.
- **Stampante con driver Windows**: richiede l'installazione dei driver
  della stampante (ad esempio un modello P3) nel sistema operativo. In
  cambio, offre la possibilità di **personalizzare il layout di stampa**
  delle comande in modo molto dettagliato.

!!! tip "Quando serve la personalizzazione del layout"
    La personalizzazione avanzata del layout di stampa comanda è una
    funzione potente ma raramente richiesta dai clienti: va usata quando
    c'è un'esigenza specifica, non come impostazione di default.

## Modelli di stampa comanda

Il software distingue automaticamente i modelli di stampa in base al
contesto della comanda (tavolo, asporto, domicilio), ciascuno con il proprio
layout personalizzabile.

![Modelli di stampa per tavolo, asporto e domicilio](assets/images/modelli_stampa.png)

## Instradamento delle comande al magazzino corretto

In un locale con più centri di produzione (ad esempio cucina e pizzeria su
piani diversi), è possibile agganciare ogni **postazione di stampa a uno
specifico magazzino**, così che la merce venga scaricata automaticamente dal
magazzino corretto quando la comanda viene stampata in quel punto.

![Collegamento tra postazione comanda e magazzino di scarico](assets/images/magazzino_scarico.png)

Il collegamento può essere impostato:

- a livello di **reparto** (ad esempio tutti i panini e gli sfizi vengono
  stampati/scaricati in cucina, mentre bibite e birre non generano comanda);
- oppure, se necessario, a livello di **singolo articolo**, per gestire
  eccezioni rispetto alla regola generale del reparto.

Se non viene specificato nulla, la gestione del magazzino segue le
impostazioni generiche del gruppo POS.

!!! warning "Magazzino della ristorazione: procedere con cautela"
    Come già indicato nella pagina sui [parametri generali](06-parametri-generali-barriera.md),
    la gestione approfondita del magazzino di ristorazione (consumo
    ingredienti a livello di singolo piatto) è sconsigliata come primo
    approccio: è un lavoro molto oneroso rispetto al beneficio pratico
    ottenuto, ed esistono alternative più efficienti per ottenere gli stessi
    risultati.
