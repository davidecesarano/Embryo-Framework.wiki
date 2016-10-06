Le configurazioni dell'applicazione sono contenute nel file **app/core/Config.php** e sono definite dalla classe `Core\Config`.

```
<?php

    use Core\Config;

    // Database
    Config::set('database', array(
        'engine' => 'mysql',
        'host' => 'localhost',
        'name' => 'name_db',
        'user' => 'root',
        'password' => ''
    ));

```