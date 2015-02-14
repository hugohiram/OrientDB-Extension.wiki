### DBSize ###
##### (REQUEST_DB_SIZE) #####
Asks for the size of a database in the OrientDB Server instance.
```php
DBSize() : int
```
#### Parameters
no parameters needed

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$size = $orient->DBSize(); 
```