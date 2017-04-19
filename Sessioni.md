* [Configurazioni](#configurazioni)
* [Driver](#driver)
* Utilizzo

***

### Configurazioni
Attraverso le [Configurazioni](Configurazioni#Session) è possibile definire la modalità di gestione delle sessioni:
* *driver*. Definisce il [driver](#driver) di gestione.
* *name*. Definisce il nome della sessione.
* *timelife*. Definisce la durata in secondi della sessione.
* *table*. Definisce il nome della tabella del database in cui salvare i dati della sessione.

### Driver
Definisce la modalità di memorizzazione dei dati della sessione:
* *files*. La sessione viene salvata in un file nella cartella **app/storage/sessions/**.
* *database*. La sessione viene salvata nella tabella del database indicata nelle configurazioni.

### Utilizzo