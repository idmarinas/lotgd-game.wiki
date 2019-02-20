### :wrench: Build for production

Es posible construir LoTGD para usarlo en un entorno de producción.
Esto construye LoTGD de la siguiente manera:
-   Todos los archivos son copiados bajo la carpeta `dist`
    -   El contenido de esta carpeta es el que tiene que ser copiado en tu servidor de producción.
        -   Esta es la versión que se debe usar en tu servidor live.
-   En esta construcción la carpeta `vendor/` es copiada también a la carpeta `dist/`
    -   Durante el proceso el script ejecuta un comando `composer` que optimiza la carpeta `vendor/` y elimina las dependencias de desarrollo.
-   Se minifica y comprime los archivos JS
-   Se realiza una limpieza de archivos innecesarios
-   Se realiza una optimización de recursos

Ejecuta el siguiente comando para realizar la contrucción de la versión de producción.
```
gulp --env production
```