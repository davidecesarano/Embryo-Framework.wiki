Avvia sessione:
```php
Session::init();
```
Crea elemento della sessione:
```php
Session::set('key', 'value');
```
Ottiene elemento della sessione:
```php
Session::get('key', 'value');
```
Verifica se l'elemento della sessione esiste:
```php
Session::exists('key');
```
Rimuove elemento dalla sessione:
```php
Session::remove('key');
```
Distrugge la sessione (è possibile inserire una pagina di redirect come parametro del metodo):
```php
Session::destroy();
```