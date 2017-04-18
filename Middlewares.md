I middleware rappresentano dei componenti della applicazione web che fungono da filtri per le chiamate HTTP in entrata. Possono essere usati per esempio per gestire l'autenticazione, ridirigendo l’utente ad una pagina di errore nel caso cercasse di accedere ad una risorsa privata.

* Definizione
* Creare un middleware
* Parametri

### Definizione
I middleware sono definiti nelle [[Configurazioni]] e invocati nei [_routes_](Routing) dell'applicazione:

`$router->get('admin', ['middleware' => 'Auth', 'Auth@index']);`

### Creare un middleware
I middleware dell'applicazione sono contenuti nella directory **app/middleware**. 

```php
<?php namespace Middleware;

    use Helpers\Session;

    class Auth {

        public function index(){
            return (Session::get('logged') ? true : false;
        }

    }

?>
```

### Parametri