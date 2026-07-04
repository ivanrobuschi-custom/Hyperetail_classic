---
title: Set ingredienti e gruppi di composizione
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Creazione dei set ingredienti e dei gruppi di composizione in Hyperetail con selezioni obbligatorie e aggiunte a pagamento (Frozen yogurt e Bubble)
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-02
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 11
prodotto_versione: "2026"
keywords:
  - set ingredienti
  - gruppi di composizione
  - topping
  - granelle
  - gusti
  - frozen yogurt
  - bubble
  - selezioni obbligatorie
  - ingredienti a pagamento
  - proponi gruppo
  - max componenti selezionabili
  - variazione prezzo
---

# Set ingredienti e gruppi di composizione

Questa sezione riprende la **seconda sessione di formazione** (2 luglio 2026)
e mostra come gestire articoli con selezioni obbligatorie di ingredienti,
usando come esempio i **Frozen yogurt** (topping + granella) e i
**Bubble** (topping + granella + gusto).

## Creare i set ingredienti

Il primo passo è creare le macro-categorie di ingredienti. In
**Ristorazione → Set ingredienti**, fare **Aggiungi** e creare un set per
ogni famiglia di scelta:

1. **Topping** — creme (pistacchio, nocciola, Lotus, caffè, caramello,
   cioccolato bianco, ecc.);
2. **Granelle** — granella di pistacchio, di nocciola, wafer, meringhe;
3. **Gusti** (solo per i Bubble) — i gusti disponibili.

Gli ingredienti disponibili compaiono nell'elenco a sinistra: selezionarli e
spostarli a destra per includerli nel set.

![Creazione del set ingredienti Topping](assets/images/set_ingredienti_topping.png)

!!! tip "Manutenzione futura"
    Una volta collegati i set alle pietanze, per aggiungere o togliere un
    ingrediente **si interviene solo nel set** (Set ingredienti), senza
    toccare più i singoli articoli.

## Collegare i gruppi alla pietanza

Andare in **Ristorazione → Pietanze**, selezionare l'articolo (es. Frozen
regular), entrare in **Ingredienti** e usare **Aggiungi gruppo**. Nella
finestra *Dettaglio gruppo composizione* impostare per ciascun gruppo:

| Impostazione | Valore per il Frozen | Significato |
|---|---|---|
| **Proponi gruppo composizione** | attivo | a ogni vendita il programma propone la scelta |
| **Max componenti selezionabili** | 1 | massimo una crema / una granella inclusa nel prezzo |
| **Var. Prezzo** | 0,00 | le selezioni incluse non aggiungono costo |
| **Segue la pietanza** | attivo | in comanda la selezione viene stampata dopo la pietanza |

![Dettaglio gruppo composizione del set Topping](assets/images/gruppo_composizione_topping.png)

Ripetere l'operazione per il gruppo **Granelle**. Per i **Bubble** i gruppi
da collegare sono tre: topping, granella e gusto, tutti con massimo una
selezione e proposta obbligatoria.

!!! note "Foto di riferimento"
    Durante la sessione è stato suggerito di salvarsi uno screenshot della
    finestra del gruppo configurato, da usare come riferimento quando si
    configurano gli articoli rimanenti.

![Finestra di riferimento del gruppo configurato](assets/images/riferimento_gruppo_frozen.png)

## Comportamento in vendita

In cassa, toccando l'articolo il programma **richiede automaticamente** le
selezioni obbligatorie: massimo una crema e massimo una granella, incluse
nel prezzo.

![Selezione obbligatoria del topping in vendita](assets/images/vendita_selezione_obbligatoria.png)

### Aggiunte a pagamento

Se il cliente vuole un ingrediente extra (es. una seconda crema a 0,50 €),
si tocca la riga dell'articolo nello scontrino e si aggiunge l'ingrediente
come **opzionale a pagamento**.

![Aggiunta di una crema extra a pagamento](assets/images/aggiunta_ingrediente_pagamento.png)

!!! tip "Il programma auto-impara"
    Le aggiunte fatte in cassa vengono **memorizzate**: alla vendita
    successiva l'ingrediente extra compare già nell'elenco e basta
    spuntarlo. In alternativa è possibile preparare in anticipo gli
    ingredienti a pagamento in **Ristorazione → Pietanze → Ingredienti**,
    assegnando a ciascuno la variazione di prezzo (es. 0,50 €).

![Ingredienti extra preparati con prezzo](assets/images/ingredienti_prezzi_frozen.png)

### Tasto "Ingredienti" accanto al listino

In basso a sinistra nella schermata di vendita è disponibile il tasto
**Ingredienti / Messaggi**: aprendolo si interviene direttamente
sull'**ultimo articolo selezionato** senza passare dalle finestre di
selezione. Per intervenire su un articolo specifico dello scontrino,
toccare prima la riga corrispondente.

![Pagina Ingredienti-Messaggi dalla schermata di vendita](assets/images/pagina_ingredienti_messaggi.png)

## Correzioni a caldo

Se il nome dell'articolo in vendita mostra suffissi indesiderati generati
dalle selezioni, rientrare nell'articolo e correggere subito il nome: le
correzioni vanno fatte "a caldo", per non dimenticarle.
