# Class core

Main part of the framework consists of the following methods:

### core::start()

Called once in `index.php`. See well commented `index.php` sample file in the package. No parameters, no returns.

### core::config( $name [, $value] )

Retrieves value from the configuration elements pool or sets one if `$value` given. This configuration pool may be used by the framework itself and by a custom application made with Conkit. The only condition not to fall into [reserved names](configuration#reservednames) taken by the framework. 

Recommended place to define configuration is `index.php`. Same of configuration already defined in `config.php` file in `'core'` directory. It is useful if one copy of core serves several applications. Configuration defined in `index.php` override those set in `config.php`.

### core::req( $name [, $value] [, $storage] [, $expire] )

Unified pool of HTTP request data. Attention! Conkit mixes all incoming data (GET, POST, SESSION, COOKIE) in one place. On our opinion business logic of the application doesn't need to know exact source.

Of course combination is not done blindly, no one can fake session data submitting it by GET. All rules done once in configuration and then can be forgotten.

if `$value` given it is sets the data, otherwise retrieves it. 

When set new value `$storage` can be `'session'` or `'cookie'` or omitted. Parameter `$expire` is only for cookie storage. It can be UNIX time stamp when cookie expired or number of seconds from current time till expiration or 'YYYY-MM-DD HH:MM:SS' formatted string. By default it is 0 meaning expiration on browser closure.

Note that session starts only when necessary and fully automatically. Therefore application logic is free of caring about such system details.

Attention regarding session variables which need to be handled secure. Name those variables using dot symbol. For instance "logged.in";

### core::reg( $name [, $value] )

Retrieves value from the global registry or sets one if `$value` given. Registry is the shy version of PHP globals which are damned by developers community.

Your are free to put there any data to pass it between different modules. ConKit also uses it with certain reserved names.

This registry may have reserved names which control flow of the execution:

- **run-naked** -- if you set this variable to *true* then no header or footer will be output. Useful for instance for ajax request 

### core::insert( $moduleName [, $param1] [, $param2] ... )

Module may be not the only one at a time called by HTTP request. Any module may act as a sub-module. This function inserts another module at particular place.

As sun as this is kind refurbished `include` in order to retrieve arguments in sub-module you need use special tool. See [`core::args()`](#coreargs-no-).

### core::model( $modelName [, $param1] [, $param2] ... )

Sometime you may need to use functionality excerpted to a separate model. Then this function calls only model file without calling template.

### core::library( $modelName )

You may create code say set of library functions for the whole application as a separate model file. if you want to include it only at certain places use this function. If you need it available absolutely always see **pre-models** in [configuration](Configuration#reserved-names).

If this library is a class than you can use automatic class load option. In this case name your model **myClass-class** where "myClass" is the name of the class defined in this file and "-class" is conventional addition to avoid naming collisions with other models. When give name to the the file don't forget to wrap "myClass-class" to other things needed for a proper model file. For instance **myClass-class.mod.php**.

### core::modelName()

Returns module name requested by HTTP.

### core::url( $modelName [, $paramName1, $paramValue1] [, $paramName2, $paramValue2] ... )

This function return URL created from arguments. The way how arguments organized look not very OOPish but simple and less diffuse. `$paramNameX` and `$paramValueX` always go in pair and give `&paramName=value` as result. The pair `"#"`, `"anchorName"` is also accepted.

### core::urlAdd( [$paramName1, $paramValue1] [, $paramName2, $paramValue2] ... )

This function return URL created from the current webpage address adding given arguments. If `$paramValueX` set to *null* then `$paramNameX` will be deleted from the current URL. Function without any parameters will return current URL as it is.

### core::redirect( $modelName [, $paramName1, $paramValue1] [, $paramName2, $paramValue2] ... )

This function stop execution and redirects to another module within current application. Parameters are the same as in [`core::url()`](#coreurl-modelname--paramname1-paramvalue1--paramname2-paramvalue2--). If yo need to redirect to any other resource in the net then use [`core:halt()`](#corehalt-code--text-) with appropiate 30X HTTP codes.

### <a name="args"></a>core::args( [$no] )

This function return argument[s] passed to module calling as sub-model (see [`core::insert()`](#coreinsert-modulename--param1--param2--)). `$no` is the number of an argument in the list. Omitting `$no` will return array of all arguments.

### core::vars( $name [, $value] )

This function works petty similar like global registry [`core::reg()`](#corereg-name--value-) except it works with local registry during execution of a module. It is one of the best way to pass data from model to template.

### core::prepend( $target, $type, $value )
### core::prepend( $target, $value )
### core::prepend( $target )

Prepend is the way to pass information to **pre-model** and **post-model**. Even though header semantically goes before body in ConKit pre-model and post-model executed at very end after main module already ran. Firstly you have to define target point and give it name. One of the most used targets is "head".

```html
   <html>
       <head>
           <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
           <?=prepend("head")?>
       </head>
       <body>
           ....
```

Here all you have prepended to the head will be inserted. Samples of prepends:

- core::prepend('head', 'title', 'My text') // will generate `<title>My text<title>`
- similarly for 'description', 'keywords', 'charset', 'favicon'
- core::prepend('head', 'css', 'mystyle.css') // will generate `<link rel="stylesheet" type="text/css" href="mystyle.css" />`
- core::prepend('head', 'js', 'myscrip.js') // will generate `<script type="text/javascript" src="myscript.js"></script>`
- core::prepend('head', 'script', 'alert("Hello");') // will generate `<script>alert("Hello");</script>`
- core::prepend('head', 'jquery') // will connect to jquery library from one of CDN server defined in config
- core::prepend('head', 'Any text') // will insert 'Any text' to the `<head>` section

## core::cms()

This function returns boolean if CMS back-end mode is activated (content manager logged in).

## core::error( $text [, $type=E_USER_NOTICE] )

Triggers PHP-style error with given text.

## core::halt( $code [, $text] )

Complete stops execution and issue given HTTP code together with text. If no text given then standard one for HTTP will be issued.

There are two special case codes:
- For redirect codes 301, 302, 303, 307 `$text` should contain target URL
- For authorization code 401 `$text` should contain name of the realm

## core::filter( $value, $rule )

Test given `$value` against `$rule` and returns value if necessary corrected to comply the rule. Rule is  an array with the following keys:

- **range** -- an array with possible options `array('USD','EUR','GBP')`. First will be assigned if no match. Or it can be string of the following format `"1-8,12,15,17-20"`
- **valid** -- string of combination of following key symbols:
  - **w** -- alphanumeric word
  - **i** -- integer number
  - **h** -- turn special symbols to HTML entities
  - **l** -- convert to lower case
  - **t** -- trim white spaces
  - **@** -- email address
- **size** -- size limit of the string value
- **handler** -- name of a custom function which handles filtering
- **default** -- default value if filters not passed