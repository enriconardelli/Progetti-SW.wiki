Le classi sono le seguenti:
***
### CONFIGURAZIONE

#### Attributi
	assegnazione_azioni (assign_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
			--viene richiamata in riempi_stato; assegna le azioni alla transizione

	assegnazione_condizione (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)

	assegnazione_evento (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)

	crea_stati_e_condizioni (albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT)
			--	riempie le hashtable degli stati e delle condizioni
			--	inizializza ogni stato con le sue transizioni con eventi ed azioni

	imposta_stato_iniziale (radice: XML_ELEMENT)

	inizializza_stati (lis_el: LIST [XML_ELEMENT])
			-- assegna agli stati presenti nella SC le transizioni con eventi e azioni

	istanzia_condizioni (lis_data: LIST [XML_ELEMENT])
			-- istanzia nella SC le condizioni presenti in <datamodel>

	istanzia_stati_e_condizioni (lis_el: LIST [XML_ELEMENT])
			-- istanzia nella SC gli stati presenti in <state> e le condizioni presenti in <datamodel>

	riempi_stato (id_stato: STRING_8; element: XML_ELEMENT)

	set_stato_corrente (uno_stato: STATO)
		require
			stato_corrente_not_void: stato_corrente /= Void

	stato_stabile
			-- assicura che stato_stabile sia uno stato stabile eseguendo tutte le transizioni
		require
			controllo_determinismo: stato_corrente.determinismo_senza_evento (condizioni)
	
feature --attributi

	condizioni: HASH_TABLE [BOOLEAN, STRING_8]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più

	stati: HASH_TABLE [STATO, STRING_8]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più

	stato_corrente: STATO

	stato_iniziale: STATO
			--	eventi: ARRAY [STRING]
			--			-- serve durante la lettura degli eventi dal file
	
feature --creazione

	make (albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT)
	
feature --evoluzione SC

	esegui_azioni (evento_corrente: STRING_8)

	evolvi_sc (eventi: ARRAY [STRING_8])
	
end -- class CONFIGURAZIONE


***
### STATO

#### Attributi
	transizioni: ARRAY [TRANSIZIONE]

	finale: BOOLEAN

	id: STRING

#### routines
*  *numero_transizioni_abilitate* (evento_corrente: STRING; hash_delle_condizioni: HASH_TABLE [BOOLEAN, STRING]): INTEGER
-- ritorna il numero di transizioni attivabili con evento_corrente nella configurazione corrente

* *target* (evento_corrente: STRING): STATO  
-- ritorna Void se con evento_corrente nella configurazione corrente non è attivabile alcuna transizione  
-- ritorna lo stato a cui porta l'unica transizione attivabile nella configurazione corrente con evento_corrente

* *get_transition* (evento_corrente: STRING): TRANSIZIONE


***

### TRANSIZIONE

#### Attributi

	evento: detachable STRING

	condizione: detachable STRING

	azioni: ARRAY [AZIONE]

	target: STATO

***

### deferred AZIONE
#### Feature 

    action(condizioni:  HASH_TABLE [BOOLEAN, STRING])

***

### ASSEGNAZIONE

#### Attributi

	condizione: STRING

	valore: BOOLEAN

***
### STAMPA

#### Attributi


	testo: STRING


***
