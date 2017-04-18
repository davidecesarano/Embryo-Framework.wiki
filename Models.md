Un modello fornisce i metodi di accesso ai dati utili dell'applicazione.
* [Definizione](#definizione)
* [Collegamento alla tabella del database](#collegamento-alla-tabella-del-database)
* [Connessione al database](#connessione-al-database)
* [Caricare uno o più modelli in un altro modello](#caricare-uno-o-pi%C3%B9-modelli-in-un-altro-modello)

***

### Definizione
I _models_ dell'applicazione sono contenuti nella directory **app/models**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

Un modello estende la classe `Core\Model` di base.

```php
<?php namespace Models;

    use Core\Model;

    class Page extends Model {
        //...
    }

?>
```

### Collegamento alla tabella del database
E' buona prassi definire il nome della tabella del database MySQL in una proprietà privata della classe.

```php
<?php namespace Models;

    use Core\Model;

    class Page extends Model {
        
        private $table = 'pages';
        
        //...

    }

?>
```

### Connessione al database
Attraverso il metodo `__construct()` del modello è possibile ereditare il metodo statico `database()` della classe `Core\Model` il quale restituisce un'istanza della classe `Helpers\Database`. Tale istanza potrà essere utilizzata in tutti i metodi del modello mediante l'utilizzo dell'oggetto `$db`.

```php
<?php namespace Models;

    use Core\Model;

    class Page extends Model {

        private $table = 'pages';

        public function __construct(){
            parent::database();
        }
        
        public function viewById($id){
            return $this->db->query("SELECT * FROM $this->table WHERE id = :id")->value('id', $id)->single();
        }

    }

?>
```

### Caricare uno o più modelli in un altro modello
Il caricamento di altri modelli è consentito utilizzando il metodo `loadModel` della classe `Core\Model`.

```php
<?php namespace Models;

    use Core\Model;

    class Post extends Model {

        //...

        public function categories(){
        
            $this->loadModel('category');
            return $this->category_model->getAll();
        
        }

    }

?>
```