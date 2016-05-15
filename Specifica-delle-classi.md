Le classi sono le seguenti:
***
### CONFIGURAZIONE
Questa classe è il cuore del progetto e rappresenta la state chart 
#### Attributi

	stato_corrente: STATO

	stato_iniziale: STATO

	stati: HASH_TABLE [STATO, STRING]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più

	condizioni: HASH_TABLE [BOOLEAN, STRING]
			-- serve durante l'istanziazione iniziale di stati, transizione e configurazione
			-- una volta che è terminata non serve più
#### Feature di creazione

	make (albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT)
		do
			create stato_iniziale.make_empty
			stato_iniziale.set_final
			create stati.make (1)
			create condizioni.make (1)
			crea_stati_e_condizioni (albero)
			stato_corrente := stato_iniziale
		end

#### Feature di evoluzione
* La feature _evolvi_SC_ serve per far percorrere alla SC la sequenza di stati determinata dagli eventi nel file _eventi.txt_

richiama la feature

               * esegui_azioni (evento_corrente: STRING)

#### Features di istanziazione  e inizializzazione

* crea_stati_e_condizioni (albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT)
-- riempie le hashtable degli stati e delle condizioni
-- inizializza ogni stato con le sue transizioni con eventi ed azioni 
    
 richiama:

  1) istanzia_stati_e_condizioni (lis_el: LIST [XML_ELEMENT])
   -- istanzia nella SC gli stati presenti in <state> e le condizioni presenti in  \<datamodel>
                 
  che a sua volta richiama:   
 
        * istanzia_condizioni (lis_data: LIST [XML_ELEMENT])
        -- istanzia nella SC le condizioni presenti in \<datamodel\>.
 

        
 2) imposta_stato_iniziale (radice: XML_ELEMENT)
       



 3) inizializza_stati (lis_el: LIST [XML_ELEMENT])
-- assegna agli stati presenti nella SC le transizioni con eventi e azioni

      che richiama:
               
      * riempi_stato (id_stato: STRING; element: XML_ELEMENT)

       che a sua volta invoca:

                 * assegnazione_azioni (assign_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
                 * assegnazione_evento (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)
                 * assegnazione_condizione (transition_list: LIST [XML_ELEMENT]; transizione: TRANSIZIONE)





* stato_stabile  
-- assicura che stato_corrente sia uno stato stabile, eseguendo tutte le transizioni  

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
