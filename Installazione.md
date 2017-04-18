* [Packagist](#packagist)
* [Download](#download)

***

### Packagist
E' possibile installare il framework attraverso [Packagist](https://packagist.org/packages/davidecesarano/embryo-framework) lanciando il comando 

```
$ composer create-project davidecesarano/embryo-framework foldername 1.* -s dev
```

Dove _foldername_ è il nome della cartella dove verranno scaricati i file.

#### Download
L'installazione di Embryo mediante download si sviluppa nei seguenti passi:

1. [Scaricare il framework](https://github.com/davidecesarano/Embryo-Framework/archive/master.zip).
2. Scompattare il pacchetto in una cartella in locale.
3. Eseguire [composer](https://getcomposer.org/) nella cartella in cui è presente il progetto e lanciare il comando `$ composer install`. A questo punto verrà creata la cartella `vendor` con le dipendenze e l'autoloading dei file.