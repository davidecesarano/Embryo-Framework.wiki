Un _controller_ interpreta i dati in input provenienti dall'utente rimappandoli in comandi che sono inviati al modello ed eventualmente alla vista per effettuare le opportune variazioni. In altre parole è uno script associato ad una determinata azione (URI) che carica i modelli appropriati e renderizza il risultato sulla vista corretta.

I _controllers_ dell'applicazione sono contenuti nella directory **app/controllers**. In quest'ultima è possibile creare ulteriori sottocartelle secondo le specifiche dello standard [PSR-4](https://github.com/davidecesarano/Embryo-Framework/wiki/Namespace).

Un _controller_ estende la classe `Controller` di base. Attraverso il metodo `__construct()` del _controller_ è possibile ereditare dalla classe `Core\Controller`:

* il metodo `loadModel()`, 
* il metodo `loadView()`,
* il metodo `loadError404()`
* l'oggetto $db, 

```
<?php namespace Controllers;

    use Core\Controller;
    class Page extends Controller {
        //...
    }

?>
```

Un _controller_ è una semplice classe che presenta diversi metodi pubblici. Ciascuno di questi ultimi viene associato ad una URI e ad un metodo HTTP. Per associare una URI ad un determinato _controller_ si usa la sintassi `NomeClasse@nomeMetodo`, dove `NomeClasse` è il nome della classe del _controller_ e `nomeMetodo` è il metodo della classe.

`$router->get('page/:id', 'Page@viewById');`

Si noti che il _controller_ estende la classe `Controller` di base.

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