Le classi sono le seguenti:
***
### [CONFIGURAZIONE](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/configurazione.e)
Viene descritta nella [sua pagina](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-Configurazione)

***
### [STATO](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/stato.e)

Viene descritta nella [sua pagina](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-STATO)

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
