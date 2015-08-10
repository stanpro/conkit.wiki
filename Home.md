# What's is under the hood of ConKit

We used several approaches which some other developer may found arguable. But they proven themselves in multiple years of experience and we like to stick to them.

Engine consists from the set of library functions which wrapped in few classes. There is no god object created during run. All methods of the engine classes are static. Complete list of the engine classes:

- [core](class-core)
- [sql](class-core)
- [cms](class-cms)
- [debug](class-debug)

## ConKit dictionary

It is important to get clear with the terms we use in the framework. Every application built with ConKit consists of set of **modules**.

**Module** is logically encapsulated part of the application. Usually one module is one webpage. But module may also include sub-modules.

Physically module consists of two files **model** and **template**.

**Model** is the part of module which does business logic of this particular module, retrieves data from storage and other backstage operations. Therefore normal model file consists of only PHP code.

**Template** is the part of module which visualizes data dug by the model. Physically template looks like HTML file with PHP insertions. We use native PHP templating mechanism.

