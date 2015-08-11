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
template-prefix | Prefix before [template](Home#conkit-dictionary) name in order to build fully qualified path to the file
template-suffix | Suffix after [template](Home#conkit-dictionary) name to add file extensions, etc.
model-prefix    | Prefix before [model](Home#conkit-dictionary) name in order to build fully qualified path to the file
model-suffix    | Suffix after [model](Home#conkit-dictionary) name to add file extensions, etc.