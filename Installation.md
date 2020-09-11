# Install PRODUCTION version

-   Decompress and upload all files to your server.
-   Start the installation of the game by accessing the URL: `https://your.site/installer.php`
-   Follow all the steps shown on the screen.
-   Known errors:
    -   When accessing your installation, an error is registered that a class (or classes) cannot be found. For example 'Lotgd\\Local\\Entity\\ModInventory'.
        -   These are mainly errors of not finding module classes.
        -   Solution:
            -   Delete the 'vendor/' folder
            -   Run `composer install --no-dev --preferer-dist --no-interaction --optimize-autoloader --no-plugins --no-scripts` in the game installation folder on your server, this
        -   This should solve the problem.
