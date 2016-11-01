Il seguente diagramma mostra il _workflow_ (flusso di lavoro) tipico di un'applicazione Embryo quando essa gestisce una richiesta utente:

![Workflow](https://docs.google.com/drawings/d/1fqj5vmVbpPa79qgszY9YDNqBtkgpWHrSZufjCYMvvd4/pub?w=960&h=720)

1. L'utente esegue una richiesta all'URL `http://www.example.com/page/1` ed il web server la gestisce eseguendo una chiamata di tipo GET sul file **index.php** attraverso la _query string_ `index.php?url=page/1`.
2. Lo script di avvio interroga il file **app/Routes.php** per verificare se all'URI `page/1` è associata una _closure_ o un _controller_.
3. Supponendo che la nostra _route_ sia `$router->get('page/:id', 'Page@viewById');`, il Router verifica se il metodo HTTP del client sia corrispondente a quello indicato nella route stessa. Nel nostro caso, trattandosi di una chiamata di tipo GET, la _route_ deve essere definita attraverso il metodo `get()` dell'oggetto `$router`.
4. Il Router invoca il _controller_ `Page` e l'_action_ (metodo della classe) `viewById`.
5. L'_action_, tramite il modello, legge dal database la pagina il cui ID è 1