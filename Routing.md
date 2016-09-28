I _route_ dell'applicazione sono definiti all'interno del file `app/core/App.php`.

## Definire un route

Per definire un _route_ si utilizza l'oggetto `$router`. L'URI del route può invocare un _controller_ o una _closure_.

### Closure

```
$router->get('foo', function(){
    echo 'Hello World!';
});
```

### Controller

`$router->get('pages', 'Page@listAll');`