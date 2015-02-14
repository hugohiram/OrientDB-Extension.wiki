### DataclusterCount ###
##### (REQUEST_DATACLUSTER_COUNT) #####
Returns the number of records in one or more clusters.
```php
DataclusterCount( array clusters [, boolean tombstone = false ] ) : long
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_clusters_** | array | Array with the numbers of the clusters | yes
**_tombstone_** | boolean | whether deleted records should be taken in account, auto-sharded storage only | no | _false_


#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$clusters = array(10);
$records = $orient->DataclusterCount($clusters);
```