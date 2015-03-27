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

[Specifica delle classi](https://github.com/enriconardelli/Progetti-SW/wiki/Specifica-delle-classi)