## Deficiencias aplicación HavanaTablet

### Deficiencias detectadas
Luego de la revisión y pruebas de la aplicación HavanaTablet se detectaron un conjunto de no
conformidades que no fueron cubiertas por sus desarrolladores (EKINSA) y que en gran medida
atentan contra el correcto funcionamiento de la misma.
A continuación, se relacionan estas no conformidades:
- Cuando la aplicación una vez abierta pierde la conexión con la base de datos se vuelve
inoperable.
- En la opción “Regrabar Tag”, al leer la información del Tag, los campos: lote, fecha y
peso deben ser editables para poder introducir o modificar los valores de búsqueda del
Tag.
- Cuando el lector de transponders se desconecta de la aplicación, esta deja de funcionar
hasta que el dispositivo vuelve a estar en línea y enlazado.
- Cuando el sistema se encuentra procesando una lectura (por ejemplo, realizando una
búsqueda en la base de datos) debe mostrar un mensaje indicativo (un loader) que
indique que el sistema está procesando una solicitud y el usuario debe permanecer a la
espera.
- Si el lector RFID se desconecta de forma reiterada de la aplicación o esta es reiniciada
pueden ocurrir errores de sincronización entre los dispositivos, siendo necesario
reiniciar el sistema del Tablet.
