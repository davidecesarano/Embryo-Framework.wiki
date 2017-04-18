La metodologia di utilizzo dei _namespace_ in Embryo è delineata nel [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md). Questa specifica fornisce una convenzione standard per i nomi dei file, delle classi e dei _namespace_, in modo da consentire la scrittura di codice _plug-and-play_ e l'_autoloading_ dei file.

Lo standard PSR-4 prevede, nella definizione delle classi, la seguente forma:

```
\<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>
```

In Embryo questo standard può essere applicato per la creazione di **models**, **controllers** e **middleware**.

| Nome della Classe | Namespace | Directory | Percorso del File |
|----------------------------|----------------------|---------------------------|-----------------------------------|
| \Controllers\Blog\Post | Controllers\Blog | app/controllers/Blog/ | app/controllers/Blog/Post.php |
| \Models\Page | Models | app/models/ | app/models/Page.php |
| \Middleware\Dashboard\Auth | Middleware\Dashboard | app/middleware/Dashboard/ | app/middleware/Dashboard/Auth.php |




