# Class sql

We offer simple optional wrapper around standard PHP's `mysqli`. No complication in form of multiple connections, other database options. Just take it or leave it.

## sql::connect( $host, $user, $password [, $dbName] )

Returns boolean success for the connection.

## sql::getRows( $query [, $keyCols] )

This function executes given SELECT query an returns array of selected rows. We noticed that in thumping majority of the cases retrieve all rows at once not playing games one row at a time. So we do.

Additionally 