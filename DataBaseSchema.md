# DataBaseSchema

This new class extends the PDO object available in PHP with methods to manage schema backups as well as tables within a schema. If your app needs to create tables or create and restore schema backups, this is where you start. Please note, however, that table management functions are limited to only adding tables, changing columns, emptying tables, and dropping tables are done using the DataBaseTable class. Also note, you do **not** need to call this class directly if you are only managing rows in tables. See the DataBaseTable method for more information.

To get started you need to create a new instance for the DataBaseSchema you want to connect to.

```PHP
$db=new DataBaseScema($schema,$inifile);
```

## Options

* $schema - is a string containing the name of the database schema you want to manipulate, or a null value. In the case of a null value, the schema defined in your ini file will be used instead.
* $inifile - this is a string containing the absolute path, a path relative to your application's working directory, or a null value. The path should point to a settings file in .ini format which contains your database settings. The format of such a file is explained in the `README.md` and the example `settings.ini`. A null value simply points to './settings.ini'

## Methods Available

1. DataBaseSchema::addTable
2. DataBaseSchema::createBackup
3. DataBaseSchema::restoreBackup