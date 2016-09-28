I _models_ sono contenuti nella directory **app/models**. All'interno di quest'ultima è possibile creare ulteriori sottocartelle corrispondenti ad altrettanto _namespace_.

Un modello estende la classe `Model` di base.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {
        //..
    }

?>
```

La prima convenzione adottata riguarda una mappatura tra il nome del modello e il nome della tabella del database MySQL.

```
<?php namespace Models;

    use Core\Model;
    class Page extends Model {
        
        private $table = 'nome_tabella';
        
       //..
    }

?>
```

La seconda convenzione è il richiamo, attraverso il metodo `__construct()` della classe genitore `Model`, del metodo statico `database()` contenente un'istanza della classe `Database` che si trova in **app/helpers/Database.php**.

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

I metodi di un modello sono utilizzati per ottenere e restituire dati al _controller_.

```
$this->db->query("SELECT * FROM $this->table WHERE id = :id")->values(array('id' => $id))->getSingle();
```

Il _namespace_ utilizzato nel modello deve necessariamente riflettere il percorso del file.

app/models/Page.php
namespace Models

app/models/Dashboard/Page.php
namespace Models\Dashboard