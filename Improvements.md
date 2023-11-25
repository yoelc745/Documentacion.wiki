## Sugerencias de mejoras para el proyecto Havana Club

#### 1. Centralización y reorganización de las dependencias del proyecto.

En su estado actual, el código del proyecto tiene un alto número de dependencias que se hallan dispersas en múltiples lugares, muchos de los cuales son referencias que dependen de una configuración específica de la estructura de directorios del proyecto. Centralizar estas dependencias en un repositorio específico cuya localización respecto al proyecto principal no varíe, constituye una potencial mejora.

#### 2. Eliminación de referencias y código no utilizado.

Actualmente, el código del proyecto está salpicado de características a medio hacer, que estaban siendo implementadas pero se tomó la decisión de no darles continuidad. Este código a medias ofusca y hace más engorrosa la comprensión y el mantenimiento del código del proyecto. En el futuro, una vez que el proyecto se halle en un estado satisfactorio, puede ser posible re-evaluar la implementación de esas características.

#### 3. Actualización tecnológica.

El proyecto está implementado usando la versión 4.8 del .NET Framework. El estado del arte de la tecnología actual está muy por delante de esa versión, y una posible mejora del proyecto sería actualizar este proyecto a los estándares actuales. Nota: esto podría implicar una refactorización de gran envergadura de todo el proyecto.

#### 4. Resolución de no conformidades existentes.

El proyecto tiene definidas actualmente un grupo de no conformidades que atentan contra el buen funcionamiento del proceso de adquisición y almacenamiento de datos. La resolución puntual de éstas no conformidades constituye una mejora potencial. Dichas resoluciones pueden variar en complejidad, pudiendo requerir grandes modificaciones a la arquitectura del proyecto. La evaluación de dichas complejidades se escapa al ámbito de este documento, y deben ser valoradas puntalmente.
