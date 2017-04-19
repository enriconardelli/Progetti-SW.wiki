Le classi sono le seguenti:
***
### [CONFIGURAZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e)
Viene descritta nella [sua pagina](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-Configurazione)

***
### [STATO](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stato.e)

Un'istanza di questa classe rappresenta completamente uno stato della SC. In particolare rappresenta tutte le sue transizioni uscenti mediante un array di [TRANSIZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/transizione.e)

#### comandi
* creazione
* modifica attributi

#### query
(fanno tutte riferimento all'evento_corrente nella configurazione corrente)
*  numero di transizioni attivabili
*  numero di transizioni attivabili nel caso in cui non ci sia un evento_corrente
*  se la transizione corrente è attivabile
*  stato a cui porta l'unica transizione attivabile
*  stato a cui porta l'unica transizione attivabile nel caso in cui non ci sia un evento_corrente

NB query di cui non è chiaro l'utilizzo
* restituisce la transizione di indice più alto che ha come evento l'argomento (perché solo quella di indice più alto??)
* restituisce un array di stringhe che sono gli eventi delle transizioni di indice corrispondente (se però le ultime transizioni sono senza evento l'array è più corto??)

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
