# <a id="Basculas"></a> Namespace Basculas

**Classes**

 [Bascula](Basculas.Bascula.md)

Clase que representa una báscula con funcionalidades de conexión y comunicación.

***Structs***

 [Bascula.Comandos](Basculas.Bascula.Comandos.md)

Estructura que alberga los comandos disponibles para la báscula (pag 55).




## <a id="Basculas_Bascula"></a> Class Bascula

Namespace: [Basculas](Basculas.md)  
Assembly: Bascula.dll  

Clase que representa una báscula con funcionalidades de conexión y comunicación.

```csharp
public class Bascula
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Bascula](Basculas.Bascula.md)

<details>

<summary> Inherited Members </summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

**Constructors**

***<a id="Basculas_Bascula__ctor_System_String_System_Int32_ILog_"></a> Bascula\(string, int, ILog\)***

Conecta con la báscula y expone las funcionalidades básicas.

```csharp
public Bascula(string IP, int Port, ILog logger = null)
```

**Parameters**

`IP` [string](https://learn.microsoft.com/dotnet/api/system.string)

IP en la cual se encuentra la báscula

`Port` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Puerto en el cual se encuentra la báscula

`logger` ILog

Log handler de log4net

**Properties**

***<a id="Basculas_Bascula_Debug"></a> Debug***

Especifica si devuelve datos de debug. (por defecto false)

```csharp
public bool Debug { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Basculas_Bascula_DelayLectura"></a> DelayLectura***

Especifica el tiempo de retraso en milisegundos en leer los datos recibidos. (por defecto 100ms)

```csharp
public int DelayLectura { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Basculas_Bascula_Estable"></a> Estable***

Especifica si la báscula está estable.

```csharp
public bool Estable { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

***<a id="Basculas_Bascula_ComprobarConexion_System_Boolean_"></a> ComprobarConexion\(bool\)***

Comprueba si la báscula está conectada correctamente y la reconecta si se especifica.

```csharp
public bool ComprobarConexion(bool Reconnect)
```

**Parameters**

`Reconnect` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Booleano

***<a id="Basculas_Bascula_ComprobarEstabilidad"></a> ComprobarEstabilidad\(\)***

Verifica si la balanza está en un estado estable.

```csharp
public bool ComprobarEstabilidad()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Booleano que indica si la balanza está estable.

***<a id="Basculas_Bascula_ConectarBascula"></a> ConectarBascula\(\)***

Intenta establecer una conexión con la balanza.

```csharp
public void ConectarBascula()
```

**Remarks**

Si la conexión tiene éxito, establece el estado de conexión a verdadero.
Si falla, establece el estado de conexión a falso y registra un error en el logger si está disponible.

***<a id="Basculas_Bascula_Disconnect"></a> Disconnect\(\)***

Desconecta y libera los recursos asociados al socket de la balanza.

```csharp
public void Disconnect()
```

***<a id="Basculas_Bascula_EnviarComando_System_Byte___"></a> EnviarComando\(byte\[\]\)***

Envía el comando especificado a la báscula.

```csharp
public Task<string> EnviarComando(byte[] Comando)
```

**Parameters**

`Comando` [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

Comando de la báscula

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

String con la respuesta

***<a id="Basculas_Bascula_OnPesajeEstable_System_Int32_"></a> OnPesajeEstable\(int\)***

```csharp
protected virtual void OnPesajeEstable(int peso)
```

**Parameters**

`peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Basculas_Bascula_OnPeso_System_Int32_"></a> OnPeso\(int\)***

```csharp
protected virtual void OnPeso(int peso)
```

**Parameters**

`peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Basculas_Bascula_OnSalidaPeso_System_Boolean_"></a> OnSalidaPeso\(bool\)***

```csharp
protected virtual void OnSalidaPeso(bool SalidaPeso)
```

**Parameters**

`SalidaPeso` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Basculas_Bascula_ReconectarBascula"></a> ReconectarBascula\(\)***

Intenta reconectar la balanza de manera continua.

```csharp
public Task ReconectarBascula()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Tarea asincrónica de la reconexión.

**Remarks**

Si no puede conectar, continuará reintentando cada segundo.

***<a id="Basculas_Bascula_DetectadoPeso"></a> DetectadoPeso***

Devuelve el valor de la báscula cuando se ha detectado peso.

```csharp
public event EventHandler<int> DetectadoPeso
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

***<a id="Basculas_Bascula_PesajeEstable"></a> PesajeEstable***

Devuelve el valor de la báscula después de estabilizarse pesando.

```csharp
public event EventHandler<int> PesajeEstable
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

***<a id="Basculas_Bascula_SalidaPeso"></a> SalidaPeso***

Evento lanzado cuando el peso sale de la báscula.

```csharp
public event EventHandler<bool> SalidaPeso
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>




## <a id="Basculas_Bascula_Comandos"></a> Struct Bascula.Comandos

Namespace: [Basculas](Basculas.md)  
Assembly: Bascula.dll  

Estructura que alberga los comandos disponibles para la báscula (pag 55).

```csharp
public struct Bascula.Comandos
```

<details>

<summary> Inherited Members </summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype)
</details>

**Fields**

*<a id="Basculas_Bascula_Comandos_GR10"></a> GR10*

Envía el comando "GR10"

```csharp
public static byte[] GR10
```

**Field Value**

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

*<a id="Basculas_Bascula_Comandos_READ"></a> READ*

Envía el comando "READ"

```csharp
public static byte[] READ
```

**Field Value**

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

*<a id="Basculas_Bascula_Comandos_REXT"></a> REXT*

Envía el comando "REXT"

```csharp
public static byte[] REXT
```

**Field Value**

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

*<a id="Basculas_Bascula_Comandos_TARE"></a> TARE*

Envía el comando "TARE"

```csharp
public static byte[] TARE
```

**Field Value**

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

*<a id="Basculas_Bascula_Comandos_ZERO"></a> ZERO*

Envía el comando "ZERO"

```csharp
public static byte[] ZERO
```

**Field Value**

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]




# <a id="BotonHexagonal"></a> Namespace BotonHexagonal

**Classes**

 [Boton](BotonHexagonal.Boton.md)

Control de usuario que representa un botón personalizado con propiedades de texto y color configurables.


## <a id="BotonHexagonal_Boton"></a> Class Boton

Namespace: [BotonHexagonal](BotonHexagonal.md)  
Assembly: BotonHexagonal.dll  

Control de usuario que representa un botón personalizado con propiedades de texto y color configurables.

```csharp
public class Boton : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[Boton](BotonHexagonal.Boton.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Remarks**

Las propiedades disponibles incluyen texto, color de fondo y color del borde del botón.

**Constructors**

***<a id="BotonHexagonal_Boton__ctor"></a> Boton\(\)***

Constructor de la clase Boton.

```csharp
public Boton()
```

**Remarks**

Inicializa una nueva instancia del botón.

**Properties**

***<a id="BotonHexagonal_Boton_ColorBorde"></a> ColorBorde***

Color del borde del botón.

```csharp
public SolidColorBrush ColorBorde { get; set; }
```

**Property Value**

 [SolidColorBrush](https://learn.microsoft.com/dotnet/api/system.windows.media.solidcolorbrush)

**Remarks**

Propiedad que define el color del borde del botón.

***<a id="BotonHexagonal_Boton_ColorFondo"></a> ColorFondo***

Color de fondo del botón.

```csharp
public SolidColorBrush ColorFondo { get; set; }
```

**Property Value**

 [SolidColorBrush](https://learn.microsoft.com/dotnet/api/system.windows.media.solidcolorbrush)

**Remarks**

Propiedad que define el color de fondo del botón.

***<a id="BotonHexagonal_Boton_Texto"></a> Texto***

Texto mostrado en el botón.

```csharp
public string Texto { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Remarks**

Propiedad que define el texto visible en el botón.

**Methods**

***<a id="BotonHexagonal_Boton_BindOnClickEvent_System_Windows_Input_MouseButtonEventHandler_"></a> BindOnClickEvent\(MouseButtonEventHandler\)***

Vincula un evento de clic al botón.

```csharp
public void BindOnClickEvent(MouseButtonEventHandler e)
```

**Parameters**

`e` [MouseButtonEventHandler](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventhandler)

Controlador de eventos para el clic del botón.

**Remarks**

Establece un evento de clic para el botón al manipulador proporcionado.



# <a id="CustomControl"></a> Namespace CustomControl

**Classes**

 [ExtendedTextBox](CustomControl.ExtendedTextBox.md)

Control de caja de texto extendida con validación de datos según el tipo definido.

**Enums**

 [ExtendedTextBox.DataType](CustomControl.ExtendedTextBox.DataType.md)

Enumeración que representa diferentes tipos de datos.


## <a id="CustomControl_ExtendedTextBox_DataType"></a> Enum ExtendedTextBox.DataType

Namespace: [CustomControl](CustomControl.md)  
Assembly: ExtendedTextBox.dll  

Enumeración que representa diferentes tipos de datos.

```csharp
public enum ExtendedTextBox.DataType
```

**Fields**

`Boolean = 4` 

Tipo de dato booleano.



`Email = 2` 

Tipo de dato email.



`IP = 3` 

Tipo de dato dirección IP.



`Number = 0` 

Tipo de dato número.



`Text = 1` 

Tipo de dato texto.



## <a id="CustomControl_ExtendedTextBox"></a> Class ExtendedTextBox

Namespace: [CustomControl](CustomControl.md)  
Assembly: ExtendedTextBox.dll  

Control de caja de texto extendida con validación de datos según el tipo definido.

```csharp
public class ExtendedTextBox : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[ExtendedTextBox](CustomControl.ExtendedTextBox.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="CustomControl_ExtendedTextBox__ctor"></a> ExtendedTextBox\(\)***

Constructor de la clase ExtendedTextBox.

```csharp
public ExtendedTextBox()
```

**Properties**

***<a id="CustomControl_ExtendedTextBox_HeaderTitle"></a> HeaderTitle***

Texto que aparece en la cabecera del control.

```csharp
public string HeaderTitle { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="CustomControl_ExtendedTextBox_PlaceHolder"></a> PlaceHolder***

Texto que aparece en la caja sin seleccionar el control.

```csharp
public string PlaceHolder { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="CustomControl_ExtendedTextBox_dataType"></a> dataType***

Texto que aparece en la caja sin seleccionar el control.

```csharp
public string dataType { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="CustomControl_ExtendedTextBox_GetContent"></a> GetContent\(\)***

Obtiene el contenido actual del cuadro de texto, excluyendo mensajes de error.

```csharp
public string GetContent()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El contenido actual del cuadro de texto si no es un mensaje de error, de lo contrario, una cadena vacía.

***<a id="CustomControl_ExtendedTextBox_GuardarValor_System_String_CustomControl_ExtendedTextBox_DataType_"></a> GuardarValor\(string, DataType\)***

Guarda el valor especificado en el textbox y valida su tipo de dato.

```csharp
public void GuardarValor(string Valor, ExtendedTextBox.DataType TipoDato)
```

**Parameters**

`Valor` [string](https://learn.microsoft.com/dotnet/api/system.string)

El valor a ser guardado en el textbox.

`TipoDato` [ExtendedTextBox](CustomControl.ExtendedTextBox.md).[DataType](CustomControl.ExtendedTextBox.DataType.md)

El tipo de dato del valor a ser guardado.

