In order to avoid the unrequired overhead for users who only wish to use certain functionality Parthenon only loads functionality when it's enabled. This includes services and doctrine mappings.

## Avoid Symfony Autoloading

Symfony will autoload Doctrine mappings for a bundle if they're found in the `resources/doctrine/` folder. To avoid this doctrine mappings are held in `resources/doctrine-mappings` and then stored in folders for each module.

## Doctrine Compiler Pass

All compiler passes are added in the `Parthenon\ParthenonBundle` class. 