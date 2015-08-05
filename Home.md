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

### core::req( $name [, $value] [, $storage] [, $expire] )


