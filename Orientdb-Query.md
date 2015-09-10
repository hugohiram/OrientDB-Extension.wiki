### Query ###
##### (REQUEST_COMMAND - OSQLSynchQuery) #####
Executes a _command_ operation of type _OSQLSynchQuery_ (**_select_**). 

If a fetchplan is used, it is necessary to set the autodecode to _true_ (or leave it empty). Setting the autocode parameter to false will return the records faster, because it won't decode any of the records, they will get decode individually when a property is accessed.

```php
query(string query [, int limit = -1 [, string fetchplan = "*:0" [, boolean autoDecode = true ]]] ) : array
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_query_** | string | Query to execute | yes |
**_limit_** | int | Limit of results in the query | no | _-1_ (no limit)
**_fetchplan_** | string | Fetchplan | no | _*:0_
**_autoDecode_** | boolean | to decode the record automatically | no | _true_

#### Examples
##### Basic query
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$records = $orient->query('select from basic');
if (!empty($records)) {
	foreach ($records as $record) {
		$data = $record->data;
		var_dump($data);
	}
}
```
##### Set autodecode to false
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin', '*:0', false);
$records = $orient->query('select from basic');
if (!empty($records)) {
	foreach ($records as $record) {
		$data = $record->data;
		var_dump($data);
		// the content is not parsed until one of the properties is called:
		$data->name;
		var_dump($data);
	}
}
```