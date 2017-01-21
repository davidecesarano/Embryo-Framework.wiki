Un _controller_ interpreta i dati in input provenienti dall'utente rimappandoli in comandi che sono inviati al modello ed eventualmente alla vista per effettuare le opportune variazioni. In altre parole è uno script associato ad una determinata azione (URI) che carica i modelli appropriati e renderizza il risultato sulla vista corretta.
* [Definizione](#definizione)
* [Funzionalità](#funzionalita)
* [Esempio](#esempio)

***

### Definizione

I _controllers_ dell'applicazione sono contenuti nella directory **app/controllers**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

Un _controller_ è una semplice classe che presenta diversi metodi pubblici. Ciascuno di questi ultimi viene associato ad una URI e ad un metodo HTTP attraverso il [Routing](https://github.com/davidecesarano/Embryo-Framework/wiki/Routing). 

```php
$router->get('page/:id', 'Page@viewById');
```

Per associare una URI ad un determinato _controller_ si usa la sintassi **NomeClasse@NomeMetodo**, dove **NomeClasse** è il nome della classe del _controller_ e **NomeMetodo** è il metodo della classe. La URI può contenere un parametro dinamico (di tipo **:url** o di tipo **:id**) da passare al metodo del _controller_.

### Funzionalità
Un _controller_ estende la classe `Core\Controller` di base ereditandone diverse funzionalità, ossia:
* un metodo per caricare un modello;
* un metodo per caricare una vista;
* un metodo per generare un errore 404;
* un oggetto per definire delle variabili/array/oggetti da utilizzare nel template. 

```php
<?php namespace Controllers;

    use Core\Controller;

    class Page extends Controller {

        public function viewById($id){
            
            // carica il modello Page nell'oggetto $this->page_model
            $this->loadModel('page');

            // definisce la variabile $title
            $this->view->title = 'Hello World!';
            
            // definisce oggetto $page
            $this->view->page = $this->page_model->viewById($id);

            // verifica se la pagina esiste
            if($this->view->page){
            
                // carica il file page.php del template
                $this->loadView('page');
   
            }else{

                // genera un errore 404
                $this->loadError404('page');

            }

        }

    }

?>
```

### Esempio
Riprendendo l'esempio del [Workflow tipico](https://github.com/davidecesarano/Embryo-Framework/wiki/Workflow-tipico) vediamo nel dettaglio come si comporta il _controller_ `Page`. 

```php
<?php namespace Controllers;

    use Core\Controller;

    class Page extends Controller {

        public function viewById($id){

            $this->loadModel('page');
            $this->view->page = $this->page_model->viewById($id);
            $this->loadView('page');

        }

    }

?>
```

Il metodo `viewById` del _controller_ `page` richiama il modello `page` attraverso il metodo `loadModel`, il quale definirà l'oggetto `page_model`.

```php
<?php namespace Models;

    use Core\Model;

    class Page extends Model {
        
        private $table = 'pages';
                
        public function __construct(){
            parent::database();
        }
        
        public function viewById($id){
            
            return $this->db->query("
                SELECT *
                FROM $this->table
                WHERE id = :id
            ")->value(
                'id', $id
            )->single();

        }
        
    }
```

Attraverso l'oggetto `page_model` è possibile richiamare il metodo `viewById` del modello `Page` il quale inietterà nella proprietà `page` dell'oggetto `$view` le informazioni da utilizzare nel file **page.php** del template.

```html
<html>
    <head>
        <title><?php echo $page->title; ?></title>
    </head>
    <body>
        <div id="content">
            <h1><?php echo $page->title; ?></h1>
            <?php echo $page->content; ?>
        </div>
    </body>
</html>
```