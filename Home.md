# What's is under the hood of ConKit

We used several approaches which some other developer may found arguable. But they proven themselves in multiple years of experience and we like to stick to them.

Engine consists from the set of library functions which wrapped in few classes. There is no god object created during run. All methods of the engine classes are static. Complete list of the engine classes:

- core
- sql
- cms
- debug

## Class core

Main part of the framework consists of the following methods:

### core::start()

Called once in `index.php`. See well commented index sample file in the package. No parameters, no returns.

### core::config( $name [, $value] )

Retrieves value from the configuration elements pool or sets one if `$value` given. This configuration pool may be used by the framework itself and by the application, developed wit Conkit. The only condition not to fall into reserved names taken by framework. 

Recommended place to define configuration is `index.php`. Same of configuration already defined in `config.php` file. It is useful if one copy of core serves several applications. Configuration defined in `index.php` override those set in `config.php`.

Full lust of the [framework reserved configuration names](reserved-configuration)

### core::req( $name [, $value] [, $storage] [, $expire] )

Unified pool of HTTP request data. Attention! Conkit mixes all incoming data (GET, POST, SESSION, COOKIE) in one place. On our opinion business logic of the application doesn't need to know exact source.

Of course combination is not done blindly, no one can fake session data submitting it by GET. All rules done once in configuration and then can be forgotten.

if `$value` given it is sets the data, otherwise retrieves it. 

When set new value `$storage` can be `'session'` or `'cookie'` or omitted. Parameter `$expire` is only for cookie storage. It can be UNIX time stamp when cookie expired or number of seconds from current time till expiration or 'YYYY-MM-DD HH:MM:SS' formatted string. By default it is 0 meaning expiration on browser closure.

Note that session starts only when necessary and fully automatically. Therefore application logic is free of caring about such system details.

### core::reg( $name [, $value] )

Retrieves value from the global registry or sets one if `$value` given. Registry is the shy version of PHP globals which are damned by developers community.

Your are free to put there any data to pass it between different modules. ConKit also uses it with certain reserved names.
