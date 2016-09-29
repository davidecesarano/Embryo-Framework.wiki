Un modello fornisce i metodi di accesso ai dati utili dell'applicazione.

I _models_ dell'applicazione sono contenuti nella directory **app/models**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

Un modello estende la classe `Model` di base.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {
        //..
    }

?>
```

E' buona prassi definire il nome della tabella del database MySQL in una proprietà privata della classe.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {
        
        private $table = 'nome_tabella';
        
       //..
    }

?>
```

Attraverso il metodo `__construct()` del modello è possibile richiamare il metodo statico `database()` della classe `Core\Model` il quale restituisce un'istanza della classe `Helpers\Database`. Tale istanza potrà essere utilizzata in tutti i metodi del modello mediante l'utilizzo dell'oggetto `$this->db`.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {
        
        private $table = 'nome_tabella';
        
        public function __construct(){
            parent::database(DB_ENGINE, DB_HOST, DB_DATABASE, DB_USER, DB_PASS);
        }

    }

?>
```

I metodi di un modello sono utilizzati per ottenere e restituire dati al _controller_. Per eseguire delle operazioni sul database MySQL è possibile utilizzare le funzionalità messe a disposizione dalla classe `Helpers\Database`.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {

        private $table = 'pages';

        public function __construct(){
            parent::database(DB_ENGINE, DB_HOST, DB_DATABASE, DB_USER, DB_PASS);
        }
        
        public function viewById($id){
            return $this->db->query("SELECT * FROM $this->table WHERE id = :id")->values(array('id' => $id))->getSingle();
        }

    }

?>
```