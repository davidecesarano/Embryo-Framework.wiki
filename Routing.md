I _route_ dell'applicazione sono definiti all'interno del file `app/core/App.php`.

## 1 - Definire un route

Per definire un _route_ si utilizza l'oggetto `$router`. L'URI del route può invocare un _controller_ o una _closure_.

### Closure

```
$router->get('foo', function(){
    echo 'Hello World!';
});
```

### Controller

`$router->get('pages', 'Page@listAll');`

## 2 - Metodi del router

Il router consente identificare non solo la URI ma anche il metodo che il client deve utilizzare per poter eseguire la richiesta.

### GET

`$router->get($uri, $callback);`

### POST

`$router->post($uri, $callback);`

### AJAX

`$router->ajaxGet($uri, $callback);`

`$router->ajaxPost($uri, $callback);`

### ANY

`$router->any($uri, $callback);`

## 3 - Parametri

Le URI dei routes possono contenere dei parametri che possono essere passati dinamicamente al _controller_ o alla _closure_. I filtri sono due:

1. **:url** - Consentito l'utilizzo di lettere, numeri e alcuni caratteri speciali. 
2. **:id** - Consentito l'utilizzo di soli numeri interi.

### Closure

```
$router->get('page/:id', function($id){
    echo $id;
});
```
### Controller

`$router->get('page/:id', 'Page@viewById');`

Il parametro, in questo caso, può essere richiamato nel metodo `viewById()` del _controller_ Page.

```
public function viewById($id){
    echo $id;
}
```

### Più parametri

E' possibile utilizzare più parametri per un solo route.

```
$router->get('post/:id/comments/:url', function($id, $url){
    // ...
});
```

## 4 - Middleware

E' possibile assegnare uno o più middleware ad un route.

### Closure

```
$router->get('foo', ['middleware' => 'Test', function(){
    //...
}]);
```

### Controller

`$router->get('foo', ['middleware' => 'Test', 'Foo@index']);`

### Più middleware

`$router->get('foo', ['middleware' => ['Test', 'Test_2'], 'Foo@index']);`

## 5 - Gruppi di route

Il metodo `$router->group()` consente di impostare un **prefisso** e, eventualmente, uno o più **middleware** comuni a più route.

### Prefisso

```
$router->group('prefix', function() use($router){
    $router->get('foo', 'Test@foo');
    $router->get('foo-2', function(){
        //..
    });
});
```

### Middleware

```
$router->group('prefix', ['middleware' => 'Test'], function() use($router){
    $router->get('foo', 'Test@foo');
});
```

E' possible aggiungere al middleware di gruppo uno o più middleware del route singolo.

```
$router->group('prefix', ['middleware' => 'Test'], function() use($router){
    $router->get('foo', ['middleware' => 'Test.Two', 'Test@foo']);
});
```

## 6 - Namespace

## 7 - Esempio

L'applicazione prevede:
* Home Page.
* Pagina 'About Us'.
* Pagina 'Contacts' nella quale è presente un form per inviare una richiesta di informazioni.
* Pagina 'Users' con l'elenco di tutti gli utenti registrati al sito.
* Pagina 'User' in cui sono contenute le informazioni dell'utente; tali informazioni sono prelevate da un database mysql attraverso l'id dell'utente.

```
// home page
$router->get('', 'Page@index');

// about us
$router->get('about-us', 'Page@about_us');

// contacts
$router->get('contacts', 'Page@contacts');

// form contacts
$router->ajaxPost('contacts/send', 'Page@contacts_send');

// users
$router->get('users', 'User@listAll');

// user
$router->get('user/:id', 'User@viewById');
```
