I middleware rappresentano dei componenti della applicazione web che fungono da filtri per le chiamate HTTP in entrata. Possono essere usati per esempio per gestire l'autenticazione, ridirigendo l’utente ad una pagina di errore nel caso cercasse di accedere ad una risorsa privata.

`$router->get('admin', ['middleware' => 'Auth', 'Admin@index']);`

## 1 - Definizione

I middleware dell'applicazione sono contenuti nella directory **app/middleware**. 