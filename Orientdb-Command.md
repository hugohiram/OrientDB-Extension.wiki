### Command ###
##### (REQUEST_COMMAND - OCommandSQL) #####
Executes a _command_ operation of type _OCommandSQL_ 
(**_insert_**, **_update_**, **_delete_**, **_traverse_**)
```php
command(string query) : array
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_query_** | string | Query to execute | yes |

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->DBOpen('test', 'document', 'admin', 'admin');
$result = $orient->command('create class simple');
$result = $orient->command('create property simple.name string');
$result = $orient->command('create property simple.year integer');
$result = $orient->command('insert into simple set name = "my name", year = "2015"');
$result = $orient->command('drop class simple');

//$result = $orient->command( "traverse extlist from #10:1");

```