Un modello fornisce i metodi di accesso ai dati utili dell'applicazione.

I _models_ dell'applicazione sono contenuti nella directory **app/models**. All'interno di quest'ultima è possibile creare ulteriori sottocartelle corrispondenti ad altrettanto _namespace_. Il _namespace_ utilizzato nel modello deve necessariamente riflettere il percorso del file. Se, ad esempio, nella cartella app/models si crea una sottocartella Page, il file del modello deve contenere il namespace Models\Page.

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

Attraverso il metodo `__construct()` della classe `Core\Model` è possibile richiamare il metodo statico `database()` contenente un'istanza della classe `Database`. Tale istanza potrà quindi essere utilizzata in tutti i metodi del modello mediante l'utilizzo dell'oggetto `$this->db`.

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
$this->db->query("SELECT * FROM $this->table WHERE id = :id")->values(array('id' => $id))->getSingle();
```

Il _namespace_ utilizzato nel modello deve necessariamente riflettere il percorso del file.

app/models/Page.php
namespace Models

app/models/Dashboard/Page.php
namespace Models\Dashboard