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

![APp](https://github.com/yoelc745/Documentacion/assets/150778531/bd512ae6-efbc-4ac1-805f-9a5e1d60e042)

![Zone](https://github.com/yoelc745/Documentacion/assets/150778531/52a39093-a81a-49d9-8a5f-eda0ec5a03c5)

**Diagrama de flujo:** Es la representación gráfica del proceso, presentando el modo en que los datos fluyen en el sistema. Se representan todos los pasos, las secuencias y las decisiones del proceso o flujo de trabajo

![DiagramaLogicaSalidaSecuencial1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/6488be83-4636-4ecd-855c-6bf0a531e8cf)

![DiagramaLogicaTransfer1 0 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/ab6daba3-7bd9-4f20-ad6a-f4eff0193018)

![LogicaEntradaSecuencial_1 1 0-1](https://github.com/yoelc745/Documentacion/assets/150778531/9a7c1cb7-5bb5-46ab-adbc-ccf7193651c4)


**Diagrama entidad-relación:** Es un tipo de diagrama de flujo que ilustra cómo las "entidades", se relacionan entre sí dentro del sistema.

![Ekinconfig-ER](https://github.com/yoelc745/Documentacion/assets/150778531/153ccba4-de26-494d-bf58-08e022da8a0a)

![EkinData](https://github.com/yoelc745/Documentacion/assets/150778531/bd15138d-9920-4890-a549-443d30857de0)

**Diagrama de componentes:** describe la organización y el cableado de los componentes físicos de un sistema.

![Coponentes-HCI](https://github.com/yoelc745/Documentacion/assets/150778531/320a111b-8c7e-4cad-aecf-05ac766cca69)

**Diagrama de casos de uso:** Permiten visualizar los diferentes tipos de roles en un sistema y cómo esos roles interactúan con el sistema.

![Habana Club](https://github.com/yoelc745/Documentacion/assets/150778531/4536261a-59dd-4ec6-a03e-94dc3952f263)


