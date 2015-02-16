### DBReload ###
##### (REQUEST_DB_RELOAD) #####
Reloads database information. Available since 1.0rc4.
```php
DBReload( ) : void
```
#### Parameters
no parameters needed

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$config = $orient->DBReload();
```