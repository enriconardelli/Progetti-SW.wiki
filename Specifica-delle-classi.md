Le classi sono le seguenti:
***
### [CONFIGURAZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e)
Viene descritta nella [sua pagina](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-Configurazione)

***
### [STATO](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stato.e)

Un'istanza di questa classe rappresenta completamente uno stato della SC. In particolare rappresenta tutte le sue transizioni uscenti (come definite nella SC letta).


#### routines
*  *numero_transizioni_abilitate* (evento_corrente: STRING; hash_delle_condizioni: HASH_TABLE [BOOLEAN, STRING]): INTEGER  
-- ritorna il numero di transizioni attivabili con evento_corrente nella configurazione corrente

* *target* (evento_corrente: STRING): STATO  
-- ritorna Void se con evento_corrente nella configurazione corrente non è attivabile alcuna transizione  
-- ritorna lo stato a cui porta l'unica transizione attivabile nella configurazione corrente con evento_corrente

* *get_transition* (evento_corrente: STRING): TRANSIZIONE


***

### [TRANSIZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/transizione.e)

#### Attributi

	evento: detachable STRING

	condizione: detachable STRING

	azioni: ARRAY [AZIONE]

	target: STATO

***

### deferred [AZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/azione.e)

La classe astratta le cui sottoclassi implementano le azioni possibili per le SC modellate

***

### [ASSEGNAZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/assegnazione.e)

#### Attributi

	condizione: STRING

	valore: BOOLEAN

***
### [STAMPA](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stampa.e)

La sottoclasse che implementa l'azione di stampa per una stringa passata come argomento

#### Attributi

         testo: STRING

***


***
