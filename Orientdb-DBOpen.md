### DBOpen ###
##### (REQUEST_DB_OPEN) #####
This is the first operation the client should call. It opens a database on the remote OrientDB Server. Returns an array with the database configuration and clusters.
```php
DBOpen(string dbName, string dbType, string dbUser, string dbPass [, boolean stateless = false]) : array
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_dbName_** | string | Name of the database | yes |
**_dbType_** | string | Type of the database: document-graph, only document is supported at the moment | yes |
**_dbUser_** | string | for the database | yes |
**_dbPass_** | string | Password for the database | yes |
**_stateless_** | coolean | Type of session, true for stateless, false or empty for stateful | no | _false_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
```