Le classi sono le seguenti


***
### STATO
#### Attributi
	transizioni: ARRAY [TRANSIZIONE]

	finale: BOOLEAN

	id: STRING

#### routines
* *determinismo* (evento_corrente: STRING): BOOLEAN  
-- ritorna vero se con evento_corrente è attivabile nella configurazione corrente al più 1 transizione  
-- ritorna falso se con evento_corrente sono attivabili nella configurazione corrente almeno 2 transizioni  

* *target* (evento_corrente: STRING): STATO  
**require** *determinismo* (evento_corrente)  
-- ritorna Void se con evento_corrente nella configurazione corrente non è attivabile alcuna transizione  
-- ritorna lo stato a cui porta l'unica transizione attivabile nella configurazione corrente con evento_corrente

***
### TRANSIZIONE
#### Attributi
	evento: detachable STRING

	condizione: detachable STRING

	stampa_log: STAMPA

	assegnazione: detachable ASSEGNAZIONE

	target: STATO
***

### deferred AZIONE
#### Attributi
-- al momento non ci sono attributi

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
### CONFIGURAZIONE
#### Attributi

	stato_corrente: STATO

	stato_iniziale: STATO

	eventi: ARRAY [STRING]
			-- serve durante la lettura degli eventi dal file

	stati: HASH_TABLE [STATO, STRING]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più

	condizioni: HASH_TABLE [BOOLEAN, STRING]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più


#### feature
* La feature _evolvi_SC_ serve per far percorrere alla SC la sequenza di stati determinata dagli eventi nel file _eventi.txt_

* esegui_azioni (evento_corrente: STRING)

#### routines
* set_stato_corrente (uno_stato: STATO)
* istanzia_condizioni (lis_data: LIST [XML_ELEMENT])
-- istanzia nella SC le condizioni presenti in <datamodel>
* istanzia_stati_e_condizioni (lis_el: LIST [XML_ELEMENT])
-- istanzia nella SC gli stati presenti in <state> e le condizioni presenti in <datamodel>
* inizializza_stati (lis_el: LIST [XML_ELEMENT])
-- assegna agli stati presenti nella SC le transizioni con eventi e azioni
* imposta_stato_iniziale (radice: XML_ELEMENT)
* crea_stati_e_condizioni (albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT)
-- riempie le hashtable degli stati e delle condizioni
-- inizializza ogni stato con le sue transizioni con eventi ed azioni
* assegnazione_azioni (assign_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
--viene richiamata in riempi_stato; assegna le azioni alla transizione
* assegnazione_eventi (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
* assegnazione_condizione (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
* *riempi_stato (id_stato: STRING; element: XML_ELEMENT)*
* *stato_stabile*  
-- assicura che stato_corrente sia uno stato stabile, eseguendo tutte le transizioni  
