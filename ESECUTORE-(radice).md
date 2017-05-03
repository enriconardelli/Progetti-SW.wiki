La classe radice (ESECUTORE) dell'applicazione ha gli attributi per rappresentare la SC letta e la SC in esecuzione. Questo è [il suo codice](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/esecutore.e).

#### Feature radice 
La feature di creazione di ESECUTORE
- legge file SCXML facendone il parsing e creando l'_albero_ che rappresenta la struttura XML
- legge gli eventi dal file con cui si forniscono gli eventi all'esecutore e li rappresenta in un ARRAY _eventi_
- crea la SC come istanza di [CONFIGURAZIONE](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-CONFIGURAZIONE) sulla base dell'albero creato
- avvia l'evoluzione della SC con l'ARRAY _eventi_

#### Altre features
- acquisisci eventi
- verifica eventi
- crea albero



