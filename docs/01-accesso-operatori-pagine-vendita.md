---
title: Codici di accesso, operatori e pagine di vendita
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Configurazione dei codici di accesso, degli operatori e delle pagine di vendita POS in Hyperetail
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 1
prodotto_versione: "2026"
keywords:
  - codici di accesso
  - operatori
  - password operatore
  - pagine POS
  - pagina di lavoro
  - importazione pagine
  - modelli pagina
  - schermata di vendita
  - amministrazione
  - limitazioni operatore
---

# Codici di accesso, operatori e pagine di vendita

## Codici di accesso

All'avvio di Hyperetail sono disponibili due codici di accesso distinti:

- un codice che porta direttamente alla **schermata di vendita**;
- un codice che porta alla **fase di configurazione**.

Ogni operatore che accede con la propria password viene associato a una
**pagina di lavoro**. Anche la schermata di amministrazione è, a tutti gli
effetti, una pagina di lavoro: facendo doppio clic con il tasto destro del
mouse è possibile modificarne direttamente le funzioni.

![Schermata di accesso e menù operatore](assets/images/accesso_codici.png)

## Associazione pagina-operatore

L'associazione tra un operatore e la sua pagina di lavoro si definisce in
**Configurazioni generali → Operatori**.

Nell'esempio della demo, l'operatore **Amministratore** ha tutte le funzioni
abilitate (sia in ristorazione che nelle funzioni speciali), ma la pagina di
ingresso impostata per lui è quella di amministrazione.

L'operatore **Operatore 1**, invece, ha associata la **pagina base**, cioè una
pagina di vendita diversa da quella dell'amministratore.

!!! note "Personalizzazione delle pagine"
    Le pagine di vendita possono essere personalizzate direttamente nel
    software oppure su un altro PC, esportate e poi importate a piacimento
    nelle diverse installazioni.

## Importare pagine di vendita già pronte

Per non dover disegnare una pagina da zero, è possibile partire da modelli
già pronti:

1. Preparare una cartella (ad esempio `Hyperetail\Modelli pagina`) con i file
   dei modelli di pagina da distribuire.
2. In fase di configurazione, andare in **Pagine POS**.
3. Fare **Aggiungi**, poi scegliere di importare **da file**.
4. Selezionare il modello nella cartella condivisa: viene importato
   automaticamente anche l'intero set di pagine collegate.

![Importazione di un modello di pagina da file](assets/images/import_pagina.png)

Si possono aggiungere più pagine di vendita, ciascuna con un layout diverso
(anche verticale), da usare come punto di partenza per la personalizzazione.

![Nuova pagina di vendita aggiunta](assets/images/pagina_aggiunta.png)

Una volta importate le pagine, si torna su **Operatori** e si associa
all'operatore la nuova pagina al posto di quella base/generica.

## Limitazioni operatore

Oltre alla pagina di vendita, per ogni operatore è possibile impostare una
serie di **limitazioni operative**, ad esempio:

- impedire di impostare prezzi liberi;
- impedire di aggiungere prodotti a piacimento;
- consentire o meno l'eliminazione di una battuta e la modifica delle
  quantità;
- consentire o meno la modifica della descrizione dell'articolo.

Entrando nella sezione **Ristorazione** delle impostazioni operatore si può
inoltre impedire, ad esempio, l'emissione di fatture o del pre-conto, oppure
disabilitare specifiche funzioni come reso, annulla battuta, apertura
cassetto o l'uso della virgola come tasto funzione.

![Limitazioni configurabili per l'operatore](assets/images/operatore_limitazioni.png)

!!! tip "Operatori per palmari"
    Gli operatori configurati qui possono essere agganciati anche ai palmari,
    per definire in modo puntuale quali funzioni sono disponibili a chi
    lavora in sala con il dispositivo mobile.
