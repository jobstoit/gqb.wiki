The query builders query will be created in a way that will alway create a valid migration with just the create statments according to the configuration.
The query relies on the "information_schema" for creating and maintaining the data, this is where the tables and conditions get build and the residue (not configured conditions) gets removed/cleaned up.


```psql
CREATE TABLE IF NOT EXISTS main();

ALTER TABLE main ADD COLUMN IF NOT EXISTS id integer;
ALTER TABLE main ADD COLUMN IF NOT EXISTS name varchar(255);
```
