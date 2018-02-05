# Notas WordPress Riegosolar

* Las paginas de Riegosolar están desarrolladas en WordPress. Se trata de páginas de código que se crean y se administran desde la URL: http://www.riegosolar.net/wp-admin/ (admin / la de siempre).

* Existe un ftp para añadir librerias: ftp.riegosolar.net . Usar Winscp, el Moba da errores y deja los ficheros sin datos.

* La estructura principal de wordpress en el ftp es: /public/*. Librerias php de administración. Existe la librería de configuración wp-config.php con la opción de debug desactivado: define('WP_DEBUG', false);. Cambiadolo, muestra todos los errores que normalmente enmascara con una página en blanco si la opción debug está desactivada.

* Se ha añadido una librería PHP para incluir código php puro, fuera de WordPress: /public/includes/wp-riegofuntions.php. 

* Para poder realizar código PHP dentro de WordPress se ha activado un plugin: insert_php.
