### Create object ###
```php
Orientdb ( string host [, int port = 2424 [, string serialization = "csv" ]] ) : Object
```
#### Parameters
Parameter  | Type  | Description  | Mandatory | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_host_** | string | IP or Host of the OrientDB Server | yes |
**_port_** | int | Port used on the OrientDB Server | no | _2424_
**_serialization_** | string | Serialization used: **csv** or **binary**, only csv supported at the moment | no | _csv_
**_debug_** | boolean | enable debugging on OrientDB server | no | _false_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
```