Le _view_ rappresentano il componente di Embryo che si occupa di definire la struttura delle pagine HTML e dei dati che verranno serviti agli utenti. 
* [Definizione](#definizione)
* [Creare una vista](#creare-una-vista)
* [Accesso ai dati](#accesso-ai-dati)
* [Includere un file php](#includere-un-file-php)

***

### Definizione
I file delle _view_ sono contenuti, di default, nella cartella **app/templates/default/views**.

```
- app
  - templates
    - public
      - default
        - assets
        - views
          - 404.php          
          - footer.php
          - header.php
          - home.php
```

### Creare una vista
Le _view_ vengono create nei _controller_ una volta impostata la logica di business dell'applicazione. Ciò è possibile utilizzando il metodo `loadView()` della classe `Core\Controller`: il file verrà automaticamente richiamato dalla sottocartella indicata come tema dell'applicazione.

```php
public function viewById($id){

    //...
    $this->loadView('example');

}       
```

### Accesso ai dati
Attraverso l'oggetto `$this->view` è possibile definire delle variabili visualizzabili nel template.

```php
public function viewById($id){

    //...
    $this->view->title = 'Page Title';
    $this->loadView('example');

}       
```

La variabile `$title` potrà essere utilizzata nel file **example.php** in questo modo:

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

### Includere un file php
Per includere un file php nel template (ad es. header, footer e sidebar) è possibile utilizzare il metodo `template_part()` della classe `Core\View`.

**header.php**
```html
<html>
    <head>
        <title><?php echo $title; ?></title>
    </head>
```
**example.php**
```html
<?php $this->template_part('header'); ?>
    <body>
        <p>Benvenuto, sei nella pagina <?php echo $title; ?></p>
    </body>
</html>
```