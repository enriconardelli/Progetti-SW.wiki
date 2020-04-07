Questa classe è il cuore del progetto: rappresenta la state chart e ne gestisce l'evoluzione.
Questo è [il suo codice](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e).

La SC viene rappresentata mediante una serie di istanze di [STATO](https://github.com/enriconardelli/Progetti-SW/wiki/STATO) che sono connesse attraverso le varie istanze di [TRANSIZIONE](https://github.com/enriconardelli/Progetti-SW/wiki/TRANSIZIONE) ognuna delle quali rappresenta una transizione uscente dallo stato.

#### Attributi
* La tabella hash che rappresenta gli stati
* La tabella hash che rappresenta le condizioni

#### Feature di creazione

* La feature di creazione _make_ dopo aver creato lo stato iniziale e l'albero che rappresenta la SC letta da file, crea gli attributi per rappresentare gli stati e le condizioni e poi li istanzia mediante _crea_stati_e_condizioni_ a partire dall'albero che rappresenta la SC.

#### Features di istanziazione  e inizializzazione

* _set_stato_corrente_

* _crea_albero_ legge file SCXML facendone il parsing e creando l'albero che rappresenta la struttura XML 

* _crea_stati_e_condizioni_ (prima riempie le hashtable degli stati e delle condizioni e poi inizializza ogni stato con le sue transizioni con eventi ed azioni). Richiama:  
  1. _istanzia_stati_e_condizioni_ (istanzia nella SC gli stati presenti in \<state> e le condizioni presenti in  \<datamodel>)  
  che a sua volta richiama _istanzia_condizioni_ (istanzia nella SC le condizioni presenti in \<datamodel\>)  
        
  2. _imposta_stato_iniziale_

  3. _inizializza_stati_ (assegna agli stati presenti nella SC le transizioni con eventi e azioni) che richiama _riempi_stato_ che a sua volta invoca:  
    ° _assegnazione_azioni_  
    ° _assegnazione_evento_  
    ° _assegnazione_condizione_  

#### Feature di evoluzione
* La feature _evolvi_SC_ serve per far percorrere alla SC la sequenza di stati determinata dagli eventi nel file di ingresso, richiamando la feature _esegui_azioni_

* _stabilizza_stato_  (assicura che stato_corrente sia uno stato stabile, eseguendo tutte le transizioni)