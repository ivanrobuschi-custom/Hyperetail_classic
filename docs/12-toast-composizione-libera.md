---
title: Toast a composizione libera con prezzo a ingredienti
tipologia: software
nome: Hyperetail
produttore: Custom S.p.A.
argomento: Configurazione in Hyperetail di un articolo a composizione libera con prezzo costruito dagli ingredienti scelti dal cliente
autore: Robuschi Ivan
documento_destinato_a: partner
data_creazione: 2026-07-02
revisione: "1.0"
lingua: it
livello_corso: level_1
tipo_contenuto: guida-operativa
sezione_ordine: 12
prodotto_versione: "2026"
keywords:
  - toast
  - composizione libera
  - prezzo a ingredienti
  - pane
  - proteine
  - formaggi
  - contorni
  - salse
  - set ingredienti
  - no proteine
  - massimo componenti
  - articolo componibile
---

# Toast a composizione libera

Il **toast libero** è il caso opposto al Frozen: non ha un prezzo chiuso, il
prezzo finale viene **costruito dagli ingredienti scelti** dal cliente
(pane + proteine + formaggi + contorni + salse).

## Creare l'articolo base

In **Generale → Anagrafica articoli → Nuovo**, creare l'articolo
**Toast libero** con il prezzo di partenza del solo pane (es. 1,50 €).

![Inserimento del nuovo articolo Toast libero](assets/images/nuovo_articolo_toast.png)

## Creare i set ingredienti del toast

In **Ristorazione → Set ingredienti** creare i raggruppamenti. Se un
ingrediente non esiste ancora in anagrafica, si aggiunge direttamente
dalla stessa finestra:

| Set | Contenuto (esempi) | Prezzo |
|---|---|---|
| **Pane** | classico, curcuma, cereali | 0,00 (incluso) |
| **Proteine** | prosciutto crudo/cotto, salsiccia, pollo, bacon, speck, hamburger | a listino (es. bacon 1,30 €, hamburger 1,50 €) |
| **Formaggi** | cheddar, brie, ecc. | a listino (es. brie 1,30 €, cheddar 1,00 €) |
| **Contorni** | insalata, funghi, patate arrosto/fritte, rucola | a listino (es. funghi 0,80 €) |
| **Salse** | maionese, ketchup, ecc. | 0,60 € |

![Creazione dell'ingrediente pane](assets/images/ingrediente_pane.png)

!!! tip "Meglio più raggruppamenti che un elenco unico"
    Invece di un'unica macro-categoria con tutti gli ingredienti, conviene
    creare più set (pane, proteine, formaggi, contorni, salse): la scelta
    guidata un passo alla volta è più sistematica e più facile per
    l'operatore. L'elenco unico non è ordinabile e viene proposto solo in
    ordine alfabetico.

## Collegare i gruppi al toast

In **Ristorazione → Pietanze**, aprire il Toast libero → **Ingredienti** →
**Aggiungi gruppo**, nell'ordine di composizione:

1. **Pane** — prezzo 0, **massimo 1** (la scelta del pane è univoca),
   proponi gruppo;
2. **Proteine** — prezzo su ogni ingrediente, **massimo 9** (si possono
   combinare più proteine), proponi gruppo;
3. **Formaggi** — come le proteine, massimo 9;
4. **Contorni** — come sopra;
5. **Salse** — 0,60 € ciascuna.

![Gruppo Pane collegato al toast, prezzo zero e selezione unica](assets/images/gruppo_pane.png)

Il prezzo di ciascun ingrediente si imposta con il tastierino
**Variazione Prezzo**:

![Impostazione del prezzo di un ingrediente](assets/images/variazione_prezzo_ingrediente.png)

![Gruppo Proteine con prezzi per ingrediente](assets/images/gruppo_proteine_prezzi.png)

!!! warning "Dare sempre un limite massimo"
    Anche quando non c'è una selezione massima "logica", impostare comunque
    un tetto (es. 9 componenti): senza limite un errore di battitura può
    caricare centinaia di articoli sulla stessa pietanza.

### Gestire il "senza proteine"

Se il gruppo è a composizione obbligatoria ma il cliente non vuole quella
categoria, ci sono due strade:

- togliere il flag di **composizione obbligatoria** sul gruppo, oppure
- creare un ingrediente **"No proteine"** a prezzo zero dentro il set, così
  la selezione guidata resta obbligatoria per tutti i gruppi.

Nella sessione è stata consigliata la seconda: mantiene il flusso di
selezione uniforme, senza dover saltare passaggi manualmente.

## Risultato in vendita

Toccando il Toast libero, la cassa propone in sequenza pane → proteine →
formaggi → contorni → salse; il totale si costruisce con le scelte (es.
toast completo a 9 €). Toccando la riga dello scontrino si vede e si
modifica l'intera composizione.

![Vendita del toast libero con selezione dei contorni](assets/images/vendita_toast_libero.png)
