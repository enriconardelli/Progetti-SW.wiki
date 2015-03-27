# Introduzione
L'obiettivo è realizzare un'applicazione Eiffel che legge la specifica di una Statecharts ed esegue gli eventi passati ad essa.  
Nella versione 0 di tale applicazione modelliamo StateCharts che sono di semplicemente automi a stati finiti (FSA) cioè senza gerarchia e senza parallelismo.  
Non rappresentiamo la storia, né i connettori.  
Nota: _bisogna approfondire il discorso di stati iniziali (default) e finali, al momento assumiamo che il primo stato è lo stato iniziale e l'ultimo stato e lo stato finale_.  
La SC viene rappresentata da un file XML scritto secondo il formato di SCXML
Eventi, condizioni e azioni sono semplici stringhe alfanumeriche, senza alcun operatore logico di combinazione o modifica. Le condizioni rappresentano valori booleani. Le azioni sono atomiche (si stampa la stringa) oppure assegnazione a condizioni di vero/falso. 
Gli eventi che vengono letti dalla SC per determinare la sua evoluzione sono rappresentati in un file testuale eventi.txt, uno per riga.
 

# Formato del file che rappresenta la SC
I tag ammessi sono:
- scxml
  - datamodel
    - data
- state
  - transition
- final

In datamodel si rappresentano le condizioni.
Gli attributi ammessi sono (+ obbligatorio):
- scxml
  - +xmlns
  - +version
  - initial (se assente il primo elemento state presente nel file è lo stato iniziale)
- data
  - +id
  - +expr
- state
  - +id
- transition
  - event
  - condition
  - target
- final
  - +id

# Specifica delle classi

Le classi sono descritte nel seguito (- attributo, * feature)

## STATO
### attributi
- id: STRING  
- iniziale: BOOLEAN ???non serve???  
- finale: BOOLEAN  
- transizioni: ARRAY<TRANSIZIONE>  

### features
* *determinismo* (evento_corrente: STRING): BOOLEAN  
-- ritorna vero se con evento_corrente è attivabile nella configurazione corrente al più 1 transizione  
-- ritorna falso se con evento_corrente sono attivabili nella configurazione corrente almeno 2 transizioni  

* *target* (evento_corrente: STRING): STATO  
**require** *determinismo*(evento_corrente)  
-- ritorna Void se con evento_corrente nella configurazione corrente non è attivabile alcuna transizione  
-- ritorna lo stato a cui porta l'unica transizione attivabile nella configurazione corrente con evento_corrente

## TRANSIZIONE
### attributi
- evento: STRING
- condizione: STRING
- azione: AZIONE
- target: STATO

## deferred AZIONE
### attributi
- id: STRING

## ASSEGNAZIONE
_inherit_ AZIONE
### attributi
- condizione: STRING
- valore: BOOLEAN

## FITTIZIA
_inherit_ AZIONE

## CONFIGURAZIONE
### attributi
- stato_corrente: STATO
- condizioni: HASH_TABLE<STRING,BOOLEAN>
### feature
* *chiusura*
-- assicura che stato_corrente sia uno stato stabile, eseguendo tutte le transizioni  
-- che nella configurazione corrente non hanno bisogno di eventi per scattare  