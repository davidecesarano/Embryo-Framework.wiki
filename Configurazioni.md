Le configurazioni dell'applicazione sono contenute nella cartella **app/config** e sono definite dalla classe `Core\Config` attraverso il metodo statico `set()`.

### Applicazione

Le configurazioni generali dell'applicazioni sono definite nel file **app/config/App.php**.

```php
<?php

    use Core\Config;

    Config::set('app', array(
       
        /**
         * Template
         */
        'template' => array(
            'public' => 'default',
            'admin' => 'default'
        ),

        /**
         * Meta-tag
         */
        'meta' => array(
            'title' => 'mysql',
            'keywords' => '',
            'description' => '',
            //...
        ),

    ));

```

### Database

I database sono definiti nel file **app/config/Database.php**.

```php
<?php

    use Core\Config;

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

### a
Le configurazioni possono essere invocate mediante il metodo `get()` della classe Core\Config.

`Config::get('app');`