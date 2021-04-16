## Ora vi spiegherò cosa fanno i seguenti codici 

### Php:
Ci permette di aprire una porta seriale, questa porta serve a leggere una riga e controlla che ci sia tutto. Vengono rimossi i caratteri che non servono e alla fine prende la data del sistema

### Index.html:
Nel index.html viene fatto il recupero dei dati dal database del sistema.

### Doc:
Nel doc ci sono l'indicazioni per gestire il database, viene creato il database, utente e assegna dei privilegi. Comunica all'utente che vuole usare la  temperatura in db(temperature_db), dopo crea una tabella, dove registra le misure e infine lo fa vedere.

### Arduino
Arduino prende la temperatura tramite il LM35 in volt, fa la conversione e inizia una serie di condizioni ()
