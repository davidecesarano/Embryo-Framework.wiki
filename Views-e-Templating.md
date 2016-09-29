Le _views_ rappresentano il componente di Embryo che si occupa di definire la struttura delle pagine HTML e dei dati che verranno serviti agli utenti. I file delle _views_ sono contenuti in una sottocartella della directory **app/template** definita attraverso la classe `Config` nel file **app/core/Config.php**.

`$this->set('THEME', 'default');`

Le _views_ vengono definite all'interno dei `controller` una volta impostata la logica di business dell'applicazione. Ciò avviene mediante l'utilizzo del metodo `loadView()`. Il file verrà automaticamente ricercato e richiamato all'interno della sottocartella indicata come tema dell'applicazione. Non è necessario indicare l'estensione del file da richiamare.

```
public function viewById($id){

    //...
    $this->loadView('page');

}       
```

Attraverso l'oggetto `$this->view` è possibile definire delle variabili visualizzabili nel template.

```
public function viewById($id){

    //...
    $this->view->title = 'Page Title';
    $this->loadView('page');

}       
```

La variabile `$title` potrà essere utilizata nel file **page.php** in questo modo:

```
<html>
    <head>
        <title><?php echo $title; ?></title>
    </head>
    <body>
        <p>Benvenuto, sei nella pagina <?php echo $title; ?></p>
    </body>
</html>
```