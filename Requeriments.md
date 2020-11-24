### :warning: Before Build and install

The "IDMarinas Edition" core has prerequisites that must be met before it can be installed:

-   PHP version and compatibility with IDMarinas Edition core:
    -   PHP version _**>= 5.6.\***_
        -   IDMarinas Edition _2.6.\*_ and lower
    -   PHP version _**>= 7.0.\***_
        -   IDMarinas Edition _2.7.\*_ to _3.0.\*_
    -   PHP version _**>= 7.1.\***_
        -   IDMarinas Edition _4.0.\*_ to _4.1.\*_
    -   PHP version _**>= 7.2.\***_
        -   IDMarinas Edition _4.2.\*_ and up
    -   PHP version _**>= 7.3.\***_
        -   IDMarinas Edition _4.6.\*_ and up
-   PHP Extensions
    -   bcmath
    -   curl
    -   exif
    -   intl
    -   mbstring
    -   pdo_mysql
    -   session
-   Data base:
    -   MySQL/MariaDB
    -   IDMarinas use Doctrine and zend-db component and ORM for access to data base.
-   Composer:
    -   IDMarinas Edition use composer to install PHP dependencies. I recomend a globaly installation.
    -   See for [Instructions](https://getcomposer.org/doc/00-intro.md) of install Composer.
-   NodeJS:
    -   IDMarinas Edition use NPM to install some dependencies that help to build de application.
    -   See for [Download and Install](https://nodejs.org/en/download/)
-   Gulp:
    -   IDMarinas Edition uses Gulp to perform the build tasks, it is recommended to install the CLI to access the commands in a more comfortable way.
    -   `npm install gulp-cli -g`
-   See `composer.json` for see more requeriments.

-   Download file [Lotgd Check Requeriments](https://github.com/idmarinas/lotgd-game/blob/master/lotgd-check-requeriments-4.2.php) to check your server