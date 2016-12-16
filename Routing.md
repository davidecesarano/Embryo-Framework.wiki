* Definizione
* Metodi
* Parametri
* Middleware
* Gruppi

***

Il processo di _routing_ delle richieste è composto da una serie di operazioni che permettono ad Embryo di interpretare una richiesta HTTP in modo da associarvi l'esecuzione di una _closure_ o di un _controller_.

### Definizione

I _routes_ dell'applicazione sono definiti nel file **app/Routes.php**. 

```php
    use Core\Router;

    // router
    $router = new Router;

    // scrivere qui i routes dell'applicazione...

    // esecuzione routes
    $router->execute();

?>
```

Per definire un _route_ si utilizza l'oggetto `$router`.

```php
// esempio di esecuzione di una closure
$router->get('foo', function(){
    echo 'Hello World!';
});

// esempio di esecuzione di un controller:
$router->get('pages', 'Page@listAll');
```

### Metodi

Il _router_ consente di identificare non solo la URI ma anche il metodo che il client deve utilizzare per poter eseguire la richiesta. I metodi sono cinque: `get()`, `post()`, `ajaxGet()`, `ajaxPost()`, `any()`.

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

Le URI dei _routes_ possono contenere dei parametri che possono essere passati dinamicamente al _controller_ o alla _closure_. I parametri sono due:

1. **:url** - Consentito l'utilizzo di lettere, numeri e alcuni caratteri speciali. 
2. **:id** - Consentito l'utilizzo di soli numeri interi.

Esempio di esecuzione di una _closure_:

```php
$router->get('page/:id', function($id){
    echo $id;
});
```
Esempio di esecuzione di un _controller_:

`$router->get('page/:id', 'Page@viewById');`

Il parametro, in questo caso, può essere richiamato nel metodo `viewById()` del _controller_ Page.

```php
public function viewById($id){
    echo $id;
}
```

E' possibile utilizzare più parametri per un solo _route_.

```php
$router->get('post/:id/comments/:url', function($id, $url){
    // ...
});
```

### Middleware

E' possibile assegnare uno o più middleware ad un _route_.

Esempio di esecuzione di una _closure_:

```php
$router->get('foo', ['middleware' => 'Test', function(){
    //...
}]);
```

Esempio di esecuzione di un _controller_:

`php $router->get('foo', ['middleware' => 'Test', 'Foo@index']);`

Esempio di utilizzo con più middleware:

`$router->get('foo', ['middleware' => ['Test', 'Test_2'], 'Foo@index']);`

### Gruppi

Il metodo `$router->group()` consente di impostare un **prefisso** e, eventualmente, uno o più **middleware** comuni a più _route_.

Esempio di utilizzo di un prefisso:

```php
$router->group('prefix', function() use($router){
    $router->get('foo', 'Test@foo');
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

E' possible aggiungere al middleware di gruppo uno o più middleware del _route_ singolo.

```php
$router->group('prefix', ['middleware' => 'Test'], function() use($router){
    $router->get('foo', ['middleware' => 'Test.Two', 'Test@foo']);
});
```