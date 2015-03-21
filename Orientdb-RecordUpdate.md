### RecordUpdate ###
##### (REQUEST_RECORD_UPDATE) #####
Update a record. Returns the new record's version.
```php
RecordUpdate(int cluster, long position, var content [, int version = -1 [, boolean update = true [, string type = "d" [, boolean mode = false]]]]) : integer
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_cluster_** | int | ID of the cluster | yes
**_position_** | int | Position of the record | yes
**_record_** | array | associative array with the properties of the record to update | yes
**_version_** | int | Version of the record, or policy: -1 = version increment, no version control, -2 = no version control nor increment | no | _-1_
**_update_** | boolean | Type of update: true = content has changed, false = relations have changed | no | _true_
**_type_** | string | Type of data: b = raw, f = flat, d = document | no | _"d"_
**_mode_** | boolean | Sync mode: false = synchronous (default), true = asynchronous | no | _true_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');

$record = $orient->recordLoad(14, 2);
$data = $record->data;
$data->metadata;

$content = new stdClass();
$content->keyname	= $data->keyname;
$content->active	= false;
$content->dificulty	= $data->dificulty;
$content->quantity	= rand(10, 100);
$content->year		= rand(2000, 2020);
$content->price		= $data->price;

$result = $orient->recordUpdate($record->cluster, $record->position, $content, $record->version);
var_dump($result);

$record = $orient->recordLoad(14, 2);
$data = $record->data;
$data->metadata;
var_dump($data);

```
---