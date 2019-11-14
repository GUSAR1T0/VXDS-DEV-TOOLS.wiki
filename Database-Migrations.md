Database can be upgraded to the latest version of DB scripts and downgraded to the first. It's implemented as .NET Core console application `Database` through [FluentMigrator](https://github.com/fluentmigrator/fluentmigrator) package.

## Structure of module

Module contains two folders:

1. Scripts — all possible scripts that are can be applied to DB (now they work for MSSQL Server 2017), type of scripts divides on two major processes such as creating/adding to DB and dropping/removing from DB;
2. Migrations — instructions for scripts applying where each C# file describes some version of migration.

## Migrate

1. Compile the app;
2. Run with required option to define type of migration action: `up` and `down` (or w/o it, by default it will be `up`);
3. Can be run with the required version of DB migration: set integer value, e.g. `1`.