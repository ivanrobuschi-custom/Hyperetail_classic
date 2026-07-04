---
title: Reparti e aliquote IVA
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Creazione e personalizzazione dei reparti merceologici e delle aliquote IVA in Hyperetail
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 2
prodotto_versione: "2026"
keywords:
  - reparti
  - aliquote IVA
  - IVA 10%
  - reparti di default
  - codici reparto
  - asporto
  - personalizzazione reparti
  - configurazione fiscale
---

# Reparti e aliquote IVA

## Reparti di default

Il software propone di base i **reparti 1, 2 e 3**, che corrispondono alle
varie aliquote IVA generiche. Questi reparti vengono in genere lasciati
presenti anche se non verranno mai attivati, perché sono reparti generici di
riferimento.

![Elenco reparti e maschera di dettaglio reparto](assets/images/reparti_default.png)

!!! tip "Reparti riservati"
    È buona norma lasciare liberi un paio di codici reparto (es. 4, 5, 6):
    alcune configurazioni li occupano automaticamente. Ad esempio, attivando
    il mondo *tabacchi* vengono creati in automatico i reparti dedicati a
    tabacchi e gratta e vinci; attivando la gestione *ottica* viene creato un
    reparto collegato alla spesa sanitaria.

## Personalizzazione dei reparti per il cliente

La numerazione dei reparti non è vincolante: si può partire da un codice
qualsiasi (ad esempio dal 10) per la personalizzazione vera e propria.

Nell'esempio del cliente ristorazione (panineria/toast), la costruzione dei
reparti procede così:

1. **Reparto 10 - Panini**, aliquota IVA al 10%.
2. **Reparto successivo - Sfizi** (contorni tipo patatine, aggiunte al
   panino).
3. **Reparto - Toast**, sempre al 10%.
4. **Reparto - Bibite**, sempre al 10% (ipotizzando somministrazione).
5. **Reparto - Birre**.
6. **Reparto 30 - Varie**, dove far confluire tutto ciò che non rientra nelle
   altre categorie.

![Reparto Panini con aliquota IVA al 10%](assets/images/reparto_panini_iva.png)

![Reparto Bibite](assets/images/reparto_bibite.png)

Sulla scheda del reparto è disponibile il flag **ECR IVA**, che accoppia
l'aliquota software a quella del registratore di cassa.

!!! note "Allineamento con il registratore telematico"
    Se il registratore di cassa collegato è un Custom RT, le tabelle IVA sono
    già allineate in modo speculare tra cassa e software: impostando ad
    esempio l'aliquota al 10% su un reparto, l'incasso viene automaticamente
    riportato sul reparto al 10% del registratore di cassa.

## Perché non conviene inseguire i codici proposti dal software

Il software propone in automatico il codice reparto successivo libero, ma non
è obbligatorio usarlo: si può assegnare qualsiasi codice si preferisca, e
correggerlo in un secondo momento se necessario. In fase di vendita verranno
comunque visualizzati solo i reparti effettivamente scelti per la schermata.

## Asporto e aliquote differenti

Per un'attività di ristorazione che gestisce anche l'**asporto**, l'aliquota
IVA di alcuni articoli può cambiare (ad esempio dal 10% al 22%). Per questo
motivo è utile lasciare liberi un paio di reparti dedicati proprio alla
gestione separata dell'asporto, così da poter spostare in un secondo momento
solo gli articoli interessati (tipicamente le bevande) sull'aliquota
corretta.
