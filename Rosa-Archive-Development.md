The rosa archive framework supports CRUD access to collections of digital book facsimiles on a file system through an API and a command line tool. The digital book content includes high resolution images and metadata. 

The framework will be refactored from the existing modules in the rosa repository.

## Requirements
* Support existing file system content
* Ease migration of content from a file system to a repository.
* Unit test all public methods.
* Make model, API, and command line tool separate maven modules.
* Javadoc on all classes and public methods.

## Code organization

The code is organized into a maven module containing submodules.

Group: rosa  
Artifact: rosa-archive  
Version: 2.0.0-SNAPSHOT    
Modules:
* [[rosa-archive-model]]
* [[rosa-archive-core]]
* [[rosa-archive-tool]]

## Technology
* Java 7
* Use Apache Commons IO instead of homegrown utilities.