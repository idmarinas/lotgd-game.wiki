[TOC]

# Requirements

* PHP:
  * IDMarinas Edition <= 2.6.0 -> require >= PHP 5.6
  * IDMarinas Edition >= 2.7.0 require PHP >= 7.0
* Database Mysql/MariaDB (Using Zend\\DB component for connect to DB)

# Configuration


* Install Composer. I recomend a globaly installation. See: ([Instructions](https://getcomposer.org/doc/00-intro.md))
* Install NodeJS. ([Download and Install](https://nodejs.org/en/download/))


# Dependencies
* Of Composer, run command in terminal:
    * If you install globally: `composer install` them can use `composer update` for update dependencies.
* Of NPM, run command in terminal:
    * `npm install` them can use `npm update` for update dependencies.

> You need to run the `composer update` and `npm update` command on a regular basis to keep the application dependencies updated, it is advisable to update the dependencies before executing the application build command.

# Build application
Before copy files in your server you need build the applitacion.
> By default application compile Jade theme. If not use de argument `--theme`

## Build for development
This command prepare all files for use in development mode, this mean that all .js, .css files NOT are minimized.
```
#!terminal
$ gulp
```

### Compile with other theme
Compile your own theme, you can use `--theme jade` changing 'jade' for the name of your theme.
```
#!terminal
$ gulp --theme jade
```

## Build for production
This command prepare all files for use in production mode, this mean that all .js, .css files ARE minimized.
```
#!terminal
$ gulp --env production
```

### Compile with other theme
Compile your own theme, you can use `--theme jade` changing 'jade' for the name of your theme.
```
#!terminal
$ gulp --env production --theme jade
```

## Compile only the theme
For compile only the theme and not all you can use the following command:
```
#!terminal
$ gulp theme --theme jade
```
> Result are in `dist/themes`


# Installation
When finish all tasks of building of the application, you can copy ALL files in directory `dist` in your server.
Now only need use your web browser to install the game as before.


# Other
* See CHANGELOG for more information of changes to code ([Changelog](https://bitbucket.org/idmarinas/lotgd-game/src/master/CHANGELOG.md))
* See README for additional information ([Readme](https://bitbucket.org/idmarinas/lotgd-game/src/master/README.md))


# About
* IDMarinas Edition uses pieces of code of Oliver Brendel ([NB Core](http://nb-core.org))
* Components used in IDMarinas Edition
    * Components of [Zend Framework](https://zendframework.github.io)
    * User interface [Semantic UI Framework](http://semantic-ui.com/)
    * Templates system [Twig](http://twig.sensiolabs.org)
    * A simple JavaScript popup boxes [SweetAlert2](https://limonte.github.io/sweetalert2/)
    * A simple CronJob manager [Jobby, a PHP cron job manager](https://github.com/jobbyphp/jobby)
    * Toastr, Javascript library for non-blocking notifications. [toastr](https://codeseven.github.io/toastr/)
    * Jaxon-PHP, Easily create Ajax applications with PHP. [Jaxon](https://www.jaxon-php.org)