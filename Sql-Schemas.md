# Schemas

Schemas for testing the operations

### create database

```sql
create database remote:localhost/test admin admin plocal document;
```

### external class

```sql
create class external;
create property external.name string;
```

### basic class

```sql
create class basic;
create property basic.date datetime;
create property basic.external link external;
create property basic.quantity short;
create property basic.year integer;
create property basic.price float;
create property basic.name embedded name;
create property basic.active boolean;
create property basic.keyname string;
create property basic.language embeddedmap string;
create property basic.dificulty byte;
create property basic.extlist linkset external;
```