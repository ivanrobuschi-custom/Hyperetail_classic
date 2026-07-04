---
title: Configurazione rapida del registratore telematico
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Collegamento rapido del registratore telematico Custom a Hyperetail tramite indirizzo IP con protocollo Custom
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-01
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 10
prodotto_versione: "2026"
protocollo: Custom
keywords:
  - registratore telematico
  - RT
  - indirizzo IP
  - stampante fiscale
  - protocollo Custom
  - scontrino
  - chiusura fiscale
  - collegamento cassa
---

# Configurazione rapida del registratore telematico

## Un collegamento volutamente semplice

Quando il registratore di cassa collegato è un **registratore telematico
Custom**, il collegamento a Hyperetail è estremamente rapido perché software
e cassa condividono già le stesse tabelle IVA e usano i protocolli nativi
Custom.

## Passaggi essenziali

1. In configurazione, aprire il file **postazione INI** relativo alla
   cassa.
2. Se il campo porta è impostato su **COM 0**, significa che la
   comunicazione avviene via **IP** (non seriale).
3. Inserire l'**indirizzo IP del registratore di cassa** nel campo dedicato.

![Inserimento dell'indirizzo IP del registratore di cassa](assets/images/rt_indirizzo_ip.png)

Non è richiesta alcuna ulteriore selezione di protocollo: essendo un
dispositivo Custom, il sistema utilizza automaticamente i protocolli nativi
Custom.

## Cosa NON serve toccare

Con un registratore Custom, le seguenti aree risultano già allineate e **non
vanno modificate**:

- le **tabelle IVA**, già equiparate tra software e cassa;
- le **forme di pagamento** di base, già configurate correttamente.

!!! warning "Non toccare le forme di pagamento di default"
    L'indicazione esplicita emersa in formazione è di **non modificare mai**
    le forme di pagamento preimpostate quando si lavora con un registratore
    Custom, perché la corrispondenza con la cassa è già stata predisposta
    correttamente.

## Riepilogo del flusso di attivazione

A livello di configurazione, il flusso minimo per portare in produzione una
cassa collegata a un registratore Custom è:

1. Fiscalizzare la postazione.
2. Inserire l'intestazione del cliente.
3. Inserire l'indirizzo IP del registratore nel file postazione INI.

Una volta completati questi tre passaggi, la cassa è operativa e pronta per
la vendita; la personalizzazione della schermata di vendita e degli articoli
può proseguire separatamente, come descritto nelle altre sezioni di questo
portale.
