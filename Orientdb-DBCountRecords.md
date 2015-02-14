### DBCountRecords ###
##### (REQUEST_DB_COUNTRECORDS) #####
Asks for the number of records in a database in the OrientDB Server instance.
```php
DBCountRecords() : int
```
#### Parameters
no parameters needed

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$count = $orient->DBCountRecords();
```