Le classi sono le seguenti:
***
### [CONFIGURAZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e)
Viene descritta nella [sua pagina](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-Configurazione)

***
### [STATO](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stato.e)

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
