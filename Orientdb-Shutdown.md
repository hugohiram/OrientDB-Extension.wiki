### Shutdown ###
##### (REQUEST_SHUTDOWN) #####
Shut down the server. Requires "shutdown" permission to be set in orientdb-server-config.xml file and to be connected to the server. Typically the credentials are those of the OrientDB server administrator. This is not the same as the admin user for individual databases.
```php
Shutdown(string username, string password) : void
```
#### Parameters
Parameter  | Type  | Description   |  Mandatory  | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_username_** | string | Username for the OrientDB Server | yes |
**_password_** | string | Password for the OrientDB Server | yes |

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->Shutdown('admin', 'admin');
```