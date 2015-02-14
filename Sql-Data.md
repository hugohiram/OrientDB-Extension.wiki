# SQL Data

Data to polulate the testing database

### Privileges

```sql
insert into privilege (name, action, entity) values ("read user", "read", "user");
insert into privilege (name, action, entity) values ("create user", "create", "user");
insert into privilege (name, action, entity) values ("update user", "update", "user");
insert into privilege (name, action, entity) values ("delete user", "delete", "user");
insert into privilege (name, action, entity) values ("read role", "read", "role");
insert into privilege (name, action, entity) values ("create role", "create", "role");
insert into privilege (name, action, entity) values ("update role", "update", "role");
insert into privilege (name, action, entity) values ("delete role", "delete", "role");
```

### Roles

```sql
insert into role (name, privileges, isadmin) values ("admin", [#9:0, #9:1, #9:2, #9:3, #9:4, #9:5, #9:6, #9:7], true);
insert into role (name, privileges, isadmin) values ("operator", [#9:0, #9:4], false);
```

### Users

```sql
insert into user (firstname, lastname, role) values ("Frank", "Sinatra", #10:0);
insert into user (firstname, lastname, role) values ("Elvis", "Presley", #10:1);
```

### Externals

```sql
insert into external (name) values ("external 1");
insert into external (name) values ("external 2");
insert into external (name) values ("external 3");
insert into external (name) values ("external 4");
```

### Basic

```sql
insert into basic (keyname, active, dificulty, quantity, year, price, date, external, extlist, language, name) values ("test1", true, 3, 64, 2012, 5.5, "2012-01-29", #12:0, [#12:0], {"en":"Hello", "es":"Hola"}, { "@type" : "d", "@class" : "simple", "data" : "saludar"});
insert into basic (keyname, active, dificulty, quantity, year, price, date, external, extlist, language, name) values ("test2", false, 5, 100, 2013, 0.99, "2013-06-15", #12:1, [#12:0, #12:1], {"en":"bye", "es":"adiós"}, { "@type" : "d", "@class" : "simple", "data" : "despedirse"});
```
