Periódicamente hago algún tipo de actualización del firmware de la impresora.

Intentaré explicar el porqué  de los últimos cambios para que se entienda el porqué de cada cosa.

La carpeta [FIRMWARE](https://github.com/DiegoLale/LALITA/tree/master/firmware) contiene los últimos.
# mayo 2018 marlin 1.1.8 modificado.
[descarga de firmware](https://github.com/DiegoLale/LALITA/blob/master/firmware/marlin_may_2018.zip)

## modificaciones del firmware original
Esta es una información técnica para aquellos que quieran saber el por qué de los cambios. No es necesario saber todo esto. Un poquito también es para saber yo por que lo hice... tampoco voy a mentir... de momento. :innocent:

Los numeros de línea son aproximados, bueno, no... son exactos, aunque puede que en una versión diferente no sean exactos, buscando (ctrl + f) los nombres deberían aparecer.

### Fichero: **configuration.h**
_**#define STRING_CONFIG_H_AUTHOR "Diego Lale"**_    (Línea 70 configuration.h) 

"Poseso"... que quién hizo los cambios... en este caso yo mismo. En inglés "jumeidechanges" un poco de cultura, de nada. :wave:

**_#define BAUDRATE 115.200_**    (Línea 114 configuration.h)

No tengo muy claro porqué. Esto es la velocidad a la que arduino se comunica con el ordenador. Por defecto está a 250.000. Yo tengo por costumbre bajarlo a 115.200. Hace años se hacía así  :kissing: :notes: :notes:... empezamos bien... si vamos a quejarnos por todo lo dejo aquí y ya está  :unamused:

**_#define CUSTOM_MACHINE_NAME  "LALITA"_**    (Línea 127 :oncoming_automobile: configuration.h)

Esto sirve básicamente para... nada! Simplemente, en la pantalla y en la información de la impresora, en la consola del programa host, saldrá el nombre... pon lo que quieras... entre comillas... entre comillas que pongas lo que quieras... no! en serio... no digo que no sea exacto... es exacto, pero entre comillas... LOS SIGNOS DE PUNTUACIÓN! deja de vacilar ya. A ver, alma de _"cántabro"_ ... el nombre debe empezar con comillas y terminar con comillas para que arduino sepa que es un String... ¿ya? ¿mejor?... seguimos...

**_#define NOMINAL_FILAMENT_DIA  1.75_**

No es necesario. Realmente este parámetro se utiliza para funciones que la impresora no tiene implementadas, pero no está de más prevenir su implantacion... o se dice su implementación... mmmm... otro dilema :dizzy_face:

 :point_down:Sección **_THERMAL SETTINGS_** (linea 240 configuration.h) :point_down:

**_define TEMP_SENSOR_0 1_**    (Línea 289 configuration.h)

**_define TEMP_SENSOR_BED 4_**    (Línea 294 configuration.h)

Justo antes está la lista de los sensores de temperatura, deberás poner en _TEMP_SENSOR_0_ el que tengas en el hotend y en _TEMP_SENSOR_BED_ el que tengas en la base.


to be continuará o no, vete tu a saber

