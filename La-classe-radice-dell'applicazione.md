### [ESECUTORE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e)
La classe radice (ESECUTORE) dell'applicazione ha gli attributi per rappresentare la SC letta e la SC in esecuzione.

#### Feature radice 
La feature di creazione (_start_) di ESECUTORE
- legge file SCXML facendone il parsing e creando l'albero che rappresenta la struttura XML
- legge gli eventi nel file eventi.txt
- crea la state chart sulla base dell'albero creato
- avvia l'evoluzione della SC richiamando la feature evolvi_SC di CONFIGURAZIONE


#### Altre features
- acquisisci eventi
- verifica eventi
- crea albero



