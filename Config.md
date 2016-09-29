Le configurazioni dell'applicazione sono contenute nel file `Config.php` nella cartella `app/core`. Ad eccezione delle configurazioni del database (definite in delle costanti), i restanti contesti dell'applicazione sono definiti mediante il metodo `set()` della classe `Config`. Tale metodo, utile se si utilizza la versione _CMS_ del framework, consente la modifica delle configurazioni mediante l'utilizzo di una _dashboard_. Nella versione _Basic_ il metodo restituirà una costante.

### Database

```
define('DB_ENGINE', '');
define('DB_HOST', '');				
define('DB_DATABASE', '');
define('DB_USER', '');
define('DB_PASS', '');
```

### E-Mail

```
$this->set('EMAIL_HOST', '');		
$this->set('EMAIL_PORT', '');
$this->set('EMAIL_USERNAME', '');
$this->set('EMAIL_PASSWORD', '');
```

### Temi

```
$this->set('THEME_NAME', 'default');
$this->set('THEME_DASHBOARD_NAME', 'default');
```

### SEO

```
$this->set('SEO_TITLE', '');
$this->set('SEO_KEYWORDS', '');
$this->set('SEO_DESCRIPTION', '');
```

### Google Analytics

```
$this->set('GA_PROFILE_ID', '');
$this->set('GA_SERVICE_ACCOUNT', '');
$this->set('GA_SERVICE_KEY', '');
```

### Middleware

```
$this->middlewares(array(
    'Middleware_1' => 'Middleware@action'
));
```