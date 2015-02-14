### RecordLoad ###
##### (REQUEST_RECORD_LOAD) #####
Load a record by RecordID, according to a fetch plan
```php
RecordLoad(int cluster, int position [, string fetchplan = "*:0" [, boolean mergefetch = false [, boolean ignoreCache = true]]]) : array
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_cluster_** | int | ID of the cluster | yes
**_position_** | int | Position of record | yes
**_fetchplan_** | string | Fetchplan, no fetchplan by default | no | _*:0_
**_mergefetch_** | boolean | Merge fetchedplan data into the record | no | _false_
**_ignoreCache_** | boolean | If the cache must be ignored: true = ignore the cache, false = not ignore | no | _false_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$record = $orient->recordLoad(10, 0, "*:2", true);
$data = $records->data;
var_dump($data);


$record = $orient->recordLoad(10, 1);
$data = $records->data;
$data->keyname;
var_dump($data);

```