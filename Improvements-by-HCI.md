## Mejoras identificadas por equipo de HCI

### Posibles mejoras aplicación APP Línea Llenado-Vaciado 

- Cuando se desea realizar un cambio de lotes es necesario vaciar la línea completa para
poder realizar el cambio de lote. Se podría buscar una alternativa que permita realizar
el cambio de lote sin necesidad de realizar el vaciado de la línea.
- Al realizar el vaciado de un lote el operador indica en la aplicación de la línea el lote que
será vaciado, sin embargo, en la línea no se realiza una verificación de que realmente el
pallet montado en la línea coincida con el lote que se desea vaciar. Se podría crear un
mecanismo que impida que un pallet con un número de lote que no coincida con el lote
que se indicó que sería vaciado se procese.
- En los logs de la aplicación debería incorporarse los resultados del registro que será
almacenado en la base de datos de forma tal que si por algún error fuera imposible
guardarlos en la base de datos y la línea continúa su labor esos valores puedan ser
consultados e insertados posteriormente en la base de datos.
- Actualmente en aras de agilizar el proceso de llenado o vaciado de los barriles en algunas
ocasiones algunos de los pallets son procesados por fuera de la línea. Estos pallets
procesados no son registrados en la base de datos.
- Es necesario realizar una revisión total del código y del flujo en busca de la posibilidad
de optimizar el mismo y de garantizar que puedan ser incorporadas mejoras y nuevas
funcionalidades.
- Cuando un pallet sale por cualquiera de las líneas de llenado o vaciado (zonas 2 o 4) sin
antes haberse registrado en las zonas de entrada de dichas líneas (zonas 1 o 3
respectivamente) debería emitirse alguna alerta que indique que esa información falta
por registrarse en la base de datos. Una posible solución a este problema podría ser una
funcionalidad en la aplicación del Tablet que permita de forma manual incorporar ese
registro a la base de datos.


## Posibles mejoras aplicación HavanaTablet 

- En la opción “Regrabar Tag”, al leer la información del Tag, los campos: lote, fecha y
peso deben ser editables para poder introducir o modificar los valores de búsqueda del
Tag.
- Es necesario que el sistema muestre un mensaje indicando cuando no es posible
conectarse a la base de datos para procesar los valores leídos. Ej. en la opción “Historial
de Barriles” si se pierde la conexión con la base de datos al realizar la lectura del tag por
RFID no se muestra ningún registro o mensaje pudiendo confundir que el tag no tiene
registros.
- En la ventana “Historial de barriles”, si el lector de transponders no ha sido conectado y
se selecciona la opción “Escanear transponder” debería mostrar un mensaje similar a la
opción “Leer transponders” que informe que el lector no está conectado. De forma
similar sucede en la opción “Sustituir Tag/Escanear RFID”.
- La interfaz de usuario no es amigable, ya que no es posible diferenciar en ocasiones los
botones de los campos de texto. Se debería diferenciar los componentes de la pantalla
para que los mismos sean perfectamente identificables por el usuario.