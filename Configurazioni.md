Le configurazioni dell'applicazione sono contenute nella cartella **app/config** e sono definite dalla classe `Core\Config` attraverso il metodo statico `set()`. Esse possono essere invocate attraverso il metodo statico `get()` e possono richiamare tre livelli di configurazione:

* `Config::get('app')` per invocare tutte le configurazioni di _app_.
* `Config::get('app', 'template')` per invocare la configurazione _template_ di _app_.
* `Config::get('app', 'template.public')` per invocare l'impostazione _public_ della configurazione _template_ di _app_.
 
### Applicazione

Le configurazioni generali dell'applicazioni sono definite nel file **app/config/App.php**.

```php
    use Core\Config;
    
    Config::set('app', array(
        
        /**
         * Temi
         */
        'template' => array(
            'public' => 'default',
            'admin'  => 'default'
        ),
        
        /**
         * Meta tag
         */
        'meta' => array(
            'title'       => 'Embryo',
            'keywords'    => '',
            'description' => '',
            'language'    => 'it',
            'charset'     => 'utf-8',
            'robots'      => 'index, follow',
            'author'      => ''
        ),
        
        /**
         * Timezone
         */
        'timezone' => 'Europe/Rome',
        
        /**
         * Debug
         */
        'debug' => 'development',
        
        /**
         * Errori
         */
        'errors' => array(
            'email'    => false,
            'email_to' => '',
            'display'  => true
        ),
        
        /**
         * Modalità "in manutenzione"
         */
        'maintenance' => 0
        
    ));
```

### Database

I database sono definiti nel file **app/config/Database.php**.

```php
    use Core\Config;

    Config::set('database', array(
        
        'localhost' => array(
            'engine'   => 'mysql',
            'host'     => 'localhost',
            'name'     => '',
            'user'     => '',
            'password' => ''
        )
    ));

```

### E-Mail
Gli account per l'invio di e-mail sono definiti nel file **app/config/Email.php**.

```php
    use Core\Config;
    
    Config::set('email', array(
        
        'administrator' => array(
            'host'     => '',
            'port'     => '',
            'username' => '',
            'password' => ''
        )
        
    ));
```

### Middleware
I _middleware_ sono definiti nel file **app/config/Middlewares.php**.

```php
   use Core\Config;
    
    Config::set('middlewares', array(
        'Auth' => 'Auth@index'
    ));
```

### Alias

### Widget

### a
Le configurazioni possono essere invocate mediante il metodo `get()` della classe Core\Config.

`Config::get('app');`