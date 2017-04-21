Classe che si occupa della connessione al database MySQL attraverso l'estensione **PDO**.
* Configurazioni
* Connessione
* Select
* BindValue
* Insert
* Update
* Delete

***

### Configurazioni
I parametri della connessione sono definiti attraverso le [Configurazioni](Configurazioni#database) nel file **app/config/Database.php**.

```php
     return [
        
        'database' => [
        
            'local' => [
                'engine'   => 'mysql',
                'host'     => 'localhost',
                'name'     => 'dbname',
                'user'     => 'dbuser',  
                'password' => 'dbpassword'
            ],

           'db2' => [
                'engine'   => 'mysql',
                'host'     => 'db2host',
                'name'     => 'db2name',
                'user'     => 'db2user',  
                'password' => 'db2password'
            ]
            
        ]

    ];
```

### Connessione

La connessione al database MySQL avviene mediante la seguente istanza:
```php
$db = Database::connection();
```
Di default l'istanza esegue la connessione della configurazione `local`. Nel caso in cui si volesse eseguire una connessione utilizzando un'altra configurazione, essa può essere specificata come parametro del metodo statico *connection*.
```php
$db = Database::connection('db2');
```

### Select
La query di selezione *SELECT* si esegue con il metodo *query()*.

```php
$db->query("SELECT * FROM table")->all();
```

L'esecuzione della query può prevedere due tipi di estrazione:
* *all*. Estrate tutti i record dalla tabella come **un array di oggetti**.
* *single*. Estrate un record dalla tabella come **oggetti**.

```php
/**
 * All
 */
$array = $db->query("SELECT * FROM table")->all(); // Array ( [0] => stdClass Object ( [nome] => ciao ) [1] => stdClass foreach($array as $key => $value){
    echo $value->name;
} 

/**
 * Single
 */
$obj = $db->query("SELECT * FROM table WHERE id = 1")->single();
echo $obj->name;
```

### BindValue
Per evitare attacchi di *SQL Injection* è possibile passare i valori della query con l'ausilio di due metodi: *value* e values*.

```php
$name = $_POST['name'];
$surname = $_POST['surname'];

// value
$data = $db->query("SELECT * FROM table WHERE name = :name")->value('name', $name)->all();

// values
$data = $db->query("SELECT * FROM table WHERE name = :name AND surname = :surname")->value(['name' => $name, 'surname' => $surname])->all();
```