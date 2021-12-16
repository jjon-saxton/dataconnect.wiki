# DataBaseTable

This class is the real workhorse of this library. It allows you to add, remove, and update data within the tables of your database schema of choice. For many applications these function will be the bulk of what you need done and this class makes it fairly easy to accomplish this with more safety features and easier integration with HTML forms given a default PHP installation.

Getting started is fairly straightforward. You only need to know how your database was set up (something you likely did yourself) and the name of the table you need data from or putting data to. There are other options, but this is likely all you need to get started. Here's an example of a more complicated initilization show we can breakdown the other options.

```PHP
$table=new DataBaseTable('myapp_test',false,'./settings/database.ini','myapp');
```

The **second** option requires the full name of table be given in the **first** option as such we have given the name `myapp_test`, however, if you specificed "myapp_" as a table prefix in the `settings/database.ini` file than you could set/leave this option as true and only specify `test` as the first option. Also note that the last option is your settings .ini file as described in `README.md` this can be blank, but would require a file with the ***exact*** name `database.ini` in the working directory of your app. Depending on how your app is organized this might not be ideal so the third option is available.

Please also note this is the most extreme example. If you want to use the table prefix and schema specified in your .ini file and that file is in the working directory of your app, you could accomplish the above like so:

```PHP
$table=new DataBaseTable('test');
```

Just remember, easiest execution requires a good .ini file, but may be less flexible.

## Options

* $name - the name of the table you want to alter the data of
* $short - whether this is a short name (doesn't include the table prefix), or a long name. default is true, meaning the table name is short.
* $file - your .ini file's path and name, default is 'database.ini'
* $schema - the schema you wish to access or the schema the table is in if different from the one specified in your .ini file

## Methods

* DataBaseTable::getFields
* DataBaseTable::updateFields
* DataBaseTable::getData
* DataBaseTable::getByQuery
* DataBaseTable::updateData
* DataBaseTable::deleteData
* DataBaseTable::putData
* DataBaseTable::emptyData
* DataBaseTable::dump
* DataBaseTable::drop

# DataBaseTable::getFields

This simple method returns an array of the currently selected table's columns. It takes no options.

```PHP
$table=new DataBaseTable('test');
$cols=$table->getFields();
```

# DataBaseTable::updateFields

This method will take an array similar to the column array used by [DataBaseSchema::addTable](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemaaddtable) and use it to update the columns within the selected table. At present, it only adds new columns to the **end** of the columns. Like many of these methods, its use is simple

```PHP
$cols=array() //would be an actual array of columns
$table=new DataBaseTable('test')
if ($table->updateFields($cols))
{
    //show the user the operation worked
}
else
{
    //show the user the operation did not work
}
```
# DataBaseTable::getData

Let's be honest, this is probably the most important method. Of all of these methods it can also be the most daunting. It has many options and requires a little getting used to, but is also fairly secure and yet powerful. Unlike the other methods I will give you multiple examples of its use to demonstrate its power. First, however, this method need not be complicated. If all you want is a complete, unfiltered array of all the data in every row in a table it can be done in just a few simple lines.

```PHP
$table=new DataBaseTable('test');
$query=$table->getData();
$data_array=$query->fetch();
```

Remember! this method returns a PDO result object, not the data itself, to get the data itself you'll need to use the PDO method `fetch` as shown above. This, however, does have some advantages. For example, you can use a while loop to organize each row into a particular string, or even an HTML element.

```PHP
$table=new DataBaseTable('test');
$query=$table->getData();

while ($div=$query->fetch())
{
    print "<div id='{$div['id']}'><h2>{$div['name']}</h2><p>{$div['text']}</p></div>\n";
}
```

This is just an example, the possibilities depend on your particular application and programming needs/knowledge.

This is all well and good, but what if you only want one row, or a limited number of rows? That's where you could use query strings and/or limits.

## Query Strings and Limits

Want to return a specific row? If you know the value of the any unique column within that row, it is easy. Let's say you have a primary key named `id` that is a column in the table `test`. As primary keys must be unique you know that the value of this column will only return one result. So, let's say you wanted to values of the row where `id` is equal to 1 (one).

```PHP
$table=new DataBaseTable('test');
$query=$table->getData("id:`= 1`");
$data=$query->fetch();
```

What if you don't know the value of `id` or its not feasable to use it in your application. You can narrow things down by either using a different column or multiple columns.

```PHP
$table=new DataBaseTable('test');
$query=$table->getData("name:`my example` date:`< 2021-12-15`");
$data=$query->fetch();
```

This would return results where then value of the column `name` *contains* the phrase 'my example' **and** a date newer than 15 Dec 2021. Now, is the perfect time to mention operators in these query strings, where, and how to use them.