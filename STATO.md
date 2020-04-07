Un'istanza di questa classe rappresenta completamente uno stato della SC. Questo è [il suo codice](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stato.e).

Uno stato rappresenta tutte le sue transizioni uscenti mediante un array di istanze di [TRANSIZIONE](https://github.com/enriconardelli/Progetti-SW/wiki/TRANSIZIONE).

#### comandi
* creazione
* modifica attributi

#### query
(fanno tutte riferimento all'evento_corrente nella configurazione corrente, ma valgono anche nel caso in cui ci sia una transizione senza evento)
*  _numero_transizioni_abilitate_ ritorna il numero di transizioni attivabili 
*  _attivabile_  verifica che la transizione di indice passato come argomento sia attivabile
*  _target_ rappresenta lo stato a cui porta l'unica transizione attivabile

NB query di cui non è chiaro l'utilizzo
* _get_transition_ restituisce la transizione di indice più alto che ha come evento l'argomento (perché solo quella di indice più alto??)
