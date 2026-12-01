# Metodologia degli indicatori PP

Fonte: https://dashboard-put.anticorruzione.it/dashboard_pp.html, sezione «Metodologia di calcolo degli indicatori – dettaglio tecnico», consultata il 1 dicembre 2026. Questa è la metodologia generale pubblicata dalla dashboard: non attribuire a un singolo valore un proxy o una provenienza specifica se l'MCP non la identifica. Presentare i valori MCP come restituiti, senza ricalcolarli o arrotondarli secondo lo pseudocodice della pagina.

## Efficienza

La gerarchia dichiarata è: valore ufficiale `indice_efficienza`; proxy per dipendente `(entrate_medie / PERSONALE) / (SPESA_TOTALE / PERSONALE)`; proxy finanziario `entrate_medie / SPESA_TOTALE`; proxy appalti `entrate_medie / importo_appalti_media`; infine media di categoria. Per il proxy appalti, usato quando il personale è zero o mancante, la pagina descrive una trasformazione `ln(1 + proxy)` prima della normalizzazione e l'uso della media degli anni attivi se disponibile. Il proxy finanziario è descritto anche come utilizzabile quando manca il personale. La dashboard interpreta un indice più alto come maggiore efficienza relativa.

## Sostenibilità

La gerarchia è: valore ufficiale `indice_sostenibilita`, proxy locale, media di categoria. Il proxy locale è `1 - |variazione_media_debito| / entrate_medie`, normalizzato rispetto alla categoria. Misura l'equilibrio tra dinamica del debito ed entrate correnti; usa il valore assoluto della variazione e non misura direttamente lo stock di debito residuo.

## Rischio e resilienza

Il valore di rischio ufficiale `indice_rischio` ha priorità; altrimenti si ricorre alle componenti e, infine, alla media di categoria. Le componenti descritte sono il rischio finanziario `|variazione_media_debito| / entrate_medie` e il rischio organizzativo rappresentato dal tasso di cessazione del personale. Le componenti sono normalizzate su 0–1 con percentili 5–95 e mediate; se ne manca una, si usa quella disponibile. La pagina descrive `rischio_finale = round(media * 100)` e `resilienza = 100 - rischio_finale`. Per il rischio un valore minore è più favorevole; per la resilienza è il contrario.

## Normalizzazione e confronti

La pagina descrive una normalizzazione lineare rispetto al 5° e 95° percentile dei valori dei pari: `(valore - q5) / (q95 - q5)`, limitata a 0–1 e moltiplicata per 100. Se i limiti coincidono si pone il massimo uguale al minimo più uno; con pochi pari si usa il minimo-massimo standard. La media di categoria è indicata come ultimo ripiego, riferita a enti simili per tipologia e dimensione. La dashboard raccomanda di confrontare gli indici tra enti della stessa categoria. Una misura normalizzata è relativa ai pari, non una percentuale di obiettivo raggiunto.

