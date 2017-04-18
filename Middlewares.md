I *middleware* rappresentano dei componenti della applicazione web che fungono da filtri per le chiamate HTTP in entrata. Possono essere usati per esempio per gestire l'autenticazione, ridirigendo l'utente ad una pagina di errore nel caso cercasse di accedere ad una risorsa privata.

* [Definizione](#definizione)
* [Creare un *middleware*](#creare-un-middleware)
* [Metodi](#metodi)
* [Parametro](#parametro)

### Definizione
I *middleware* sono definiti nelle [Configurazioni](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#middlewares) e invocati nelle [_routes_](https://github.com/davidecesarano/Embryo-Framework/wiki/Routing#middleware) dell'applicazione.

```php 
return [ 
        
    'middlewares' => [
        'Auth' => 'Auth@index'
    ]
        
];
```

```php
$router->get('admin', ['middleware' => 'Auth', 'Auth@index']);
```

Il *controller* `Auth` e l'action `index` saranno eseguiti dopo l'esecuzione del *middleware* `Auth` il cui metodo della classe, in questo caso, è `index`.

### Creare un middleware
I *middleware* dell'applicazione sono contenuti nella directory **app/middleware**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

```php
<?php 
   
    namespace Middleware;

    use Helpers\Session;

    class Auth {

        /**
         * Ritorna true se la sessione 'logged' esiste
         * altrimenti genera un errore 403.
         */
        public function index(){

            if(Session::exists('logged')){
                return true;
            }else{
                Error::get403('Non hai i permessi per accedere a questo contenuto!');
            }

        }

    }

?>
```

### Metodi
E' possibile definire più metodi del *middleware* attraverso la sintassi **NomeClasse.NomeMetodo**.

```php 
return [ 
        
    'middlewares' => [
        'Auth'       => 'Auth@index',
        'Auth.admin' => 'Auth@admin'
    ]
        
];
```

```php
$router->get('admin', ['middleware' => 'Auth.admin', 'Auth@admin']);
```

In questo caso, prima dell'esecuzione della classe `Auth` e dell'action `admin`, verrà eseguito il *middleware* la cui classe è `Auth` e il cui metodo è `admin`.

```php 
<?php 
   
    namespace Middleware;

    use Helpers\Session;

    class Auth {
       
        /**
         * Ritorna true se la sessione 'admin' esiste
         * altrimenti genera un errore 403.
         */
        public function admin(){

            if(Session::exists('admin')){
                return true;
            }else{
                Error::get403('Non hai i permessi per accedere a questo contenuto!');
            }

        }

    }

?>
```
### Parametro
E' possibile passare un parametro al *middleware* attraverso la sintassi **NomeClasse:Parametro**.

```php 
return [ 
        
    'middlewares' => [
        'User:name' => 'Test@index'
    ]
        
];
```

```php
$router->get('user', ['middleware' => 'User:username', 'User@index']);
```

```php 
<?php 
   
    namespace Middleware;

    use Helpers\Session;

    class User {
       
        public function index($name){

            if($name == 'username'){
                return true;
            }else{
                return false;
            }

        }

    }

?>
```