To set a different protocol version than the default, use the method "setProtocol" after the initialization

```php
setProtocolVersion ( int version ) : void
```
#### Parameters
Parameter  | Type  | Description  | Mandatory | Default
---------- | ---------- | ------------ | :----------: | :----------:
**_version_** | int | Number with the version of the protocol to set | yes |

#### Example
```php
$orient = new Orientdb\Orientdb('localhost', 2424);
$orient->setProtocolVersion(24);
```