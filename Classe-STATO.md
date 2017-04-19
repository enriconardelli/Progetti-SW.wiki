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