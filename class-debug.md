# Class debug

Its name says for itself.

## debug::dump( $value )

It is very similar but different from the stock `var_dump`. Firstly it outputs information in better form. Not beauty-wise but you get more valuable information.

Secondly it may output objects with cross-links and never fall into eternal recursion.

## debug::log( value1 [, value2] ... )

Writes simple debug log of whatever passed in. Location of log is configurable. See "log-file".