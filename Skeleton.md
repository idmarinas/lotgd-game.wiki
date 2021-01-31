# :star2: Game Skeleton version 5.0.0 and up

With version _4.4.0_ a skeleton is included to start creating your game customization. It is not necessary to modify any file of the core of the game and it comes with the necessary commands to be able to make your customization.

### Info updated for each version
See [Readme of local Skeleton](https://github.com/idmarinas/lotgd-skeleton/blob/master/README.md) for additional information.

## Requeriments
-   Download the latest file for the version to be installed from [lotgd-check-requeriments.php](https://github.com/idmarinas/lotgd-game) to check your server
-   See [Readme of Core](https://github.com/idmarinas/lotgd-game/blob/master/README.md) for additional information.

## First steps

-   You need have installed `npm`, `composer` and `gulp` as global commands.

    >   _Gulp_ globally, run command `npm install gulp-cli -g`
    >   _Composer_ globally see https://getcomposer.org/download/

### Method 1

-   Run command `composer create-project idmarinas/lotgd-skeleton MyCustomLoTGD` to create a skeleton of LoTGD Core
    >   It will create a MyCustomLoTGD directory with a new LoTGD Core application inside.
-   Run command `npm install` for install all nodes packages.
    -   Note: When Fomantic Ui asks you to install, select "Skip install" and then accept everything.
    -   Not is necesary install in proyect folder.

### Method 2

-   Clone repository in your directory.
-   Run command `composer install` for install all composer packages.
-   Run command `composer lotgd:skeleton:prepare`
    -   This copy files to `_core_files/` folder for you.
    -   Olso copy files needed for commands in your `MyCustomLoTGD` directory.
-   Run command `npm install` for install all nodes packages.
    -   Note: When Fomantic Ui asks you to install, select "Skip install" and then accept everything.
    -   Not is necesary install in proyect dir.

## Prepare your custom LoTGD

-   Now only need prepare all your customizations and modules

## Prepare for deployment

-   Run command `npm run lotgd-dev` for build a version for development server, located in `dist/dev/`
-   Run command `npm run lotgd-prod` for build a version for production server, located in `dist/prod/`

### Install in PRODUCTION server

1.   Upload files of `dist/prod/` folder to your server.
2.   Run command `composer install` 
3.   Run command `composer dump-env prod`
    -   This create a file `.env.local.php`
    -   Change permits of this file to only read.
4.   Run command in your server `php bin/console lotgd:install`
    -   This proceeds with a clean install or upgrade.
    -   Answer questions and wait to finish.

## Tips
-   **Composer and Package**
    -   You can add new dependencies as your project needs them, but do NOT remove any of the default ones.
    -   Note: Please do not change the versions of the dependencies.


[Skeleton for version 4.4.0 to 4.12.0](https://github.com/idmarinas/lotgd-game/wiki/Skeleton-4)