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

$content = new stdClass();
$content->keyname	= 'test' . rand(100,1000);
$content->active	= true;
$content->dificulty	= 3;
$content->quantity	= 64;
$content->year		= 2015;
$content->price		= 6.99;
$content->date		= "2015-03-21";
$content->date2		= new DateTime('now');
$content->external	= "#12:0";
$content->extlist	= ["#12:0","#12:1"];
$content->language	= ['en' => 'Hello', 'es' => 'Hola'];
$content->name		= ['@type'  => 'd', '@class' => 'simple', 'data'   => 'saludar'];

$newRecord = $orient->RecordCreate(14, $content);

// load the record to verify
$record = $orient->recordLoad($newRecord->cluster, $newRecord->position);
$data = $records->data;
$data->metadata;
var_dump($data);
```