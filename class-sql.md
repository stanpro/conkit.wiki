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

## sql::lastQuery()

Returns last query executed. It is rather for debug purposes.

## Placeholders?

Placeholder are important part for SQL security. But all existing placeholders are not satisfying for us. unnamed placeholders brings cognitive dissonance. Actual data is in place while position pointer in another. Whenever you change query you need to watch if the list of data still accordingly.

Named placeholders removes such problem but got another. All call for the query became wordy and bulky. Instead  if simply put a variable you need to organize in array, etc. Too much to type.

So we came out with our own kind placeholders. They are not perfect but satisfying for our work. Syntax of the placeholder is following:

    ::rules::data::

Where "::" are the placeholder brackets. "rules" is set of one-symbol rules applied to the data. And "data" is the actual data proposed initially. For instance: 

    sql::gerRow("SELECT * FROM `users` WHERE `username`==::8::$username::");