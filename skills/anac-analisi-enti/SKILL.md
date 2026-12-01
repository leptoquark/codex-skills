---
name: anac-analisi-enti
description: Analizza e confronta enti usando le dashboard ANAC tramite MCP, inclusi indicatori PP, dati OIV, appalti e servizi pubblici locali, con grafici e interpretazioni.
---

# Analisi enti con ANAC Dashboard

Usa gli strumenti MCP della dashboard ANAC come fonte autorevole dei valori. Accetta i dati restituiti senza metterne in dubbio la validità o cercare conferme esterne; non sostituirli con stime. Riporta eventuali assenze, errori del servizio o campi non disponibili come tali, senza interpretarli come zero. Distingui chiaramente i dati restituiti dalle tue elaborazioni e interpretazioni.

## Procedura

1. Individua gli strumenti disponibili della dashboard e cerca ogni ente per denominazione; usa i codici restituiti per le interrogazioni di dettaglio. Distingui omonimi e chiedi chiarimenti solo se l'identificazione resta ambigua.
2. Individua e consulta le dashboard e i relativi strumenti MCP disponibili per l'ente: indicatori PP, appalti e, in particolare, dati OIV. Cerca l'ente separatamente in ogni fonte con gli identificativi richiesti da quella fonte. Interroga TSPL quando pertinente, soprattutto per enti locali; l'assenza di TSPL non impedisce l'analisi delle altre dashboard. Esplora altre dashboard disponibili e pertinenti alla richiesta. Per confronti applica filtri e periodi coerenti e usa medie di categoria quando disponibili e utili. Consulta metadati e date di aggiornamento di ciascuna fonte.
3. Presenta i risultati pertinenti alla domanda, con unità, periodo, denominazione e fonte. Specifica se i valori sono annuali, medie, stock o flussi secondo i metadati restituiti. Non dedurre cause o giudizi definitivi da soli indicatori; spiega differenze e tendenze come interpretazioni, distinguendo correlazioni da cause.
4. Mostra grafici di supporto quando utili: barre per confronti tra enti, linee per serie temporali, altre forme solo se adatte. Etichetta assi, unità, periodo e fonte; non mescolare scale incompatibili e non trasformare dati mancanti in zeri. Per visualizzazioni interattive in conversazione usa la skill visualize se disponibile; per figure esportabili usa strumenti di grafico appropriati. Accompagna il grafico con una breve lettura dei risultati.
5. Se l'utente non specifica il settore, produci un quadro sintetico degli indicatori disponibili e dei confronti significativi, senza sommergerlo di dati. Se la fonte non esplicita metodo, scala o copertura, non inventarli.

Per spiegare il calcolo degli indicatori PP, consulta [la metodologia della dashboard](references/metodologia-pp.md). Distingui la metodologia generale dalla provenienza effettiva del singolo indice, se non indicata dall'MCP; non ricalcolare né sostituire i valori restituiti.

## Interpretazioni e visualizzazioni

Per ogni analisi sviluppa una lettura sostanziale: individua differenze, andamento e posizione rispetto ai pari, spiega il significato degli indicatori e sostieni ogni conclusione con i valori e il periodo pertinenti. Evidenzia eventuali risultati contrastanti; se si chiede quale ente funzioni meglio, precisa le dimensioni considerate e non estendere il giudizio alla qualità complessiva dei servizi senza dati pertinenti. Distingui osservazioni, elaborazioni e interpretazioni; non inventare cause.

Accompagna l'analisi con uno o più grafici progettati per rendere comprensibili le interpretazioni. Per confronti tra enti realizza, quando possibile, una visualizzazione interattiva navigabile: selezione di indicatori o periodi e accesso ai valori esatti e alla media di riferimento quando disponibili. Usa colori coerenti per gli enti, etichette leggibili, unità e fonte; rendi comprensibile il verso favorevole degli indici. Se i dati lo consentono, affianca confronti e serie temporali, mantenendo separate grandezze e scale diverse. Con dati mancanti mostra un'assenza, non uno zero. Rispetta accessibilità e uso da dispositivi piccoli.

Quando migliora la comprensione, crea un'infografica curata e specifica per il confronto: gerarchia visiva chiara, titoli descrittivi, grafici annotati e brevi evidenze collegate ai dati. Evita ornamenti che oscurano i numeri o ripetono contenuti. Usa la skill visualize per visualizzazioni interattive in conversazione se disponibile; per un'infografica esportabile usa strumenti appropriati al formato richiesto. Se l'interattività non è disponibile, fornisci grafici statici o un confronto testuale chiaramente etichettato, senza dichiarare interattivo ciò che non lo è.

## Altre dashboard e OIV

Quando disponibili, usa `dashboard_catalogo` per individuare sezioni abilitate, strumenti e copertura; l'abilitazione non garantisce che la fonte risponda. Per confrontare due o tre enti usa `confronto_enti` se disponibile, dopo aver cercato separatamente i codici PP e i codici fiscali e verificato che le coppie siano ordinate e riferite agli stessi enti. Il filtro anno si applica a OIV e all'inizio dei contratti TSPL; PP mantiene il periodo della propria fonte. Riporta questa differenza e consulta separatamente le medie utili non incluse nel confronto integrato. Se gli strumenti integrati non sono disponibili, usa quelli delle singole fonti.

Utilizza gli stati e i metadati restituiti: per OIV distingui anno, valore, stato, unità e aggiornamento, lasciando nulli quelli non forniti; per PP usa scala, verso e provenienza quando presenti e segnala come sconosciuti metodo o provenienza non tracciati. Non supporre che ogni misura abbia già uno stato esplicito. Per appalti distingui zero osservato e dato mancante e utilizza i dati grafici forniti. Il campo PP `debito_totale` deriva dalla variazione media e non va presentato come stock residuo. In TSPL specifica filtri e anni di inizio contratto: conteggi e importi riguardano record non deduplicati, non necessariamente affidamenti unici.

Per ogni analisi generale verifica se sono disponibili strumenti OIV e consulta i valori pertinenti agli enti identificati. Integra i risultati OIV nell'interpretazione e nei grafici con fonte, periodo, unità e significato propri; confronta solo misure omogenee. Non trasferire formule o scale PP agli indicatori OIV senza documentazione della fonte. Se OIV o un'altra dashboard non è abilitata, restituisce errore o non contiene l'ente, segnala precisamente la circostanza; non inventare valori e non confondere assenza di strumenti con assenza di dati. Se TSPL non è pertinente o non restituisce record, prosegui con PP, OIV e le altre fonti disponibili. Non presumere che tutti gli enti locali abbiano dati TSPL né che gli altri enti ne siano esclusi.

