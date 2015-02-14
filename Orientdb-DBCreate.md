### DBCreate ###
##### (REQUEST_DB_CREATE) #####
Creates a database in the remote OrientDB server instance
```php
DBCreate(string dbName [, string dbType = "document" [, string storageType = "plocal" ]] ) : boolean
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | ---------- | ----------
**_dbName_** | string | Name of the database | yes |
**_dbType_** | string | Type of the database: document-graph, _document_ by default, only document is supported at the moment | no | 'document'
**_storageType_** | string | Storage type: plocal or memory, _plocal_ by default | no | 'plocal'

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Connect('admin', 'admin');
$created = $orient->DBCreate('test', 'document', 'plocal');
var_dump($created);
```