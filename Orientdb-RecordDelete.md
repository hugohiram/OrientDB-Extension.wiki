### RecordDelete ###
##### (REQUEST_RECORD_DELETE) #####
Delete a record by its RecordID. During the optimistic transaction the record will be
deleted only if the versions match. Returns true if has been deleted otherwise false.
```php
RecordDelete(int cluster, int position [, int version = -1 [, boolean mode = false]]) : boolean
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_cluster_** | int | ID of the cluster | yes
**_position_** | int | Position of record | yes
**_version_** | int | version of the record | no | _-1_ (any version)
**_mode_** | boolean | false = synchronous or true = asynchronous | no | _false_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$result = $orient->RecordDelete(16, 2);
var_dump($result);

```