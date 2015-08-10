# Class core

Main part of the framework consists of the following methods:

### core::start()

Called once in `index.php`. See well commented index sample file in the package. No parameters, no returns.

### core::config( $name [, $value] )

Retrieves value from the configuration elements pool or sets one if `$value` given. This configuration pool may be used by the framework itself and by a custom application made with Conkit. The only condition not to fall into [reserved names](reserved-configuration) taken by the framework. 

Recommended place to define configuration is `index.php`. Same of configuration already defined in `config.php` file in `'core'` directory. It is useful if one copy of core serves several applications. Configuration defined in `index.php` override those set in `config.php`.

Full list of the [framework reserved configuration names](reserved-configuration)

### core::req( $name [, $value] [, $storage] [, $expire] )

Unified pool of HTTP request data. Attention! Conkit mixes all incoming data (GET, POST, SESSION, COOKIE) in one place. On our opinion business logic of the application doesn't need to know exact source.

Of course combination is not done blindly, no one can fake session data submitting it by GET. All rules done once in configuration and then can be forgotten.

if `$value` given it is sets the data, otherwise retrieves it. 

When set new value `$storage` can be `'session'` or `'cookie'` or omitted. Parameter `$expire` is only for cookie storage. It can be UNIX time stamp when cookie expired or number of seconds from current time till expiration or 'YYYY-MM-DD HH:MM:SS' formatted string. By default it is 0 meaning expiration on browser closure.

Note that session starts only when necessary and fully automatically. Therefore application logic is free of caring about such system details.

### core::reg( $name [, $value] )

Retrieves value from the global registry or sets one if `$value` given. Registry is the shy version of PHP globals which are damned by developers community.

Your are free to put there any data to pass it between different modules. ConKit also uses it with certain reserved names.

### core::insert( $moduleName [, $param1] [, $param2] ... )

Module may be not the only one at a time called by HTTP request. Any module may act as a sub-module. This function inserts another module at particular place.

As sun as this is kind refurbished `include` in order to retrieve arguments in sub-module you need use special tool. See `core::args()`.

### core::model( $modelName [, $param1] [, $param2] ... )

Sometime you may need to use functionality excerpted to a separate model. Then this function calls only model file without calling template.

### core::library( $modelName )

You may create code say set of library functions for the whole application as e separate model file. if you want to include it only at certain places use this function. If you need it available absolutely always see **pre-models** in configuration.

### core::modelName()

Returns module name requested by HTML.

### core::url( $modelName [, $paramName1, $paramValue1] [, $paramName2, $paramValue2] ... )

This function return URL created from arguments. The way how arguments organized look not very OOPish but simple and less diffuse. `$paramNameX` and `$paramValueX` always go in pair and give `&paramName=value` as result. The pair `"#"`, `"anchorName"` is also axepted.



...more documentation to come...