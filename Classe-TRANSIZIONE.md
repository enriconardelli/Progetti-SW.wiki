Un'istanza di questa classe rappresenta completamente una transizione di uno [STATO](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-STATO). Questo è [il suo codice](https://github.com/enriconardelli/Progetti-SW/blob/master/SC_XML_fs_0/transizione.e).

La rappresentazione della transizione è in termini di:
- evento (ne può avere uno solo)
- condizioni (ne può avere una sola)
- azioni (un array di istanze di [AZIONE](https://github.com/enriconardelli/Progetti-SW/wiki/Classe-AZIONE))
- stato di arrivo.