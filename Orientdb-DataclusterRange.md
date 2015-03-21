### DataclusterRange ###
##### (REQUEST_DATACLUSTER_DATARANGE) #####
Returns the range of record ids for a cluster.
```php
DataclusterRange( int cluster ) : long
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_cluster_** | int | ID of the cluster | yes


#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$range = $orient->DataclusterRange(10);
```
---