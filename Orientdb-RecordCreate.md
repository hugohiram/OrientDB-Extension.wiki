### RecordCreate ###
##### (REQUEST_RECORD_CREATE) #####
Create a new record
```php
RecordLoad(int cluster, array record) : array
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_cluster_** | int | ID of the cluster | yes
**_position_** | array | associative array with the properties of the record | yes

#### Example 1
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');

$content = [
	'keyname'	=> 'test1',
	'active'	=> true,
	'dificulty'	=> 3,
	'quantity'	=> 64,
	'year'		=> 2015,
	'price'		=> 6.99,
	'date'		=> "2015-03-21",
	'date2'		=> new DateTime('now'),
	'external'	=> "#12:0",
	'extlist'	=> ["#12:0","#12:1"],
	'language'	=> [	'en' => 'Hello',
						'es' => 'Hola'],
	'name'		=> [	'@type'  => 'd',
						'@class' => 'simple',
						'data'   => 'saludar']/**/
];
$newRecord = $orient->RecordCreate(14, $content);

// load the record to verify
$record = $orient->recordLoad($newRecord->cluster, $newRecord->position);
$data = $records->data;
$data->metadata;
var_dump($data);
```

#### Example 2
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');

$record = new stdClass();
$record->keyname	= 'test' . rand(100,1000);
$record->active		= true;
$record->dificulty	= 3;
$record->quantity	= 64;
$record->year		= 2015;
$record->price		= 6.99;
$record->date		= "2015-03-21";
$record->date2		= new DateTime('now');
$record->external	= "#12:0";
$record->extlist	= ["#12:0","#12:1"];
$record->language	= ['en' => 'Hello', 'es' => 'Hola'];
$record->name		= ['@type'  => 'd', '@class' => 'simple', 'data'   => 'saludar'];

$newRecord = $orient->RecordCreate(14, $record);

// load the record to verify
$record = $orient->recordLoad($newRecord->cluster, $newRecord->position);
$data = $records->data;
$data->metadata;
var_dump($data);
```