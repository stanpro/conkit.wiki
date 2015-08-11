# Class sql

We offer simple optional wrapper around standard PHP's `mysqli`. No complication in form of multiple connections, other database options. Just take it or leave it.

## sql::connect( $host, $user, $password [, $dbName] )

Returns boolean success for the connection.

## sql::getRows( $query [, $keyCols] )

This function executes given SELECT query an returns array of selected rows. We noticed that in thumping majority of the cases retrieve all rows at once not playing games one row at a time. So we do.

Additionally you can provide key column key and yor result will be indexed according to that column and you can easily access certain row.

    sql::getRows( "SELECT ..." , "id" )

You can also use several indexes and resulting array turns into multidimensional.

    sql::getRows( "SELECT ..." , array("category","id") )

## sql::getRow( $query )

When you alway expect only single result this function returns single row not wrapped into another array. "LIMIT 1" we add for you automatically.

## sql::getValue( $query )

When you expect only single piece of data.

## sql::query( $query )

For every other cases when no data retrieved. Though it returns number of effected rows or new auto increment ID in case of INSERT.

## sql::data( $value1 [, $value2] [, $value3] ... )

Sets data before query to fill placeholders.

## sql::lastQuery()

Returns last query executed. It is rather for debug purposes.

## Placeholders

Typical case of placeholder usage:

```php
    sql::data($id);
    $result= sql::getRow("SELECT * FROM `users` WHERE `userid`=?i");
```

```php
    sql::data($username, $id);
    sql::query("UPDATE `users` SET `username`=?w8 WHERE `userid`=?i");
```

```php
    sql::data($userdata); //$userdata is associative array
    sql::query("INSERT INTO `users` SET ?");
```

Nomenclature of symbols after "?" is the same as in [`core::filter()`](class-core#corefilter-value-rule-). Additionally can use:
- "d" symbol convert UNIX time to MySQL DATETIME
- numeral symbols limits value length to the given number 

