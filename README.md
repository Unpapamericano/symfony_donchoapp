# Symfony User Application

A Symfony application organized around a user controller, a user entity, and Composer-managed dependencies.

Start with the controller and follow its entity use. Inspect Composer requirements before installing the project locally.

## Start here

- [src/Controller/UserController.php](src/Controller/UserController.php)
- [src/Entity/Users.php](src/Entity/Users.php)
- [composer.json](composer.json)

## Install dependencies

From the repository root, run `composer install`. Then use `php bin/console debug:router` to inspect the registered routes.
