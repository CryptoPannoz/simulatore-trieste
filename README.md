# Simulatore Affitto vs Vendita — appartamento a Trieste (con mutuo)

Simulatore interattivo (HTML statico, zero dipendenze) per capire cosa conviene finanziariamente su un appartamento **comprato con mutuo**: tenerlo e affittarlo, oppure venderlo, estinguere il mutuo e reinvestire quello che resta.

Variante di [simulatore-solferino](https://github.com/CryptoPannoz/simulatore-solferino) con la leva finanziaria: **il confronto è sul patrimonio netto** (immobile − debito residuo), non sul valore dell'immobile. Con un mutuo in corso il valore lordo non è quello che hai in mano.

## Uso

**Online**: https://cryptopannoz.github.io/simulatore-trieste/

Oppure apri `index.html` nel browser. Tutti i parametri sono modificabili e i risultati si ricalcolano in tempo reale.

> I valori precaricati sono **dati di mercato plausibili per Trieste, non dati reali**: vanno sostituiti con i propri. Il modo più rapido per calibrare il mutuo è aggiustare TAN e anni residui finché la rata calcolata coincide con quella vera.

- **Immobile**: superficie, €/m² in tre scenari (prudente / centrale / ottimista), pertinenze
- **Mutuo**: debito residuo, TAN, anni residui → rata calcolata (ammortamento francese), penale di estinzione
- **Vendita**: provvigione + IVA, spese fisse, plusvalenza (26% se entro 5 anni dall'acquisto, con prezzo d'acquisto e costi inerenti), decadenza benefici prima casa, rendimento del reinvestimento
- **Affitto**: canone, regime fiscale (cedolare 21%, concordato/studenti al 10% con IMU ridotta, IRPEF), IMU, condominio, manutenzione, assicurazione, sfitto/morosità, agenzia, accantonamento per la straordinaria, rivalutazione canoni
- **Confronto pluriennale**: orizzonte, apprezzamento, svalutazione per vetustà, inflazione, valori reali/nominali, vendita a fine periodo

## Cosa mostra

- **KPI**: valore, cassa netta vendendo oggi (già al netto dell'estinzione del mutuo), rata, affitto netto, **cash flow dopo la rata** (in rosso se ci rimetti), rendimento e cash-on-cash
- **Resoconto**: dal prezzo di mercato alla cassa in tasca, e dal canone lordo al cash flow
- **Il mutuo e il cash flow**: quanta parte della rata è capitale che torna nel patrimonio e quanta sono interessi persi; quanta parte della rata copre il canone
- **Grafico del patrimonio netto** nel tempo con break-even, tooltip e vista tabella (cash flow, cassa cumulata, debito residuo anno per anno)
- **Metodologia** esplicita, allineata ai calcoli

Segnala anche due cose che spesso sfuggono: la **plusvalenza che si azzera** superati i 5 anni dall'acquisto (con la stima di quanto si risparmia aspettando) e l'**effetto leva**, cioè che vendendo si mette a rendere solo la cassa liberata mentre affittando apprezzamento e svalutazione agiscono sull'intero valore.

## Note

- Simulazione indicativa a scopo di confronto, **non è consulenza finanziaria o fiscale**: plusvalenza, rendita catastale, aliquote IMU e condizioni del mutuo vanno verificate con il commercialista e con la banca.
- Gli interessi del mutuo su un immobile locato **non sono deducibili** (né con la cedolare secca né con l'IRPEF): il modello li tratta come costo pieno.
- **Rischio non modellato**: con un mutuo in corso un inquilino moroso non sospende la rata — serve un cuscinetto di liquidità.
- Non sono modellati affitti brevi/turistici, surroga o rinegoziazione del mutuo, né la tassazione della plusvalenza sugli immobili con Superbonus concluso da meno di 10 anni.
