* [Introduzione](#introduzione)
* [Applicazione](#applicazione)
* [Database](#database)
* [Email](#email)
* [Errori](#errori)
* [Middlewares](#middlewares)
* [Session](#session)
* [Widgets](#widgets)
* [Alias](#alias)
* [Api](#api)

***

### Introduzione

Le configurazioni dell'applicazione sono contenute nella cartella **app/config**. Esse possono essere invocate attraverso il metodo statico `get()` e possono richiamare tre livelli di configurazione:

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
    return [
        
        'app' => [
            
            /**
             * Configurazioni: files|database
             */
            'driver' => 'files',
            
            /**
             * Temi
             */
            'template' => [
                'public' => 'default',
                'admin'  => 'default'
            ],
            
            /**
             * Meta tag
             */
            'meta' => [
                'title'       => 'Embryo',
                'keywords'    => '',
                'description' => '',
                'language'    => 'it',
                'charset'     => 'utf-8',
                'robots'      => 'index, follow',
                'author'      => ''
            ],
            
            /**
             * Time
             */
            'time' => [
                'zone'   => 'Europe/Rome',
                'locale' => 'ita',
                'encode' => 'it_IT.utf8'
            ]
        
        ]
    
    ];
```

### Database

I database sono definiti nel file **app/config/Database.php**.

```php
    return [
        
        'database' => [
        
            'local' => [
                'engine'   => 'mysql',
                'host'     => '',
                'name'     => '',
                'user'     => '',  
                'password' => ''
            ]
            
        ]

    ];
```

### Email
Gli account per l'invio di e-mail sono definiti nel file **app/config/Email.php**.

```php
    return [
        
        'email' => [

            'administrator' => [
                'host'     => '',
                'port'     => '',
                'username' => '',
                'password' => ''
            ]
            
        ]
    
    ];
```

### Errori
La gestione degli errori è definita nel file **app/config/Error.php**.

```php
    return [
        
        'error' => [

            'send_email'    => 0,
            'send_email_to' => '',
            'display'       => 1,
            'debug'         => 'development'
            
        ]
    
    ];
```

### Middlewares
I _middleware_ sono definiti nel file **app/config/Middlewares.php**.

```php
   return [ 
        
        'middlewares' => [
            'Auth' => 'Auth@index'
        ]
        
    ];
```

### Session
Le configurazioni della sessione sono definite nel file **app/config/Session.php*.

```php
    return [
        
        'session' => [
            'driver'    => 'files',
            'name'      => 'embryo_sess',
            'timelife'  => 3600,
            'table'     => ''
            
        ]
        
    ];
```

### Alias
L'alias di alcune classi helpers sono definite nel file **app/config/Alias.php**. 

```php
    return [
        
        'alias' => [
        
            /**
             * Helpers
             */
            'helpers' => [
                'Date'     => 'Helpers\Date',
                'Session'  => 'Helpers\Session',
                'Token'    => 'Helpers\Token',
                'Widget'   => 'Helpers\Widget'
            ]
            
        ]
    
    ];
```

### Widgets
I _widget_ sono definiti nel file **app/config/Widgets.php**.

```php
    return [ 
        
        'widgets' => [
            '\\Controllers\\Widgets\\Page'
        ]
        
    ];
```