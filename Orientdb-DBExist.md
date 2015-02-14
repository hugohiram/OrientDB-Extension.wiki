### DBExist ###
##### (REQUEST_DB_EXIST) #####
Asks if a database exists in the OrientDB Server instance, _true_ if exists, _false_ if doesn't exists.
```php
DBExist(string dbName [, string storageType = "plocal" ]) : boolean
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_dbName_** | string | Name of the database to check | yes
**_storageType_** | string | Storage type: **plocal** or **memory** | no | _plocal_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Connect('admin', 'admin');
$exists = $orient->DBExist('test');	
```