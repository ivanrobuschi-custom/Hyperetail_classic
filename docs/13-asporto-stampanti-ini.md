---
title: Asporto, giornata di ristorazione e stampanti nel file INI
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Attivazione dell'asporto (take away) e configurazione delle stampanti non fiscali tramite il file Hyperetail.ini
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-02
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 13
prodotto_versione: "2026"
keywords:
  - asporto
  - take away
  - Hyperetail.ini
  - NoFiscalPrinter
  - QuotePrinter
  - ReportPrinter
  - ImmediateOrder
  - pre-conto
  - comande
  - giornata ristorazione
  - stampanti non fiscali
---

# Asporto, giornata di ristorazione e stampanti (Hyperetail.ini)

## Attivare il flusso ristorazione anche al banco

Il **motore di ristorazione** (l'icona a pentola in alto nella schermata di
vendita) attiva la **giornata di ristorazione**. Se il cliente non passa
solo dal tavolo ma lavora anche **al banco/asporto**, va attivata anche la
funzione **Take away account** nel file di configurazione
`Hyperetail.ini`.

!!! note "Quando farlo"
    L'attivazione definitiva di queste opzioni va decisa e applicata al
    momento dell'**installazione finale** presso il cliente.

## Sezione PRINT del file Hyperetail.ini

Nel file `Hyperetail.ini` (cartella di installazione di Hyperetail), la
sezione dedicata alle stampe controlla dove escono i vari documenti:

| Chiave | Funzione | Valore tipico |
|---|---|---|
| `NoFiscalPrinter` | stampante del **pre-conto** e delle stampe non fiscali | `POS` per stampare sulla stampante fiscale, oppure il **nome esatto della stampante Windows** (es. `CUSTOM P3L`) |
| `QuotePrinter` | stampante dei **preventivi** | come sopra |
| `ReportPrinter` | stampe di report (es. lettura finanziaria) | stampante non fiscale dedicata |
| `CouponPrinter` | stampa coupon | stampante non fiscale |
| `ImmediateOrder` | stampa **immediata delle comande** anche fuori dal tavolo | `0` = solo tavolo/asporto; `1` = comanda a ogni scontrino |

![Sezione stampanti del file Hyperetail.ini con NoFiscalPrinter evidenziato](assets/images/hyperetail_ini_stampanti.png)

!!! tip "Nome esatto della stampante"
    Il nome da inserire deve coincidere con quello della stampante
    installata **sotto Windows**: conviene copiarlo dal pannello stampanti
    e incollarlo nel file (nell'esempio della demo: `CUSTOM P3L`).

!!! warning "Comande sempre o solo al tavolo?"
    Con il modulo ristorazione attivo, `ImmediateOrder` determina se la
    comanda esce **a ogni scontrino** oppure solo passando per tavolo o
    asporto. Chiedere sempre al cliente come vuole lavorare prima di
    impostarlo.
