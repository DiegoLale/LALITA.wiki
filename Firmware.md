Periódicamente hago algún tipo de actualización del firmware de la impresora.

Intentaré explicar el porqué  de los últimos cambios para que se entienda el porqué de cada cosa.

La carpeta [FIRMWARE](https://github.com/DiegoLale/LALITA/tree/master/firmware) contiene los últimos.
# mayo 2018 marlin 1.1.8 modificado.
[descarga de firmware](https://github.com/DiegoLale/LALITA/blob/master/firmware/marlin_may_2018.zip)

## modificaciones del firmware original
Esta es una información técnica para aquellos que quieran saber el por qué de los cambios. No es necesario saber todo esto.

Los numeros de línea no están puestos en principio, pero con una búsqueda por nombre es fácil de encontrar... no me seas vago.

### Fichero: **configuration.h**
**_#define BAUDRATE 115.200_**

No tengo muy claro porqué. Esto es la velocidad a la que arduino se comunica con el ordenador. Por defecto está a 250.000. Yo tengo por costumbre bajarlo a 115.200. Hace años se hacía así  :kissing: :notes: :notes:... empezamos bien... si vamos a quejarnos por todo lo dejo aquí y ya está  :unamused:

**_#define CUSTOM_MACHINE_NAME  "LALITA"_**

Esto sirve básicamente para... nada! Simplemente, en la pantalla y en la información de la impresora, en la consola del programa host, saldrá el nombre... pon lo que quieras... entre comillas... entre comillas que pongas lo que quieras... no! en serio... no digo que no sea exacto... es exacto, pero entre comillas... LOS SIGNOS DE PUNTUACIÓN! deja de vacilar ya. A ver, alma de _"cántabro"_ ... el nombre debe empezar con comillas y terminar con comillas para que arduino sepa que es un String... ¿ya? ¿mejor?... seguimos...

**_#define NOMINAL_FILAMENT_DIA  1.75_**

No es necesario. realmente este parámetro se utiliza para.