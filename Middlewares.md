I middleware rappresentano dei componenti della applicazione web che fungono da filtri per le chiamate HTTP in entrata. Possono essere usati per esempio per gestire l'autenticazione, ridirigendo l’utente ad una pagina di errore nel caso cercasse di accedere ad una risorsa privata.

I middleware sono definiti nei [_routes_](Routing) dell'applicazione:

`$router->get('admin', ['middleware' => 'Auth', 'Admin@index']);`

I middleware dell'applicazione sono contenuti nella directory **app/middleware**. 

```
<?php namespace Middleware;

    use Helpers\Session;
    class Auth {

        public function index(){
            return (Session::get('logged') ? true : false;
        }

    }

?>
```

Se si desidera assegnare un middleware a delle _routes_ è necessario definirlo nella classe [[Config]] mediante il metodo `middleware()`.

```
$this->middleware(array(
    'Auth' => 'Auth@index',
    'Token' => 'Token@index',
    ...
));
```