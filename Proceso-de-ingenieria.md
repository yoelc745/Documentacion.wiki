# Documentación del proyecto Havana_Club_International SJ


## 1. INTRODUCCIÓN

### 1.1 Propósito

El propósito de este informe es documentar los aspectos técnicos referidos a las herramientas utilizadas en la implementación de la aplicación  y   registrar los diferentes diagramas que componen el proceso de la línea de llenado y vaciado de barriles de la empresa Havana Club de La Habana. La aplicación desarrollada por el proveedor Ekinsa, tiene como objetivo principal, captar de forma automática en una base de datos la información asociada al pesaje de las paletas que intervienen en el proceso.

## 2. DESARROLLO

### 2.1 Lista de dependencias del sistema

Framework 
.NetFramework 4.8: Es un entorno de ejecución administrado para Windows que proporciona diversos servicios a las aplicaciones en ejecución. Consta de dos componentes principales: Common Language Runtime (CLR), que es el motor de ejecución que controla las aplicaciones en ejecución, y la biblioteca de clases de .NET Framework, que proporciona una biblioteca de código probado y reutilizable al que pueden llamar los desarrolladores desde sus propias aplicaciones. 
Bibliotecas de terceros
DevExpress: Es una herramienta que ofrece a los desarrolladores de aplicaciones una de las suites más completas de componentes de interfaz de usuario (UI) en todas las plataformas . NET tales como Windows Forms, MVC, ASP.NET, Silverlight y Windows XAML.
Nuget.org: Es el administrador de paquetes para . NETO . Permite a los desarrolladores crear, compartir y consumir archivos útiles. Bibliotecas NET. Las herramientas cliente de NuGet brindan la capacidad de producir y consumir estas bibliotecas como "paquetes".

### 2.2 Herramientas Utilizadas

Para la generación de diagramas se utilizó la herramienta Altova UModel Enterprise Edition version 2024.

### 2.3 Diagramas 

**Diagrama de clases:** Este diagrama traza claramente la estructura del sistema al modelar sus clases, atributos, operaciones y relaciones entre objetos.

El diagrama de clases es una herramienta importante en el diseño de software orientado a objetos que ayuda a los desarrolladores a entender la estructura del sistema, definir su estructura, comunicarse de manera efectiva y servir como base para la implementación del sistema.

![APp](https://github.com/yoelc745/Documentacion/assets/150778531/6772099d-4977-46f8-9e6c-af9535704e2f)
_Diagramas de clases/ Havana App_

![Zona](https://github.com/yoelc745/Documentacion/assets/150778531/33eda5e8-0989-4f37-85f0-c8351d8995d4)
_Diagramas de clases/ Zonas_

![Visor](https://github.com/yoelc745/Documentacion/assets/150778531/1144f0b9-c5a4-4555-b1ae-ade47e3387cd)

_Diagramas de clases/ Visor_


**Diagrama de flujo:** Es la representación gráfica del proceso, presentando el modo en que los datos fluyen en el sistema. Se representan todos los pasos, las secuencias y las decisiones del proceso o flujo de trabajo.

El diagrama de flujo de un proyecto es una herramienta importante que ayuda a los miembros del equipo a entender las diferentes etapas y actividades que conforman un proyecto, establecer la secuencia de actividades, identificar las dependencias entre ellas y facilitar la planificación y el control del proyecto.

![LogicaEntradaSecuencial_1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/9a7c1cb7-5bb5-46ab-adbc-ccf7193651c4)
_Entrada Secuencial_

![DiagramaLogicaSalidaSecuencial1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/6488be83-4636-4ecd-855c-6bf0a531e8cf)
_Salida Secuencial_

![DiagramaLogicaTransfer1 0 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/ab6daba3-7bd9-4f20-ad6a-f4eff0193018)
_Tranfer_

**Diagrama entidad-relación:** Es un tipo de diagrama de flujo que ilustra cómo las "entidades", se relacionan entre sí dentro del sistema.

El diagrama entidad relación de un proyecto es una herramienta importante que ayuda a los miembros del equipo a entender las diferentes entidades que conforman el sistema, establecer las relaciones entre ellas, identificar las dependencias entre ellas y facilitar la comprensión y la comunicación del proyecto.

![ER](https://github.com/yoelc745/Documentacion/assets/150778531/2aa9762a-d7de-4a35-894a-b0234718e959)
_Diagramas/ Entidad Relacion_

**Diagrama de componentes:** describe la organización y el cableado de los componentes físicos de un sistema.

En resumen, el diagrama de componentes es una herramienta importante que ayuda a los miembros del equipo a entender los diferentes componentes que conforman el sistema, establecer las relaciones entre ellos, identificar las dependencias entre ellos y facilitar la comprensión y la comunicación del proyecto.

![Coponentes drawio](https://github.com/yoelc745/Documentacion/assets/150778531/08c63023-d53f-4685-8357-57bec727f70a)
_HCI Componentes_

**Diagrama de casos de uso:** Permiten visualizar los diferentes tipos de roles en un sistema y cómo esos roles interactúan con el sistema.

En resumen, el diagrama de casos de uso es una herramienta importante que ayuda a los miembros del equipo a entender quiénes son los usuarios del sistema, qué funcionalidades debe tener el sistema para satisfacer sus necesidades, cómo interactúan los usuarios con el sistema y cómo se relacionan las diferentes funcionalidades del sistema con los usuarios.

![Habana Club](https://github.com/yoelc745/Documentacion/assets/150778531/c005d9b0-1ed8-45b1-bc87-29792dc178a3)
_HCI Actores_

**Diagrama de secuencia:** muestra la secuencia de mensajes pasados ​​entre objetos . Los diagramas de secuencia también pueden mostrar las estructuras de control entre objetos.

En resumen, el diagrama de secuencia es una herramienta importante que ayuda a los miembros del equipo a entender la secuencia de eventos, el flujo de datos, los objetos involucrados y cómo se produce la interacción entre ellos en un sistema.

![SequenceDiagram BasculaProcess](https://github.com/yoelc745/Documentacion/assets/150778531/95868814-64dd-4196-8bec-4d83a8b21e8d)
#### _Lógica Báscula_

![SequenceDiagram Consola](https://github.com/yoelc745/Documentacion/assets/150778531/79ace27e-44d4-429f-984d-4befbb958e1e)
_Lógica Consola_

![SequenceDiagram ZonaLinea](https://github.com/yoelc745/Documentacion/assets/150778531/1c542039-36ce-4dd4-a537-2355f71417c8)
_Lógica Zonas_

![SequenceDiagram WriteVariable](https://github.com/yoelc745/Documentacion/assets/150778531/fc92e63c-9d4f-41da-86a8-5a1bb675d9e3)
_Lógica PLC_

**Diagrama de actividades: ** El diagrama de actividades es otra herramienta utilizada en el diseño de software para representar el flujo de actividades en un proceso.

En resumen, el diagrama de actividades es una herramienta importante que ayuda a los miembros del equipo a entender las actividades, el orden en que se realizan, las decisiones que se toman, los recursos necesarios y cómo se puede optimizar el proceso.

![Activity-HCI](https://github.com/yoelc745/Documentacion/assets/150778531/68a6f091-16a5-40b3-b73b-53225935e0b1)
_HCI Proceso de Linea_


## 3. Documentación técnica - Especificación API

https://github.com/yoelc745/Documentacion/tree/main/hci-llenado-vaciado-libs


## 4. Aspectos relevantes

### 4.1 Mejoras identificadas

### Mejoras identificadas por equipo de HCI

#### Posibles mejoras aplicación APP Línea Llenado-Vaciado 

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


#### Posibles mejoras aplicación HavanaTablet 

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

### Sugerencias de mejoras para el proyecto Havana Club por Avnagenio

- Centralización y reorganización de las dependencias del proyecto.

En su estado actual, el código del proyecto tiene un alto número de dependencias que se hallan dispersas en múltiples lugares, muchos de los cuales son referencias que dependen de una configuración específica de la estructura de directorios del proyecto. Centralizar estas dependencias en un repositorio específico cuya localización respecto al proyecto principal no varíe, constituye una potencial mejora.

- Eliminación de referencias y código no utilizado.

Actualmente, el código del proyecto está salpicado de características a medio hacer, que estaban siendo implementadas pero se tomó la decisión de no darles continuidad. Este código a medias ofusca y hace más engorrosa la comprensión y el mantenimiento del código del proyecto. En el futuro, una vez que el proyecto se halle en un estado satisfactorio, puede ser posible re-evaluar la implementación de esas características.

- Actualización tecnológica.

El proyecto está implementado usando la versión 4.8 del .NET Framework. El estado del arte de la tecnología actual está muy por delante de esa versión, y una posible mejora del proyecto sería actualizar este proyecto a los estándares actuales. Nota: esto podría implicar una refactorización de gran envergadura de todo el proyecto.

- Resolución de no conformidades existentes.

El proyecto tiene definidas actualmente un grupo de no conformidades que atentan contra el buen funcionamiento del proceso de adquisición y almacenamiento de datos. La resolución puntual de éstas no conformidades constituye una mejora potencial. Dichas resoluciones pueden variar en complejidad, pudiendo requerir grandes modificaciones a la arquitectura del proyecto. La evaluación de dichas complejidades se escapa al ámbito de este documento, y deben ser valoradas puntalmente.

### 4.2 Problemas identificados

#### Deficiencias aplicación HavanaTablet

Luego de la revisión y pruebas de la aplicación HavanaTablet se detectaron un conjunto de no conformidades que no fueron cubiertas por sus desarrolladores (EKINSA) y que en gran medida atentan contra el correcto funcionamiento de la misma. A continuación, se relacionan estas no conformidades:

- Cuando la aplicación una vez abierta pierde la conexión con la base de datos se vuelve inoperable.
- En la opción “Regrabar Tag”, al leer la información del Tag, los campos: lote, fecha y peso deben ser editables para poder introducir o modificar los valores de búsqueda del Tag.
- Cuando el lector de transponders se desconecta de la aplicación, esta deja de funcionar hasta que el dispositivo vuelve a estar en línea y enlazado.
- Cuando el sistema se encuentra procesando una lectura (por ejemplo, realizando una búsqueda en la base de datos) debe mostrar un mensaje indicativo (un loader) que indique que el sistema está procesando una solicitud y el usuario debe permanecer a la espera.
- Si el lector RFID se desconecta de forma reiterada de la aplicación o esta es reiniciada pueden ocurrir errores de sincronización entre los dispositivos, siendo necesario reiniciar el sistema del Tablet.

#### Deficiencias aplicación APP Línea Llenado-Vaciado

Luego de la revisión y pruebas de la aplicación App Línea de Llenado Vaciado se detectaron un conjunto de no conformidades que no fueron cubiertas por sus desarrolladores (EKINSA) y que en gran medida atentan contra el correcto funcionamiento del flujo y el almacenamiento de los datos. A continuación, se relacionan estas no conformidades:

- Cuando la aplicación luego de iniciada y en funcionamiento pierde la conexión con la base de datos, la línea continúa su funcionamiento y la aplicación no muestra un mensaje indicando lo sucedido. Actualmente solamente se guardan en los ficheros de logs un conjunto de excepciones correspondientes a los intentos de conexión con la base de datos. Los registros correspondientes a los pallets se pierden (no son registrados en la base de datos).
- Existe la posibilidad de duplicidad de registros. Aunque se ha definido un margen de 50 kg de diferencia entre los registros de un pallet para que este no se registre de forma duplicada se puede dar el caso de que un pallet se atraviese en la línea y que el sistema realice varias pesadas que superan los 50kg de diferencia entre ellas y por ende ese pallet se registra de forma reiterada en la base de datos.
- Cuando la electricidad en la planta de llenado / vaciado falla, ocurre una desincronización entre la línea (pesas y PLC) y la aplicación de la línea (App desarrollada por EKINSA). Luego de restablecida la electricidad se requiere de la acción manual de los operarios para reiniciar las pesas, el PLC y la aplicación de la línea. En ocasiones este procedimiento puede tardar algunos minutos, pues es necesario realizarlo varias veces si no se logra una sincronización correcta. Es necesario analizar este proceso de sincronización de los artefactos presentes en aras de conseguir una optimización del proceso y la posibilidad de simplificarlo.


## 5. Herramientas

### 5.1 Edicion y revision de codigo

### 5.2 Documentacion del codigo

#### DOCFX
DocFX es un generador de sitios estáticos de código abierto que puede generar documentación a partir del código fuente, así como de archivos Markdown.
Docfx se puede utilizar como generador de sitios estáticos, pero el valor real de la herramienta está en reunir páginas de documentación estática y documentación de API .NET. Docfx admite proyectos de C# y VB (aunque actualmente la salida de la herramienta se limita a la sintaxis de C#) y se basa en la [sintaxis de comentarios XML](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/) establecida desde hace mucho tiempo para C# (y [de manera similar para VB](https://learn.microsoft.com/en-us/dotnet/visual-basic/programming-guide/program-structure/documenting-your-code-with-xml) ).

### 5.3 Modelado de datos