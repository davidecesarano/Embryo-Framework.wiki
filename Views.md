Le _view_ rappresentano il componente di Embryo che si occupa di definire la struttura delle pagine HTML e dei dati che verranno serviti agli utenti. 
* [Definizione](#definizione)
* [Creare una vista](#creare-una-vista)
* [Accesso ai dati](#accesso-ai-dati)
* [Templating](#templating)
* Widgets

***

### Definizione
I file delle _view_ sono contenuti in una sottocartella della directory **app/templates** definita attraverso le [Configurazioni](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#applicazione).

```php
return [
        
    'app' => [
            
        //...

        /**
         * Temi
         */
        'template' => [
            'public' => 'default',
            'admin'  => 'default'
        ],
        
        //...
    
    ];
```

```
app/templates
  /public
    /default
      /assets
      /views
        /footer.php
        /header.php
        /index.php
        /page.php
        /...
    /template-2
      /assets
      /views
        /footer.php
        /header.php
        /index.php
        /page.php
        /...
```

### Creare una vista
Le _view_ vengono create nei _controller_ una volta impostata la logica di business dell'applicazione. Ciò è possibile utilizzando il metodo `loadView()` della classe `Core\Controller`: il file verrà automaticamente richiamato dalla sottocartella indicata come tema dell'applicazione.

```php
public function viewById($id){

    //...
    $this->loadView('page');

}       
```

### Accesso ai dati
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

### Templating
Per includere un file php nel template (ad es. header, footer e sidebar) è possibile utilizzare il metodo `template_part()`.

**header.php**
```html
<html>
    <head>
        <title><?php echo $title; ?></title>
    </head>
```
**page.php**
```html
<?php $this->template_part('header'); ?>
    <body>
        <p>Benvenuto, sei nella pagina <?php echo $title; ?></p>
    </body>
</html>
```