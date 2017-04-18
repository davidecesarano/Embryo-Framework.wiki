Il processo di _routing_ (rotte) delle richieste è composto da una serie di operazioni che permettono ad Embryo di interpretare una richiesta HTTP in modo da associarvi l'esecuzione di una _closure_ (funzione anonima) o di un _controller_ (classe).
* [Definizione](#definizione)
* [Metodi](#metodi)
* [Parametri](#parametri)
* [Middleware](#middleware)
* [Gruppi](#gruppi)

***

### Definizione

Le rotte (*routes*) dell'applicazione sono definite nel file **app/Routes.php** attraverso l'oggetto `$router`. 

```php
    use Core\Router;

    // router
    $router = new Router;

    // esempio di esecuzione di una closure
    $router->get('foo', function(){
        echo 'Hello World!';
    });

    // esempio di esecuzione di un controller:
    $router->get('pages', 'Page@listAll');

    // esecuzione rotte
    $router->execute();

?>
```

### Metodi

Il _router_ consente di identificare non solo la URI ma anche il metodo che il client deve utilizzare per poter eseguire la richiesta. I metodi sono cinque: 
1. *get()*. Metodo della richiesta di tipo **GET**.
2. *post()*. Metodo della richiesta di tipo **POST**.
3. *ajaxGet()*. Metodo della richiesta di tipo **GET** e **Ajax**.
4. *ajaxPost()*. Metodo della richiesta di tipo **POST** e **Ajax**.
5. *any()*. Qualsiasi tipologia di metodo della richiesta.

```php
/**
 * $_SERVER["REQUEST_METHOD"] == GET
 */
$router->get('foo', function(){
    echo 'Hello World!';
});

/**
 * $_SERVER["REQUEST_METHOD"] == POST
 */
$router->get('contact', 'Contact@send');

/**
 * $_SERVER["REQUEST_METHOD"] == GET
 * $_SERVER['HTTP_X_REQUESTED_WITH'] == xmlhttprequest
 */
$router->ajaxGet('contact', 'Contact@send');

/**
 * $_SERVER["REQUEST_METHOD"] == POST
 * $_SERVER['HTTP_X_REQUESTED_WITH'] == xmlhttprequest
 */
$router->ajaxPost('contact', 'Contact@ajaxSend');
```

### Parametri

Le URI delle rotte possono contenere dei parametri che possono essere passati dinamicamente al _controller_ o alla _closure_. I parametri sono due:

1. **:url** - Consentito l'utilizzo dei simboli contenuti nella seguente espressione regolare: **[A-Za-z0-9-\/_.]+**.
2. **:id** - Consentito l'utilizzo di soli numeri interi.

```php
// closure
$router->get('page/:id', function($id){
    echo $id;
});

// controller
$router->get('page/:id', 'Page@viewById');
```

Per quanto riguarda il __controller__ il parametro può essere richiamato nel metodo `viewById()` della classe `Page`.

```php
//...
public function viewById($id){
    echo $id;
}
//...
```

E' possibile utilizzare più parametri per una sola rotta.

```php
$router->get('post/:id/comments/:url', function($id, $url){
    // ...
});
```

### Middleware

E' possibile assegnare uno o più [middleware](https://github.com/davidecesarano/Embryo-Framework/wiki/Middlewares) ad una rotta.

```php
// closure
$router->get('foo', ['middleware' => 'Test', function(){
    //...
}]);

// controller
$router->get('foo', ['middleware' => 'Test', 'Foo@index']);

// più middleware:
$router->get('foo', ['middleware' => ['Test', 'Test_2'], 'Foo@index']);
```

### Gruppi

Il metodo `$router->group()` consente di impostare un **prefisso** e, eventualmente, uno o più **middleware** comuni a più rotte.

```php

// esempio utilizzo di un prefisso
$router->group('prefix', function() use($router){

    // example.com/prefix/foo
    $router->get('foo', 'Test@foo');
    
    //example.com/prefix/foo-2
    $router->get('foo-2', function(){
        //..
    });
});
```

Esempio di utilizzo di un middleware:

```php
$router->group('prefix', ['middleware' => 'Test'], function() use($router){
    $router->get('foo', 'Test@foo');
});
```

E' possible aggiungere al middleware di gruppo uno o più middleware della rotta singola.

```php
$router->group('prefix', ['middleware' => 'Test'], function() use($router){
    $router->get('foo', ['middleware' => 'Test.Two', 'Test@foo']);
});
```