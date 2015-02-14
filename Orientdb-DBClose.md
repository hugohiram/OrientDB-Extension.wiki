### DBClose ###
##### (REQUEST_DB_CLOSE) #####
Closes the database and the network connection to the OrientDB Server instance. No return is expected.
```php
DBClose( ) : void
```
#### Parameters
no parameters needed

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$orient->DBClose();
```