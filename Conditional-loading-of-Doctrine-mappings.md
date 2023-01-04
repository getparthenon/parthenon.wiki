One of the core principles of Parthenon is to provide a performant and scalable foundation to build upon. To allow for that modules have to be enabled and without being enabled they should have no effect to the application. With there being many parts of Parthenon that use Doctrine ORM and/or ODM, it's important that these aren't loaded unless that module is enabled. Here we'll explain how we handle this and why we handle it in that way.

## Understanding Symfony Doctrine Autoloading

Symfony will autoload Doctrine mappings for a bundle if they're found in the `resources/doctrine/` folder. To avoid this doctrine mappings are held in `resources/doctrine-mappings` and then stored in folders for each module.

## Doctrine Compiler Pass

All compiler passes are added in the `Parthenon\ParthenonBundle` class. 