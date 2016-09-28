I controllers sono contenuti nella directory app/controllers. All'interno di quest'ultima è possibile creare ulteriori sottocartelle corrispondenti ad altrettanto namespace.

Un controller è una semplice classe che presenta diversi metodi pubblici. Ciascuno di questi ultimi viene associato ad una URL e ad un metodo HTTP. Per associare una URL ad un determinato controller si usa la sintassi **NomeController@nomeMetodo**.

```
<?php namespace Controllers;
	
    use Core\Controller;
    class Page extends Controller {
		
	/**
	 * Attiva Controller
	 */
	public function __construct(){
	    parent::__construct();
	}
        
        /**
         * Example
         */
		
	}
?>
```