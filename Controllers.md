Un _controller_ interpreta i dati in input provenienti dall'utente rimappandoli in comandi che sono inviati al modello ed eventualmente alla vista per effettuare le opportune variazioni. In altre parole è uno script associato ad una determinata azione (URI) che carica i modelli appropriati e renderizza il risultato sulla vista corretta.

Un _controller_ è una semplice classe che presenta diversi metodi pubblici. Ciascuno di questi ultimi viene associato ad una URI e ad un metodo HTTP. Per associare una URI ad un determinato _controller_ si usa la sintassi `NomeClasse@nomeMetodo`, dove `NomeClasse` è il nome della classe del _controller_ e `nomeMetodo` è il metodo della classe. La URI può contenere un parametro dinamico (di tipo :url o di tipo :id) da passare al metodo del _controller_.

`$router->get('page/:id', 'Page@viewById');`

I _controllers_ dell'applicazione sono contenuti nella directory **app/controllers**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

Un _controller_ estende la classe `Core\Controller` di base. 

```php
<?php namespace Controllers;

    use Core\Controller;

    class Page extends Controller {
        //...
    }

?>
```
Attraverso il metodo `__construct()` del _controller_ è possibile ereditare dalla classe `Core\Controller`:

* il metodo `loadModel()` per il caricamento di un modello;
* il metodo `loadView()` per l'utilizzo di una vista;
* il metodo `loadError404()` per generare un errore 404;
* l'oggetto `$view` per passare delle variabili utilizzabili nel template.

### Esempio
Supponiamo di voler estrapolare da un database MySQL le informazioni relative ad una pagina attraverso il suo id (nel nostro caso con valore 1). L'utente, dunque, esegue una richiesta all'URL _http://www.example.com/page/1_. Nel file **app/Routes.php** definiamo il _route_ `$router->get('page/:id', 'Page@viewById');`. Digitando l'url **www.mywebsite.com/page/1** stiamo chiedendo al sistema di invocare il metodo `viewById` del _controller_ `Page`. 

```php
<?php namespace Controllers;

    use Core\Controller;

    class Page extends Controller {

        public function __construct(){
            parent::__construct();
        }

        public function viewById($id){

            $this->loadModel('page');
            $this->view->page = $this->page_model->viewById($id);
            $this->loadView('page');

        }

    }

?>
```

Il metodo `viewById` richiama il modello `page` attraverso il metodo `loadModel`, il quale definirà un oggetto con il nome del modello (`page_model`).

```php
<?php namespace Models;

    use Core\Config;
    use Core\Model;

    class Page extends Model {
        
        private $table = 'pages';
                
        public function __construct(){
            parent::database(Config::get('database', 'local'));
        }
        
        public function viewById($id){
            return $this->db->query("
                SELECT *
                FROM $this->table
                WHERE id = :id
            ")->values(array(
                'id' => $id
            ))->getArray();
        }
        
    }
```

Attraverso l'oggetto è possibile richiamare il metodo `viewById` della classe del modello `Page` il quale inietterà nella variabile `page` dell'oggetto `$view` le informazioni da utilizzare nel file **page.php** del template.

```html
<html>
    <head>
        <title><?php echo $page->title; ?></title>
    </head>
    <body>
        <div id="content">
            <h1><?php echo $page->title; ?>
            <?php echo $page->content; ?>
        </div>
    </body>
</html>
```