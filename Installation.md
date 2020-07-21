# Install PRODUCTION version

-   Descomprime y sube a tu servidor todos los archivos.
-   Inicia la instalación del juego accediendo a la URL: `https://your.site/install.php`
-   Sigue todos los pasos que se muestra en pantalla.
-   Errores conocidos:
    -   Al acceder a tu instalación se registra un error de que no se encuentra una clase (o varias). Por ejemplo `Lotgd\Local\Entity\ModInventory`
        -   Principalmente son errores de que no se encuentran clases de módulos.
        -   Solución:
            -   Borra la carpeta `vendor/`
            -   Ejecuta `composer install --no-dev --prefer-dist --no-interaction --optimize-autoloader --no-plugins --no-scripts` en la carpeta de instalacción del juego en tu servidor, esto
        -   Esto deberia solucionar el problema.
