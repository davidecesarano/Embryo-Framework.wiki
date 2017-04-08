* [Introduzione](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#introduzione)
* [Applicazione](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#applicazione)
* [Database](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#database)
* [Email](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#email)
* [Error](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#error)
* [Middlewares](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#middlewares)
* [Session](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#session)
* [Widgets](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#widgets)
* [Alias](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#alias)
* [Api](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#api)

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

### E-Mail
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

### Middlewares
I _middleware_ sono definiti nel file **app/config/Middlewares.php**.

```php
   return [ 
        
        'middlewares' => [
            'Auth' => 'Auth@index'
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
I _widget_ sono definiti nel file **app/config/Widgets**.

```php
    return [ 
        
        'widgets' => [
            '\\Controllers\\Widgets\\Page'
        ]
        
    ];
```