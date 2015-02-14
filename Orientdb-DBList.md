### DBList ###
##### (REQUEST_DB_LIST) #####
List the database from the server instance.
```php
DBList() : array
```
#### Parameters
no parameters needed

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Connect('admin', 'admin');
$databases = $orient->DBList();	