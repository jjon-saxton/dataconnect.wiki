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

1. [DataBaseSchema::addTable](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemaaddtable)
2. [DataBaseSchema::listTables](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemalisttables)
3. [DataBaseSchema::createBackup](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemacreatebackup)
4. [DataBaseSchema::restoreBackup](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemarestorebackup)

# DataBaseSchema::addTable

This method is designed to make it easier to add tables to a specified database schema. Given an array of column definitions, it attempts to add a table to your schema with a given name. Column definitions should include the column name, type, and attributes just as you would in a regular SQL query, but with each column as a value in an array.

An example would be:

```PHP
$cols=array('num'=>"INT NOT NULL AUTO_INCREMENT PRIMARY KEY",'created'=>"DATETIME",'modified'=>"DATETIME",'name'=>"VARCHAR(50) NOT NULL",'description'=>"TEXT");
$schema=new DataBaseSchema('test');
$table=$schema->addTable('items',$cols);
```

In the above example a new table named 'items' is created with five (5) columns including a primary key. For the best results you'll want to ensure that each table as one column that is a primary key. The five columns are 1) num (this is an auto incrementing integer column and is also our primary key), 2) created (a date time column that might store the time index something was uploaded), 3) modified (just a copy of the first column, but might serve a different function in some example application, 4) name (just a short string, maybe it stores the file name of an item), and 5) description (a text column that could store notes). After creating the above example table, you might want to add start adding data do it right away, obviously this depends on your application and the reasons you chose to create the table, but either way this method returns a DataBaseTable instance representing the new table if it succeeds in creating it so you can start using it right away.

# DataBaseSchema::listTables

This is a simple method that lists all the tables currently in the selected schema and places them in an array. It takes no parameters! If you wanted to get a list from the 'test' schema in the above example it can be done in two lines.

```PHP
$schema=new DataBaseSchema('test');
$tables=$schema->listTables();
```

What you do with this list is completely up to you!

# DataBaseSchema::createBackup

This method dumps the current database schema and all of its tables into either an .ini tree or into an SQL file. This file can then be downloaded locally and used with the next method to restore the database and all data within it. This feature is still expiremental and we suggest using an alternative backup solution, such as phpMyAdmin's backup functions rather than this method. It is, however, here if you need it for you particular application. It is simple to use:

```PHP
$schema=new DataBaseSchema('test');
if ($schema->createBackup('./backup.sql'.'sql'))
{
    //do something such as direct a browser to the backup.sql so it can be easily downloaded
}
else
{
    //handle an error
}
```

The above example would create a backup file named `backup.sql` in your application's working directory in SQL format. The first argument is a file name/path the second is a type.

## Backup Types

This method supports two backup types as of this moment:

* `mis` which is an .ini file holding the data as well as table definitions and schema information, this is the default at this time
* `sql` is an SQL document for migration purposes mostly. This feature is incomplete!

# DataBaseSchema::restoreBackup

This method is designed to take an array constructed from the .ini file created by the above method and recreate its contents in a new, blank schema. Remember that it takes an array, not a string or file name/path.

```PHP
$schema=new DataBaseSchema('production');
$definition=parse_ini_file('./backup.ini');
if ($schema->restoreBackup($definition))
{
    //show the user that the restoration worked
}
else
{
    //inform the user it did not work.
}
```

As with the above method, this is experimental! The above example should copy the data in a `backup.ini` file that was created by the createBackup method into the new schema 'production'.