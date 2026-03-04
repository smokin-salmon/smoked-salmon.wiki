The database is what stores your long-term information, such as filters and notifications. You do not need to understand how it works to use it. The database system is mostly technical, so if you are interested in the underlying mechanisms, read the source code. Due to changes in the script, alterations to the database schema will occasionally need to be ran. A small and self-implemented database migration system has been implemented to handle migrations between versions. This migration system must also be ran to create the initial database.

## Example migrations list

```console
$ salmon migrate -l
0001-base-indexer-schema.sql
0002-test.sql (CURRENT)
0003-second-test.sql
```

## Example migration

```console
$ salmon migrate
Running 0003-second-test.sql...
```