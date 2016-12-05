* Introduzione
* Applicazione
* Database
* Email
* Error
* Middlewares
* Session
* Widgets
* Alias
* Api

***

### Introduzione

Le configurazioni dell'applicazione sono contenute nella cartella **app/config** e sono definite dalla classe `Core\Config` attraverso il metodo statico `set()`. Esse possono essere invocate attraverso il metodo statico `get()` e possono richiamare tre livelli di configurazione:

```php
// invocare una configurazione di primo livello
$config = Config::get('app');

// invocare una configurazione di secondo livello
$config = Config::get('app', 'template');

// invocare una configurazione di terzo livello
$config = Config::get('app', 'template.public');
```
 
### Applicazione

Le configurazioni generali dell'applicazione sono definite nel file **app/config/App.php**.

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

### Middlewares
I _middleware_ sono definiti nel file **app/config/Middlewares.php**.

```php
   use Core\Config;
    
    Config::set('middlewares', array(
        'Auth' => 'Auth@index'
    ));
```

### Alias
L'alias delle dipendenze e di alcune classi helpers sono definite nel file **app/config/Alias.php**. 

```php
    use Core\Config;
    
    Config::set('alias', array(
        
        /**
         * Assets delle dipendenze
         */
        'assets' => array(
            'bootstrap'   => 'bootstrap',
            'datatables'  => 'datatables/media',
            'fontawesome' => 'font-awesome',
            'jquery'      => 'jquery'
        ),
        
        /**
         * Helpers
         */
        'helpers' => array(
            'Asset'   => 'Helpers\Asset',
            'Date'    => 'Helpers\Date',
            'Session' => 'Helpers\Session',
            'Text'    => 'Helpers\Text',
            'Token'   => 'Helpers\Token',
            'Widget'  => 'Helpers\Widget'
        )
    
    ));
```

### Widgets
I _widget_ sono definiti nel file **app/config/Widgets**.

```php
     use Core\Config;
    
    Config::set('widgets', array(
        '\\Controllers\\Widgets\\Page'
    ));
```