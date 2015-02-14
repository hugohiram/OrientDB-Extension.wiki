### DBDrop ###
##### (REQUEST_DB_DROP) #####
Removes a database from the OrientDB Server instance.
```php
DBDrop(string dbName [, string dbType = "plocal" ] ) : void
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_dbName_** | string | Name of the database to delete | yes
**_dbType_** | string | Type of the database: plocal or memory | no | _plocal_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Connect('admin', 'admin');
$orient->DBDrop('test');	
```