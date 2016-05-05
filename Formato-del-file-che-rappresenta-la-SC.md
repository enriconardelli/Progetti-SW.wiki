Per l'interpretazione dei tag e degli attributi si fa riferimento al documento che descrive la [notazione SCXML per la rappresentazione di StateCharts usando XML](http://www.w3.org/TR/scxml/)

I tag ammessi sono:
- scxml
  - datamodel
    - data
- state
  - transition
    - assign
    - log
- final

In datamodel si rappresentano le condizioni (che sono booleane nella versione 0) ed i loro valori iniziali. 

Il tag 'assign' individua un'azione che assegna il valore di 'expr' alla condizione 'location'.  
Il tag 'log' individua un'azione che stampa sullo schermo il valore di 'expr'.
 
Gli attributi ammessi sono (+ obbligatorio):
- scxml
  - +xmlns
  - +version
  - initial (se assente, il primo elemento state presente nel file è lo stato iniziale)
- data
  - +id
  - +expr
- state
  - +id
- transition
  - event
  - condition
  - +target
- assign
  - +location
  - +expr
- log
  - +expr
- final
  - +id