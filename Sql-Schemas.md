# Schemas

Schemas for testing the operations

### create database

```sql
create database remote:localhost/test admin admin plocal document;
```

### privilege class

```sql
create class privilege;
create property privilege.name string;
create property privilege.action string;
create property privilege.entity string;
```

### role class

```sql
create class role;
create property role.name string;
create property role.privileges linkset privilege;
create property role.isadmin boolean;
```

### user class

```sql
create class user;
create property user.firstname string;
create property user.lastname string;
create property user.role link role;
```

### external class

```sql
create class external;
create property external.name string;
```

### simple class

```sql
create class simple;
create property simple.data string;
```

### basic class

```sql
create class basic;
create property basic.date datetime;
create property basic.external link external;
create property basic.quantity short;
create property basic.year integer;
create property basic.price float;
create property basic.keyname string;
create property basic.name embedded simple;
create property basic.active boolean;
create property basic.language embeddedmap string;
create property basic.dificulty byte;
create property basic.extlist linkset external;
```