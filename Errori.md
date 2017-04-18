* [Configurazione](#configurazione)
* [Ambiente di Sviluppo](#ambiente-di-sviluppo)
* [Logs](#logs)

***

### Configurazione
Attraverso le [Configurazioni](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#errori) è possibile definire la modalità di gestione e di visualizzazione degli errori:
* *send_email*. Se settato a `1` invia un'email del primo errore giornaliero.
* *send_email_to*. L'indirizzo di posta elettronica del destinatario dell'email contenente il primo errore.
* *display*. Se settato a `0` mostra un generico messaggio "Si è verificato un errore!".
* *debug*. Definisce l'[ambiente di sviluppo](#ambiente-di-sviluppo).

### Ambiente di Sviluppo
La gestione e la visualizzazione degli errori e delle eccezioni dipende principalmente dalla tipologia dell'ambiente di sviluppo scelto. Embryo prevede due modalità:
* **Production**. In questa modalità ad ogni errore ed eccezione si visualizzerà il messaggio: **Si è verificato un errore**.
* **Development**. In questa modalità ad ogni errore ed eccezione si visualizzerà l'errore (o l'eccezione) prodotto.

### Logs
Gli errori giornalieri sono registrati in un file di log del tipo *log_YYYY_mm_dd* nella cartella **app/storage/logs**.