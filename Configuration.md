# Configuration

If you installed ConKit to serve more then one applicator/website then you got two places where you can setup you configuration.

- Globally for the whole framework in file "config.php" in "core" folder.
- Locally for the certain application in file "index.php".

If your installation serves one and only application/website then it does not matter where you change configuration. But remember that local configuration always overrides global one.

Beside reserved names you may add any other to serve needs of your application.

To set and read configuration item use [`core::config()`](class-core#coreconfig-name--value-).

## Reserved names

Configuration name  |  Description
--------------------|---------------
module-var      | Name oh HTTP variable which carries module name
default-module  | Which module called by default
pre-module      | Module automatically shown before requested module
post-module     | Module automatically shown after requested module
pre-model       | Model with code ran automatically in the beginning
post-model      | Model with code ran automatically at the end
template-prefix | Prefix before [template](Home#conkit-dictionary) name in order to build path to the file
template-suffix | Suffix after [template](Home#conkit-dictionary) name to add file extensions, etc.
model-prefix    | Prefix before [model](Home#conkit-dictionary) name in order to build path to the file
model-suffix    | Suffix after [model](Home#conkit-dictionary) name to add file extensions, etc.
log-file        | Path and name of the log file. If not set, then logging disabled
error-reporting-lo | Error reporting  level in FW internal code-base
error-reporting-hi | Error reporting  level in custom application code
session-vars     | List of pre-registered session variables which filters and populates input request either session set or not. If list is set session will start then always. Structure of the item see [`core::filter()`](class-core#corefilter-value-rule-).<div>array(<div>&nbsp;&nbsp;'currency' => array('range' => array('GBP','EUR','USD'))</div>);</div>
cookie-vars     | List of pre-registered cookies which filters and populates input request either cookies set or not. Structure of the item see [`core::filter()`](class-core#corefilter-value-rule-) with additional "expire".<div>array(<div>&nbsp;&nbsp;'curr' => array('range' => array('GBP','EUR','USD'), 'expire' => 0),</div><div>&nbsp;&nbsp;'order' => array('range' => array('asc','desc'), 'expire' => 0)</div>);</div>
jquery          | URL to Jquery library local or CDN. Useful with [`core::prepend()`](class-core#coreprepend-target-type-value-)
cms-realm       | String with realm text for basic HTTP authorization
cms-fcolor<br>cms-bcolor<br>cms-pcolor | Color palette for CMS graphical elements. When change force browser to refresh cache (Ctrl-F5)
cms-users       | An array with user credentials:<div>array(<div>&nbsp;&nbsp;'user1' => array('password' => 'pass1', 'attr' => ''),</div><div>&nbsp;&nbsp;'user2' => array('password' => 'pass2', 'attr' => '')</div>);</div>
cms-user-check  | Alternative to embedded way to check user on login. It carries name of the function which does the task. The function accepts two parameters (username and password) and returns string with the user attribute or *false* if login is incorrect

