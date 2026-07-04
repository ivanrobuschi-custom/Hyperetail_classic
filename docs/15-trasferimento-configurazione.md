---
title: Trasferimento della configurazione sul PC del cliente
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Trasferimento della configurazione Hyperetail dal PC di laboratorio al PC definitivo del cliente tramite copia della cartella di installazione
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-02
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 15
prodotto_versione: "2026"
keywords:
  - trasferimento configurazione
  - installazione finale
  - cartella Hyperetail
  - copia configurazione
  - PC cliente
  - messa in produzione
  - fiscalizzazione
---

# Trasferimento della configurazione sul PC del cliente

Tutta la configurazione realizzata in laboratorio (articoli, set
ingredienti, pagine di vendita, parametri) si trasferisce sul PC definitivo
del cliente **copiando la cartella di installazione**.

## Procedura

1. Sul PC definitivo, **installare Hyperetail**: l'installazione crea la
   cartella `C:\Hyperetail`.
2. **Rinominare** la cartella appena creata (es. anteporre `12-` o un
   trattino al nome) per conservarla come copia pulita.
3. Prendere **l'intera cartella `Hyperetail`** dal PC su cui è stata fatta
   la configurazione, copiarla e incollarla in `C:\` sul PC definitivo.
4. Avviare Hyperetail: tutta la configurazione risulta trasferita.

!!! warning "Operazioni da completare all'installazione finale"
    Al momento dell'installazione presso il cliente restano da definire le
    impostazioni legate all'ambiente reale: attivazione **Take away
    account**, stampanti nel file `Hyperetail.ini` (vedi
    [Asporto e stampanti](13-asporto-stampanti-ini.md)) e collegamento al
    registratore telematico (vedi
    [Configurazione registratore](10-configurazione-registratore-cassa.md)).

!!! note "Fiscalizzazione"
    Le prove di vendita eseguite in laboratorio avvengono con stampante non
    fiscalizzata: prima della messa in produzione verificare collegamento e
    fiscalizzazione del registratore telematico.
