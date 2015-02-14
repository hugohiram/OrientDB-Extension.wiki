### DBFreeze ###
##### (REQUEST_DB_FREEZE) #####
Flushes all cached content to the disk storage and allows to perform only read commands. 
Database will be "frozen" till release database command will not been executed.
```php
DBFreeze( string dbName [, string storageType = "plocal" ] ) : boolean
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_dbName_** | string | Name of the database | yes
**_storageType_** | string | Type of storage: plocal or memory | no | _plocal_


#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$result = $orient->Connect($serverUser, $serverPass);
$freezed = $orient->DBFreeze("test", "plocal");
```