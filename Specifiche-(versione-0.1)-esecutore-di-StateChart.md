

L'obiettivo è realizzare un'applicazione Eiffel che legga la specifica di una Statecharts ed esegua gli eventi passati ad essa.
Nella versione 0.1 di tale applicazione modelliamo StateCharts che sono semplicemente automi a stati finiti (FSA), cioè senza gerarchia e senza parallelismo.
Non rappresentiamo né la storia, né i connettori.

La SC viene rappresentata da un file XML scritto secondo il formato di SCXML. Ecco il [formato del file che rappresenta la SC](Formato-del-file-che-rappresenta-la-SC). Eventi e condizioni sono semplici stringhe alfanumeriche che NON includono il carattere '_blank_' e senza alcun operatore logico di combinazione o modifica.
Le condizioni rappresentano valori booleani.
Le azioni sono atomiche (si stampa la stringa) oppure assegnazione a condizioni di vero/falso. Possono essere presenti più azioni. Non consideriamo né gestiamo alcun evento predefinito o derivato. Lo stesso per condizioni e azioni. [Un esempio completo di file SCXML](Un-esempio-completo-di-file-con-SC)

L'evoluzione richiesta alla SC è determinata da un file testuale (TXT) sul quale ogni riga rappresenta gli eventi che accadono in quell'istante, separati da uno o più spazi.

I nomi dei files sono passati come argomento. Ad oggi (7 aprile 2020) non è implementata la gestione di più eventi su una stessa riga del file TXT di ingresso.

La precedente [versione 0](https://github.com/enriconardelli/Progetti-SW/wiki/Specifiche-(versione-0)-esecutore-di-StateCharts)