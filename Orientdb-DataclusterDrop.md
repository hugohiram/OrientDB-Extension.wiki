### DataclusterDrop ###
##### (REQUEST_DATACLUSTER_DROP) #####
Remove a cluster.
```php
DataclusterDrop(int number) : int
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_number_** |  int | Number of the cluster | yes


#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$cluster = $orient->DataclusterDrop(20);
```