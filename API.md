SpamTagger Plus has two different APIs which are generally used for different purposes. 

## SOAP API

There are two SOAP API `wsdl` endpoints, available at : 

```
https://localhost:5132/mailcleaner.wsdl
https://localhost:5132/soap/index.php?wsdl
```

By default, the SOAP interface is only available from localhost, but this can be opened up by adding rules to the [firewall](https://github.com/SpamTagger/SpamTagger-Plus/wiki/SpamTagger Plus-Firewall).

The code for these endpoints serve as the documentation documentation, as directed below:

### `https://localhost:5132/mailcleaner.wsdl`

Listing of the functions

```
/www/soap/mailcleaner.php
```

Definition of the functions

```
/www/soap/htdocs/parts/*.php 
```

### `https://localhost:5132/soap/index.php?wsdl`

Listing of the functions

```
/www/soap/application/SoapInterface.php
```

Definition of the functions

```
/www/soap/application/STSoap/*.php
```

## REST API

The rest interface is defined in `/www/api/`.

For your convenience, you can download the [API Documentation](https://cdn.mailcleaner.net/downloads/documentations/en/mailcleaner-api.tar.gz), extract it, then open `index.html` with a web browser.
