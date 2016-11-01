Il seguente diagramma mostra il _workflow_ (flusso di lavoro) tipico di un'applicazione Embryo quando essa gestisce una richiesta utente:

![Workflow](https://docs.google.com/drawings/d/1fqj5vmVbpPa79qgszY9YDNqBtkgpWHrSZufjCYMvvd4/pub?w=960&h=720)

1. Un utente esegue una richiesta all'URL _http://www.example.com/page/1_ ed il web server gestisce la richiesta eseguendo una chiamata di tipo $_GET sul file **index.php** (index.php?url=page/1).
2. Lo script di avvio interroga il Router per verificare se all'URI _page/1_ è associata una _closure_ o un _controller_.
3. Supponendo che ci sia una route che invoca un controller, il Router verifica che il metodo HTTP del client sia corrispondente a quello indicato nella route stessa.
4. Il Router invoca un controller