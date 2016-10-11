Le configurazioni dell'applicazione sono contenute nella cartella **app/config** e sono definite dalla classe `Core\Config` attraverso il metodo statico `set()`.

### Database

I database sono definiti nel file **app/config/Database.php**.

```
<?php

    use Core\Config;

    // Database
    Config::set('database', array(
        'db_1' => array(
            'engine' => 'mysql',
            'host' => '',
            'name' => '',
            'user' => '',
            'password' => ''
        ),
        'db_2' => array(
            'engine' => 'mysql',
            'host' => '',
            'name' => '',
            'user' => '',
            'password' => ''
        )
    ));

```