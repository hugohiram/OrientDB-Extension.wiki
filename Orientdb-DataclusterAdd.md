### DataclusterAdd ###
##### (REQUEST_DATACLUSTER_ADD) #####
Add a new data cluster.
```php
DataclusterAdd(string name, int id) : int
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_name_** | string | Name of the new cluster | yes
**_id_** | string | ID of the cluster | yes


#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$cluster = $orient->DataclusterAdd("myCluster", 20);
```