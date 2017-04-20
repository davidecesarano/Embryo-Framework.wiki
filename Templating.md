Un template è l'abito dell'applicazione. E' ciò che crea il design delle pagine web, sia da un punto di vista di struttura che di grafica.
* [Creare un template](#creare-un-template)
* [Meta tag](#meta-tag)
* [Funzioni utili](#funzioni-utili)
* [Assets](#assets)
* [Passare Meta Tag, CSS e JavaScript da un controller](#passare-meta-tag-css-e-javascript-da-un-controller)
* [Widgets](#widgets)

***

### Creare un template
Embryo è fornito di un template di default. E' possibile definire ulteriori template attraverso le [Configurazioni](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#applicazione) nel file **app/config/App.php**.

```php
    return [
        
        'app' => [
            
            // ...
            
            /**
             * Temi
             */
            'template' => [
                'public' => 'default', // scrivere il nome della cartella del template
                'admin'  => 'default'
            ],
            
            // ...
        
        ]
    
    ];
```
In **app/templates/public** creare la cartella del nuovo template. In essa è necessario creare due sottocartelle: **assets** (per gli *assets*) e **views** (per i file php). La strutta tipo del template è la seguente:

```
- new-template
  - assets
    - css
    - fonts
    - js
    - images
    - vendor
  - views
    - pages
      - single.php
    - error.php
    - footer.php
    - header.php
    - home.php
```

### Meta tag
Nel file **app/config/App.php** è possibile definire anche i Meta tag dell'applicazione.

```php
    return [
        
        'app' => [
            
            // ...
            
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
            
            // ...
        
        ]
    
    ];
```

### Funzioni utili
Embryo mette a disposizione diverse funzioni da poter utilizzare in qualsiasi file dell'applicazione.

La funzione *site_url* restituisce l'url dell'applicazione.
```php
// http://www.example.com/page
echo site_url('page');
```
La funzione *template_url* restituisce l'url degli assets dell'applicazione.
```php
// http://www.example.com/app/templates/public/default/assets/css/style.css
echo template_url('css/style.css');
```
La funzione *template_folder* restituisce l'url delle views dell'applicazione.
```php
// http://www.example.com/app/templates/public/default/views/page.php
echo template_folder('page.php');
```
La funzione *vendor_url* restituisce l'url delle dipendenze dell'applicazione.
```php
// http://www.example.com/vendor/assets/bootstrap/css/bootstrap.css
echo vendor_url('bootstrap/css/bootstrap.css');
```
La funzione *title* restituisce il contenuto del meta tag title.
```php
echo title();
```
La funzione *keywords* restituisce il contenuto del meta tag keywords.
```php
echo keywords();
```
La funzione *description* restituisce il contenuto del meta tag description.
```php
echo description();
```
La funzione *meta_language* restituisce il contenuto del tag language.
```php
echo meta_language();
```
La funzione *meta_charset* restituisce il contenuto del meta tag charset.
```php
echo meta_charset();
```

### Assets
Gli _assets_ (css, javascript, immagini, font, ecc) possono essere definiti in due punti del framework:
1. nella cartella **assets** del template (app/templates/public/default/assets);
2. nella cartella **vendor** (dipendenze) del framework (app/vendor/assets).

```html
<!DOCTYPE html>
<html lang="<?php echo meta_language(); ?>">
    <head>
        <meta charset="<?php echo meta_charset(); ?>">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="keywords" content="<?php echo keywords(); ?>">
	<meta name="description" content="<?php echo description(); ?>">
	<title><?php echo title(); ?></title>

	<!-- Bootstrap -->
	<link rel="stylesheet" href="<?php echo vendor_url('bootstrap/css/bootstrap.min.css'); ?>">

        <!-- Style -->
	<link rel="stylesheet" href="<?php echo template_url('assets/css/style.css'); ?>">

    </head>
	
    <body>
        <div class="container">
            <h1>Example Page</h1>
        </div>

        <!-- Bootstrap -->
	<script src="<?php echo vendor_url('bootstrap/js/bootstrap.min.js'); ?>"></script>

        <!-- Script -->
	<script src="<?php echo template_url('js/script.js'); ?>"></script>

    </body>
</html>
```

### Passare Meta Tag, CSS e JavaScript da un *controller*

Gli *assets* e i meta tag dell'applicazione possono essere definiti in un *controller* e passati al template (file php).

```php
<?php namespace Controllers;
    
    use Core\Controller;

    class Page extends Controller {
    
        public function page(){
        
            // css
            $this->view->css = [
                vendor_url('bootstrap/css/bootstrap.min.css'),
                template_url('assets/css/style.css')
            ];

            // js
            $this->view->js = [
                vendor_url('bootstrap/js/bootstrap.min.js'),
                template_url('assets/js/script.js')
            ];

            // meta tag
            $this->view->title = 'Example - '.title();
            $this->view->keywords = 'example, keywords, page';
            $this->view->description = 'Example page';

            // template
            $this->loadView('example');

        }

    }
```

```php
<html lang="<?php echo meta_language(); ?>">
    <head>
        <meta charset="<?php echo meta_charset(); ?>">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="keywords" content="<?php echo $keywords; ?>">
	<meta name="description" content="<?php echo $description; ?>">
	<title><?php echo $title; ?></title>

	<?php 
	    if(isset($css)){
	        foreach($css as $file){
		    echo "<link href='".$file."' rel='stylesheet'>\n\t\t";
		}
	    }
	?>

    </head>
	
    <body>
        <div class="container">
            <h1>Example Page</h1>
        </div>

	<?php 
	    if(isset($js)){
	        foreach($js as $file){
		    echo "<script src='".$file."'></script>\n\t\t";
		}
	    }
	?>
    </body>
</html>
```

### Widgets
I *widget* dell'applicazione sono definiti attraverso le [Configurazioni](https://github.com/davidecesarano/Embryo-Framework/wiki/Configurazioni#widgets) nel file **app/config/Widgets.php**.

```php
    return [ 
        
        'widgets' => [
            '\\Controllers\\Widgets\\Widget'
        ]
        
    ];
```
Nella cartella **app/controllers** creare la sottocartella **Widget** e in essa creare il *controller* **Widget**.
```php
<?php namespace Controllers\Widgets;
    
    use Core\Controller;

    class Widget extends Controller {
    
        public function test(){
        
            $this->view->message = 'This is a Widget!';
            $this->loadView('widget');

        }

    }
```
Il *widget* può essere invocato utilizzando l'*helper* **Widget** sotto forma di metodo statico della classe.
```php
Widget::method();
```
Creare il file **widget.php**.
```html
<p><?php echo $message; ?></p>
```
Richiamare il *widget* creato.
```html
<html>
    <head></head>
    <body>
        <div class="container">
            <h1>Widget Page</h1>
            <?php Widget::test(); ?>
        </div>
    </body>
</html>
```