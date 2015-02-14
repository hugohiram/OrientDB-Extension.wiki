### Connect ###
##### (REQUEST_CONNECT) #####
This is the first operation requested by the client when it needs to work with the server instance. It returns the session id of the client.
```php
connect(string username, string password [,boolean stateless = false]) : void
```
#### Parameters
Parameter  | Type  | Description  | Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_username_** | string | Username for the OrientDB Server | yes |
**_password_** | string | Password for the OrientDB Server | yes |
**_stateless_** | boolean | Type of session, true for stateless, false or empty for stateful | no | _false_

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Connect('admin', 'admin');
```