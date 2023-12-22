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


## Deficiencias y posibles mejoras aplicación APP Línea Llenado-Vaciado

### Deficiencias detectadas
Luego de la revisión y pruebas de la aplicación App Línea de Llenado Vaciado se detectaron un
conjunto de no conformidades que no fueron cubiertas por sus desarrolladores (EKINSA) y que
en gran medida atentan contra el correcto funcionamiento del flujo y el almacenamiento de los
datos.
A continuación, se relacionan estas no conformidades:
- Cuando la aplicación luego de iniciada y en funcionamiento pierde la conexión con la
base de datos, la línea continúa su funcionamiento y la aplicación no muestra un
mensaje indicando lo sucedido. Actualmente solamente se guardan en los ficheros de
logs un conjunto de excepciones correspondientes a los intentos de conexión con la
base de datos. Los registros correspondientes a los pallets se pierden (no son registrados
en la base de datos).
- Existe la posibilidad de duplicidad de registros. Aunque se ha definido un margen de 50
kg de diferencia entre los registros de un pallet para que este no se registre de forma
duplicada se puede dar el caso de que un pallet se atraviese en la línea y que el sistema
realice varias pesadas que superan los 50kg de diferencia entre ellas y por ende ese
pallet se registra de forma reiterada en la base de datos.
- Cuando la electricidad en la planta de llenado / vaciado falla, ocurre una
desincronización entre la línea (pesas y PLC) y la aplicación de la línea (App desarrollada
por EKINSA). Luego de restablecida la electricidad se requiere de la acción manual de los
operarios para reiniciar las pesas, el PLC y la aplicación de la línea. En ocasiones este
procedimiento puede tardar algunos minutos, pues es necesario realizarlo varias veces
si no se logra una sincronización correcta. Es necesario analizar este proceso de
sincronización de los artefactos presentes en aras de conseguir una optimización del
proceso y la posibilidad de simplificarlo.
