# Documentación del proyecto Havana_Club_International SJ


## 1. INTRODUCCIÓN

### 1.1 Propósito

El propósito de este informe es documentar los aspectos técnicos referidos a las herramientas utilizadas en la implementación de la aplicación  y   registrar los diferentes diagramas que componen el proceso de la línea de llenado y vaciado de barriles de la empresa Havana Club de La Habana. La aplicación desarrollada por el proveedor Ekinsa, tiene como objetivo principal, captar de forma automática en una base de datos la información asociada al pesaje de las paletas que intervienen en el proceso.

## 2. DESARROLLO

### 2.1 Lista de dependencias del sistema

Framework 

- .NetFramework 4.8: Es un entorno de ejecución administrado para Windows que proporciona diversos servicios a las aplicaciones en ejecución. Consta de dos componentes principales: Common Language Runtime (CLR), que es el motor de ejecución que controla las aplicaciones en ejecución, y la biblioteca de clases de .NET Framework, que proporciona una biblioteca de código probado y reutilizable al que pueden llamar los desarrolladores desde sus propias aplicaciones. 

Bibliotecas de terceros

- DevExpress: Es una herramienta que ofrece a los desarrolladores de aplicaciones una de las suites más completas de componentes de interfaz de usuario (UI) en todas las plataformas. NET tales como Windows Forms, MVC, ASP.NET, Silverlight y Windows XAML.

- Nuget.org: Es el administrador de paquetes para .NET. Permite a los desarrolladores crear, compartir y consumir archivos útiles. Bibliotecas NET. Las herramientas cliente de NuGet brindan la capacidad de producir y consumir estas bibliotecas como "paquetes".

|      Biblioteca       | Versión utilizada |       Proyecto en el que se utiliza       |
|:---------------------:|:-----------------:|:-----------------------------------------:|
|  DbDataReaderMapper   |       1.1.0       |                SQLHandler                 |
|    DevExpress.Wpf     |      22.1.5       |                   Zonas                   |
|        log4net        |      22.0.12      | HavanaApp, PLC, SQLHandler, Zonas, Utiles |
|        MaiKit         |      2.11.1       |                SMTPClient                 |
|        MimeKit        |      2.11.0       |                SMTPClient                 |
|     OxyPlot.Core      |       2.0.0       |                   Zonas                   |
|      OxyPlot.WPF      |       2.0.0       |                   Zonas                   |
| Portable.BouncyCastle |      1.8.10       |                SMTPClient                 |
|       S7netplus       |      0.13.0       |                    PLC                    |
|        Sharp7         |      1.1.75       |                    PLC                    |
| SonarAnalyzer.CSharp  |   8.55.0.65544    |      Lector FEIGCOM, ControlConsola       |
|    BrotliSharpLib     |       0.3.3       |              Lector FEIGCOM               |
|  SqlDataReaderMapper  |       1.0.5       |                SQLHandler                 |

### 2.2 Herramientas Utilizadas

#### 2.2.1 Edición y revisión de código

Para la edición e identificación del código se utilizó Visual Studio 2022.
Las principales características de Visual Studio son su multiplataforma, lenguajes de programación, integración con herramientas de desarrollo, depuración avanzada, diseño visual, pruebas automatizadas e integración con la nube.

#### 2.2.2 Modelado de datos

Para la generación de diagramas se utilizaron herramientas como Altova UModel Enterprise Edition versión 2024, Visual Studio Ultimate 2022, Visual Parading versión web, Draw.io versión colaborativa.

En resumen, el objetivo principal de las herramientas de diseño UML es proporcionar una forma estandarizada y visualmente clara de representar modelos de software, lo que ayuda a los equipos de desarrollo a trabajar en conjunto, acelerar el proceso de desarrollo, reducir errores y diseñar software fácil de entender, mantener y modificar en el futuro.

### 2.3 Diagramas 

**Diagrama de clases:** El objetivo principal de los diagramas de clase es representar la estructura estática de un sistema orientado a objetos. Estos diagramas muestran las clases que componen el sistema, sus atributos, métodos y las relaciones entre ellas. El objetivo es proporcionar una visión general del sistema y ayudar a los desarrolladores a comprender cómo las diferentes clases interactúan entre sí. Además, los diagramas de clase también pueden ser utilizados para documentar el diseño del sistema y para comunicar ideas entre los miembros del equipo de desarrollo.

#### _Diagramas de clases/ Havana App_

![APp](https://github.com/yoelc745/Documentacion/assets/150778531/6772099d-4977-46f8-9e6c-af9535704e2f)

#### _Diagramas de clases/ Zonas_

![Zona](https://github.com/yoelc745/Documentacion/assets/150778531/33eda5e8-0989-4f37-85f0-c8351d8995d4)

#### _Diagramas de clases/ Visor_

![Visor](https://github.com/yoelc745/Documentacion/assets/150778531/1144f0b9-c5a4-4555-b1ae-ade47e3387cd)

#### _Diagramas de clases/ HavanaTablet_

<div style="width: 100%; display: flex; justify-content: center;">

![HabanaAPP](https://github.com/yoelc745/Documentacion/assets/150778531/192ef5a4-f77d-4ade-b42a-612d6bf1dceb)

</div>

**Diagrama de flujo:** El objetivo principal de los diagramas de flujo es representar gráficamente el flujo de un proceso o procedimiento. Estos diagramas se utilizan para modelar la secuencia de pasos en un proceso, desde el inicio hasta el fin. Los diagramas de flujo permiten identificar los diferentes pasos que se deben seguir en un proceso, así como los posibles caminos alternativos y las decisiones que se deben tomar en cada etapa. Además, los diagramas de flujo también pueden ser utilizados para documentar un proceso y para comunicar ideas entre los miembros del equipo de trabajo. En resumen, el objetivo principal de los diagramas de flujo es proporcionar una vista clara y detallada del proceso y su secuencia de pasos, lo que ayuda a los usuarios a entender cómo funciona el proceso y cómo se deben realizar las diferentes tareas.

#### _Entrada Secuencial_

![LogicaEntradaSecuencial_1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/9a7c1cb7-5bb5-46ab-adbc-ccf7193651c4)

#### _Salida Secuencial_

![DiagramaLogicaSalidaSecuencial1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/6488be83-4636-4ecd-855c-6bf0a531e8cf)

#### _Tranfer_

![DiagramaLogicaTransfer1 0 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/ab6daba3-7bd9-4f20-ad6a-f4eff0193018)


**Diagrama entidad-relación:** El objetivo principal de los diagramas entidad-relación (ER) es representar la estructura de datos de un sistema en términos de entidades, atributos y relaciones entre ellas. Estos diagramas son utilizados para modelar la información que se almacena en una base de datos y para definir las reglas de negocio que rigen el comportamiento del sistema. Los diagramas ER permiten identificar las entidades clave en el sistema, así como las relaciones entre ellas, lo que ayuda a los desarrolladores a comprender cómo los datos se relacionan entre sí y cómo se deben almacenar en la base de datos. Además, los diagramas ER también pueden ser utilizados para documentar el diseño del sistema y para comunicar ideas entre los miembros del equipo de desarrollo.

![ER](https://github.com/yoelc745/Documentacion/assets/150778531/2aa9762a-d7de-4a35-894a-b0234718e959)
_Diagramas/ Entidad Relación_

**Diagrama de componentes:** El objetivo principal de los diagramas de componentes es representar la estructura y las relaciones entre los componentes de un sistema. Estos diagramas son utilizados para modelar la arquitectura de software de un sistema y para describir cómo los componentes se comunican entre sí y con otros sistemas. Los diagramas de componentes permiten identificar los diferentes módulos o componentes que conforman el sistema, así como las interfaces y dependencias entre ellos. Además, los diagramas de componentes también pueden ser utilizados para documentar el diseño del sistema y para comunicar ideas entre los miembros del equipo de desarrollo. 
En resumen, el objetivo principal de los diagramas de componentes es proporcionar una vista clara y detallada de la estructura del sistema y sus componentes, lo que ayuda a los desarrolladores a entender cómo funciona el sistema y cómo se deben implementar los diferentes componentes.

#### _HCI Componentes_

![Coponentes drawio](https://github.com/yoelc745/Documentacion/assets/150778531/08c63023-d53f-4685-8357-57bec727f70a)



### Diagrama de arquitectura  

Es una herramienta para representar la estructura y organización del software, mostrando los componentes que lo conforman y cómo se relacionan entre sí. 

*Objetivos principales:*
- Ayuda a identificar problemas de diseño antes de que se conviertan en problemas mayores en el desarrollo.
- Ayuda a los equipos a tomar decisiones informadas sobre cómo diseñar y desarrollar el software.

<div style="width: 100%; display: flex; justify-content: center;">

![diag-arch-soft](https://github.com/yoelc745/Documentacion/assets/150778531/82151677-9b45-47d7-8e9e-4bbe1d358b49)

</div>

**Diagrama de casos de uso:** El objetivo principal de los diagramas de casos de uso es representar gráficamente los diferentes actores que interactúan con un sistema y los diferentes escenarios de uso que se pueden presentar. Estos diagramas se utilizan para modelar la funcionalidad del sistema desde el punto de vista del usuario, es decir, para identificar las diferentes tareas que se pueden realizar con el sistema y cómo se relacionan entre sí. Los diagramas de casos de uso permiten definir los requisitos funcionales del sistema y establecer una base para el diseño y la implementación del mismo. Además, los diagramas de casos de uso también pueden ser utilizados para documentar el comportamiento del sistema y para comunicar ideas entre los miembros del equipo de trabajo. 
En resumen, el objetivo principal de los diagramas de casos de uso es proporcionar una vista clara y detallada de la funcionalidad del sistema y cómo se relaciona con los usuarios, lo que ayuda a los usuarios a entender cómo utilizar el sistema y cómo se deben realizar las diferentes tareas.

#### _Diagrama de casos de uso_

![Habana Club](https://github.com/yoelc745/Documentacion/assets/150778531/c005d9b0-1ed8-45b1-bc87-29792dc178a3)


**Diagrama de secuencia:** El objetivo principal de los diagramas de secuencia es representar gráficamente la interacción entre diferentes objetos o componentes de un sistema en un escenario específico de uso. Estos diagramas se utilizan para modelar el comportamiento del sistema desde el punto de vista de los objetos o componentes que participan en una determinada tarea. Los diagramas de secuencia permiten definir la secuencia de eventos que ocurren durante la ejecución de una tarea, incluyendo la interacción entre los objetos o componentes y los mensajes que se intercambian entre ellos. Además, los diagramas de secuencia también pueden ser utilizados para identificar posibles errores o problemas en la interacción entre los objetos o componentes del sistema, lo que ayuda a mejorar la calidad y eficiencia del mismo. 
En resumen, el objetivo principal de los diagramas de secuencia es proporcionar una vista detallada y clara de cómo interactúan los diferentes objetos o componentes de un sistema en un escenario específico de uso, lo que ayuda a entender mejor el comportamiento del sistema y a identificar posibles mejoras o problemas en su diseño y funcionamiento.

#### _Diagrama de secuencia/ Lógica Báscula_

![SequenceDiagram BasculaProcess](https://github.com/yoelc745/Documentacion/assets/150778531/95868814-64dd-4196-8bec-4d83a8b21e8d)

#### _Diagrama de secuencia/ Lógica Consola_

![SequenceDiagram Consola](https://github.com/yoelc745/Documentacion/assets/150778531/79ace27e-44d4-429f-984d-4befbb958e1e)

#### _Diagrama de secuencia/ Lógica Zonas_

![SequenceDiagram ZonaLinea](https://github.com/yoelc745/Documentacion/assets/150778531/1c542039-36ce-4dd4-a537-2355f71417c8)

#### _Diagrama de secuencia/ Lógica PLC_

![SequenceDiagram WriteVariable](https://github.com/yoelc745/Documentacion/assets/150778531/fc92e63c-9d4f-41da-86a8-5a1bb675d9e3)


**Diagrama de actividades:** El objetivo principal de los diagramas de actividades es representar gráficamente el flujo de trabajo o procesos de un sistema, mostrando las actividades y acciones que se realizan en un orden secuencial. Estos diagramas se utilizan para modelar el comportamiento del sistema desde una perspectiva de alto nivel, mostrando cómo se llevan a cabo las actividades y cómo se relacionan entre sí. 

Los diagramas de actividades permiten definir la secuencia de acciones que se llevan a cabo en un proceso, incluyendo las decisiones que se toman y las condiciones que deben cumplirse para avanzar en el flujo de trabajo. Además, los diagramas de actividades también pueden ser utilizados para identificar posibles cuellos de botella o problemas en el proceso, lo que ayuda a mejorar la eficiencia y calidad del mismo. 

En resumen, el objetivo principal de los diagramas de actividades es proporcionar una vista detallada y clara del flujo de trabajo o procesos de un sistema, lo que ayuda a entender mejor su funcionamiento y a identificar posibles mejoras o problemas en su diseño y ejecución.

#### _Diagrama de actividades_

![Activity-HCI](https://github.com/yoelc745/Documentacion/assets/150778531/68a6f091-16a5-40b3-b73b-53225935e0b1)


## 3. Documentación técnica

La documentación técnica de un proyecto tiene varios objetivos importantes:

- **Comunicar claramente los detalles técnicos del proyecto:** La documentación técnica es esencial para proporcionar una comprensión clara de los detalles técnicos del proyecto a todos los miembros del equipo, incluyendo desarrolladores, diseñadores, analistas, gerentes de proyecto y otros interesados.

- **Servir como referencia para futuras actualizaciones y mejoras:** La documentación técnica también puede servir como referencia para futuras actualizaciones y mejoras del proyecto. Esto ayuda a garantizar que cualquier cambio futuro se realice de manera consistente con la arquitectura y el diseño existentes.

- **Ayudar en la resolución de problemas:** La documentación técnica también puede ser útil para la resolución de problemas y el mantenimiento del proyecto a largo plazo. Al proporcionar una comprensión clara de la arquitectura y el diseño del sistema, la documentación técnica puede ayudar a identificar rápidamente problemas y solucionarlos de manera eficiente.

- **Proporcionar una guía para el desarrollo y la implementación:** La documentación técnica debe proporcionar una guía detallada para el desarrollo y la implementación del proyecto. Esto incluye descripciones de los requisitos técnicos, la arquitectura del sistema, las herramientas y tecnologías utilizadas, así como cualquier otra información relevante.

### Especificación API

https://github.com/yoelc745/Documentacion/tree/main/hci-llenado-vaciado-libs

### Havana Tablet

https://github.com/yoelc745/Documentacion/tree/main/HavanaTablet

### Havana App

https://github.com/yoelc745/Documentacion/tree/main/hci-llenado-vaciado(HavanaApp)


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

### Sugerencias de mejoras para el proyecto Havana Club por Avangenio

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