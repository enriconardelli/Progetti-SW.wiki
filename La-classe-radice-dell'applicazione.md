### ESECUTORE
La classe radice (ESECUTORE) dell'applicazione ha la struttura descritta nel seguito.

#### attributi
	state_chart: CONFIGURAZIONE

	eventi: ARRAY [STRING]

	albero: XML_CALLBACKS_NULL_FILTER_DOCUMENT

#### routines
La feature di creazione (_start_) di ESECUTORE
- legge file SCXML facendone il parsing e creando l'albero che rappresenta la struttura XML
- esegue l'evoluzione della SC richiamando la feature  letta sulla base degli eventi nel file _eventi.txt_
- crea la statechart e richiama la feature evolvi SC.



