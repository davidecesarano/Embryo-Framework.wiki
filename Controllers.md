I _controllers_ sono contenuti nella directory **app/controllers**. All'interno di quest'ultima è possibile creare ulteriori sottocartelle corrispondenti ad altrettanto _namespace_.

Un _controller_ è una semplice classe che presenta diversi metodi pubblici. Ciascuno di questi ultimi viene associato ad una URI e ad un metodo HTTP. Per associare una URI ad un determinato _controller_ si usa la sintassi `NomeController@nomeMetodo`. Si noti che il _controller_ estende la classe `Controller` di base.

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
         * Visualizza da id
         *
         * @param int $id
         */
        public function viewById($id){
            
            $this->loadModel('page');
            $this->view->page = $this->page_model->viewById($id);
            $this->loadView('page');

        }

    }

?>
```

Il _route_ del _controller_ può essere definito in questo modo:

`$router->get('page/:id', 'Page@viewById');`