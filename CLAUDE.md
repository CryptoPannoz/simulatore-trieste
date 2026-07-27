# simulatore-trieste — istruzioni per Claude

**Scopo**: simulatore HTML statico affitto-vs-vendita per un appartamento a Trieste **comprato con mutuo**. Variante di [`simulatore-solferino`](../simulatore-solferino/): stessa impostazione grafica e stessa `compute()`, ma il confronto è sul **patrimonio netto** (immobile − debito residuo) invece che sul valore lordo, perché con la leva finanziaria il valore dell'immobile non è quello che hai in mano.

🔒 Repo **pubblica**: non inserire nomi di persone, indirizzi civici o dati personali nei file. I default sono valori di mercato plausibili per Trieste, **non** i dati reali del proprietario.

- **Repo**: `CryptoPannoz/simulatore-trieste` (pubblica)
- **Deploy**: GitHub Pages da `main` → https://cryptopannoz.github.io/simulatore-trieste/ (push su main = deploy automatico). Zero dipendenze, un solo file.
- **Clasp**: non usato.

## Differenze rispetto a simulatore-solferino
Se modifichi uno dei due, valuta se la modifica vale anche per l'altro (i due file sono volutamente paralleli).

- **Mutuo**: `pianoMutuo()` costruisce un ammortamento francese mese per mese da debito residuo + TAN + anni residui. Espone `rata`, `estinzione` e i getter `anno(t)` (interessi/capitale/rata annua) e `debitoA(t)`.
- **Le due serie sono patrimonio netto**: `serieVendita` parte dalla cassa liberata (netto vendita − debito − penale); `serieAffitto` = valore immobile − debito residuo − costi di vendita finali + cassa cumulata. Con "vendi a fine periodo" attivo le due serie partono **dallo stesso punto**: la divergenza è solo l'effetto della decisione.
- **Cash flow**: canone netto − rata. Può essere negativo; la cassa cumulata capitalizza (o si erode) al rendimento del reinvestimento, che fa da costo-opportunità della liquidità immessa.
- **Plusvalenza a scadenza mobile**: `plusTax(valore, dt, p)` verifica i 5 anni dall'acquisto **alla data di quella vendita**, quindi la vendita di oggi e quella a fine orizzonte possono avere trattamenti diversi. Da qui il suggerimento "aspetta e l'imposta si azzera".
- **Niente pannello "rientro ristrutturazione"**: sostituito da "Il mutuo e il cash flow" (composizione della rata + copertura della rata col canone).
- `--bad` è la variabile colore per interessi, cash flow negativo e valori sotto zero.

## Convenzioni
- Tutto in un unico `index.html` (CSS + JS inline), interfaccia in italiano.
- La logica di calcolo è nella funzione `compute()`; la metodologia mostrata all'utente (sezione `<details>`) va tenuta allineata a ogni modifica dei calcoli.
- Palette grafico: serie Vendita blu / Affitto verde-acqua, mutuo/interessi rosso, con supporto dark mode via `prefers-color-scheme`.
- KPI e pannello mutuo sono in valori **nominali** (è quello che esce dal conto); grafico, tabella e differenze sono deflazionati se "valori reali" è attivo.

## Verifica dei calcoli
Il file non ha test automatici, ma lo `<script>` è eseguibile fuori dal browser con un DOM finto (`document.getElementById` che restituisce stub con `value`/`textContent`, `getComputedStyle`, canvas stub): è il modo più rapido per controllare i numeri e i casi limite (debito 0, anni residui 0, debito > valore, orizzonte 1 anno) senza cliccare.
