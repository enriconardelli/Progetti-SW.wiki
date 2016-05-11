### ESECUTORE
La classe radice (ESECUTORE) dell'applicazione ha la struttura descritta nel seguito.

#### attributi
	state_chart: CONFIGURAZIONE

	eventi: ARRAY [STRING]

	albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT

#### routines
La feature di creazione (_start_) di ESECUTORE
- legge file SCXML facendone il parsing e creando l'albero che rappresenta la struttura XML
- legge gli eventi nel file eventi.txt
- crea la state chart passando l'albero e gli eventi 
- esegue l'evoluzione della SC richiamando la feature evolvi_SC di configuratore (state chart)


#### altre features
- acquisisci eventi
- crea albero
 



