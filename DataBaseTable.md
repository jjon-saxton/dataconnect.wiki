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

1. [DataBaseTable::getFields](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetablegetfields)
2. [DataBaseTable::updateFields](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetableupdatefields)
3. [DataBaseTable::getData](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetablegetdata)
4. [DataBaseTable::getDataByQuery](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetablegetbyquery)
5. [DataBaseTable::updateData](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetableupdatedata)
6. [DataBaseTable::deleteData](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetabledeletedata)
7. [DataBaseTable::putData](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetableputdata)
8. [DataBaseTable::emptyData](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetableemptydata)
9. [DataBaseTable::dump](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetabledump)
10. [DataBaseTable::drop](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseTable#databasetabledrop)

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

## Query Strings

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

### Query String Operators

From the Above, you will likely already guess that queries take the form of columnname:\`value\` but you can also perform more advance operations on dates and numerical values. By default columnname:\`value\` is like saying where the value of columnname is like "value". This works well with strings as it ensures the strings you pass need not bee case sensitive, but it may be too broad for dates or numerical values therefore we add operators that work for those types of data.

* columnname:\`= 1\` - the equal to operator only matches values exactly equal to the date or number present, in this case 1.
* columnname:\`< 2\` - matches values less than the given date or number, in this case it would match any negative number, 0, or 1.
* columnname:\`> 2\` - matches values greater than the given date or number, in this case any number greater than two
* columnname:\`<> 0 2\` - matches any value between the two given numbers or dates. In this case only 0, 1 and 2 would be matched.

### Full text searching

As well as a primary key, your tables may have one or more FULLTEXT indexes. You do not need to specify these column(s) unless you want to search only one of a set of FULLTEXT indices. Instead your query string could just include the text you wish to search for in these indices.

```PHP
$table=new DataBaseTable('test');
$query=$table->getData('some search text');
$data=$query->fetch();
```

You can still provide columns to search in if you want.

```PHP
$table=new DataBaseTable('test');
$query=$table->getData('some search text date:`<> 2021-12-05 2021-12-16`');
$data=$query->fetch();
```

This would search for the text 'some search text' in any data with dates between 05 Dec 20121 and 16 Dec 2021. The power of these queries are up to your imagaination and the use of operators. But what if you want to return only the first five rows of a query or limit the amount of columns shown? This method allows for this and more!

## Options beyond the Query String

The full options for this method is quite extensive:

* $query - this is the query string discussed earlier
* $cols - accepts an array of column names, your results will only *show* daata in these columns, but *any* column can be used in your query string
* $sort - this is a column name and an operator passed as a single string, data will either be sort in ascending order, if given the '<' operator, or descending order if given the '>' operator, by the column name that appears **before** the operator.
* $limit - an integer, result will not exceed this number!
* $offest - normally query starts at the first matched item, this integer can change that behavior. when paired well with a limit it can be used for multi-page results.
* $fulltextcols - an array similar to the cols array, but these specify columns set as FULLTEXT indices. This is mostly here in case you can errors with full text searching.

Finally, here is one last example which puts all of this together:

```PHP
$table=new DataBaseTable('test');
$query=$table->getData('some search text',array('name','date'),"date >",10,10,array('text'));
$data=$query->fetch();
```

This example searches for "some search text" and returns only the values of columns "name" and "date" sorted in decending order by date. The result start and the tenth item and are limited to 10 results. Additionally we specify that the column "text" is our FULLTEXT index. As you can see the method is vary powerful but only if you need it to be, simple queries can also be simple to execute.

# DataBaseTable::getByQuery

If you are more familiar with SQL queries and don't need the power or security of the getData method, you can simply provide your own query statement to instead of all the options above. Please note that this method differes from PDO's query method by supplying the first part of the statement for you. So you need only supply the part after the table name.

Given the following SQL statement
```SQL
SELECT * FROM `myapp`.`myapp_test` WHERE `id` = 1;
```
You would use this method like so
```PHP
$table=new DataBaseTable('test');
$query=$table->getByQuery("WHERE `id` = 1");
$data=$query->fetch();
```
Of course this is a rudementary example and could simply be done with the above method like so:
```PHP
$table=new DataBaseTable('test');
$query=$table->getData("id:`= 1`");
$data=$query->fetch();
```
But the power here rests solely on your knowledge of SQL.

# DataBaseTable::updateData

The getData method was the most complex, from here on they usually only take a single option. This is no exception. This method takes an array of columns as keys and values. If one of these columns is the primary key it will use that to select a row and use the rest of the array to update that row's content.

Say you had a row that looked like this
```TXT
+----+----------+------------+-------------------+
|num | name     | date       | text              |
+----|----------|------------|-------------------+
|1   | example  | 2021-12-10 | some example text |
+----|----------|------------|-------------------+
```
and say the column 'num' is your primary key. you could then build an array like so:
```PHP
$data['id']=1;
$data['name']="new example";
$data['text']="some better example text";
```
This can than be used to update the data you already have simply by passing it as the sole option for this method:
```PHP
$table=new DataBaseTable('test');
$num=$table->updateData($data);
```
If it worked the value of $num would be 1 and the new data would read
```TXT
+----+--------------+------------+--------------------------+
|num | name         | date       | text                     |
+----|--------------|------------|--------------------------+
|1   | new example  | 2021-12-10 | some better example text |
+----|--------------|------------|--------------------------+
```

Those familiar with how PHP handles form data can see the power of this method's approach as, given the right form data, you could directly pass that array to this method and have it update a row in your database.

# DataBaseTable::deleteData

If you wanted to delete the following data rather than update it you could use this method instead.
```TXT
+----+----------|------------+-------------------+
|num | name     | date       | text              |
+----|----------|------------|-------------------+
|1   | example  | 2021-12-10 | some example text |
+----|----------|------------|-------------------+
```
Like with the above method you *could* build your array like so:
```PHP
$data['id']=1;
$data['name']="new example";
$data['text']="some better example text";
```
However, much of that is ignored. So instead, we'll show you how to execute a simple delete operation.
```PHP
$table=new DataBaseTable('test')
if ($table->deleteData(array('num'=>'1')))
{
    //tell the user it worked
}
```

Of course this method is not done this way just for consistency, it also means you can use a simple HTML form to execute the operation by passing the form array directly to the method.

# DataBaseTable::putData

Say you want to add the following array as new a new row to your 'test' table:
```PHP
$data['name']="best example";
$data['date']=date("Y-m-d");
$data['text']="this is the best example so far!";
```
This is extremely easy
```PHP
$table=new DataBaseTable('test');
$num=$table->getData($data);
```
Once again $data could come directly from an HTML form.

# DataBaseTable::emptyData

If your application requires you to implement a function where you completely empty a table's data *without* removing the table itself, this method is exactly what you need. It takes no arguments and simply deletes every row in a table and resets any auto_increment values. It works like so

```PHP
$table=new DataBaseTable('test');
if ($table->emptyData())
{
    //do something
}
```

# DataBaseTable::dump

This method is designed to dump the data within a table into a text file that can be downloaded later it takes only two options, a type (similar to the one in [DataBaseSchema::createBackup](https://github.com/jjon-saxton/dataconnect/wiki/DataBaseSchema#databaseschemacreatebackup)) and/or a file name. If you wanted to dump the contents of your test table *before* you emptied it into an .sql file you could do so like this

```PHP
$table=new DataBaseTable('test');
if ($table->dump('sql','./test.bak.sql'))
{
    //do something, maybe direct the browser to download the file
}
```

# DataBaseTable:drop

This method will complete remove a table. You should be careful when doing so. Consider implementing checks to ensure the user wants this done as it is non-recoverable. If you want to use it, however, it is very easy.

```PHP
$table=new DataBaseTable('test');
if ($table->drop)()
{
    //do something
}
```