The query builders query will be created in a way that will alway create a valid migration with just the create statments according to the configuration.
The query relies on the "information_schema" for creating and maintaining the data, this is where the tables and conditions get build and the residue (not configured conditions) gets removed/cleaned up.

