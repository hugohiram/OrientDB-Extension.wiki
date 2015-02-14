### DBRelease ###
##### (REQUEST_DB_RELEASE) #####
Switches database from "frozen" state to normal mode.
```php
DataclusterCount( string dbName [, string storageType = "plocal" ] ) : boolean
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
$released = $orient->DBRelease("test", "plocal");
```