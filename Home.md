# What's is under the hood of ConKit

We used several approaches which some other developer may found arguable. But they proven themselves in multiple years of experience and we like to stick to them.

Engine consists from the set of library functions which wrapped in few classes. There is no god object created during run. All methods of the engine classes are static. Complete list of the engine classes:

- [core](class-core)
- [sql](class-core)
- [cms](class-cms)
- [debug](class-debug)

