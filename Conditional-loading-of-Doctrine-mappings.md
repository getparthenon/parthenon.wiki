One of the core principles of Parthenon is to provide a performant and scalable foundation to build upon. To allow for that modules have to be enabled and without being enabled they should have no effect to the application. With there being many parts of Parthenon that use Doctrine ORM and/or ODM, it's important that these aren't loaded unless that module is enabled. Here we'll explain how we handle this and why we handle it in that way.

## Understanding Symfony Doctrine Autoloading

Symfony has added support for automatically detecting doctrine ORM configuration for a bundle. This is very useful as it allows you to not worry about handling it yourself. 

The way it works is when your bundle is added to a Symfony application it will look for a directory in the bundle source directory that directory is `resources/doctrine`. When it finds that directory it'll load all the files that end with `.orm.xml` into the doctrine mapping configuration.

### Downsides

The downsides of this, for Parthenon, are that it'll load all the files and It also needs the mapping files to be in the root of that directory. Loading all the files would remove the ability to only load doctrine mappings when that module is enabled. And having all the mapping files in the same directory would remove the ability to have them neatly organised.

To work around this Parthenon has its doctrine mappings in the `resources/doctrine-mappings` directory and then stored into sub-directories based on the module they are for.

## Understanding Doctrine Compiler Passes

## Doctrine Compiler Pass

All compiler passes are added in the `Parthenon\ParthenonBundle` class. 