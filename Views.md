Le _view_ rappresentano il componente di Embryo che si occupa di definire la struttura delle pagine HTML e dei dati che verranno serviti agli utenti. I file delle _view_ sono contenuti in una sottocartella della directory **app/templates** definita attraverso le [[Configurazioni]].

Le _view_ vengono definite nei _controller_ una volta impostata la logica di business dell'applicazione: ciò avviene con il metodo `loadView()`: il file verrà automaticamente richiamato dalla sottocartella indicata come tema dell'applicazione (non è necessario indicare l'estensione del file da richiamare).

```php
public function viewById($id){

    //...
    $this->loadView('page');

}       
```

Attraverso l'oggetto `$this->view` è possibile definire delle variabili visualizzabili nel template.

```php
public function viewById($id){

    //...
    $this->view->title = 'Page Title';
    $this->loadView('page');

}       
```

La variabile `$title` potrà essere utilizzata nel file **page.php** in questo modo:

```html
<html>
    <head>
        <title><?php echo $title; ?></title>
    </head>
    <body>
        <p>Benvenuto, sei nella pagina <?php echo $title; ?></p>
    </body>
</html>
```

