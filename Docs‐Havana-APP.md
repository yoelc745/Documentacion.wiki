# <a id="HavanaApp"></a> Namespace HavanaApp

**Classes**

 [App](HavanaApp.App.md)

Lógica de inicio de la aplicación.

 [ArrayExtensions](HavanaApp.ArrayExtensions.md)

Clase estática que proporciona métodos de extensión para la desestructuración de arrays en C#.

 [BackupBBDD](HavanaApp.BackupBBDD.md)

Ventana para realizar copias de seguridad de la base de datos.

 [CrearParte](HavanaApp.CrearParte.md)

Pantalla que especifica los tipos de partes que se pueden iniciar.

 [TestDataset.DataTable1DataTable](HavanaApp.TestDataset.DataTable1DataTable.md)

Represents the strongly named DataTable class.

 [TestDataset.DataTable1Row](HavanaApp.TestDataset.DataTable1Row.md)

Represents strongly named DataRow class.

 [TestDataset.DataTable1RowChangeEvent](HavanaApp.TestDataset.DataTable1RowChangeEvent.md)

Row event argument class

 [DiagnosticoDispositivos](HavanaApp.DiagnosticoDispositivos.md)

Control de usuario para el diagnóstico de dispositivos.

 [DiagnosticoRFID](HavanaApp.DiagnosticoRFID.md)

Ventana para el diagnóstico de dispositivos RFID.

 [ErrorModal](HavanaApp.ErrorModal.md)

Ventana modal para mostrar errores.

 [TestDataset.IdentificacionesDataTable](HavanaApp.TestDataset.IdentificacionesDataTable.md)

Represents the strongly named DataTable class.

 [TestDataset.IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

Represents strongly named DataRow class.

 [TestDataset.IdentificacionesRowChangeEvent](HavanaApp.TestDataset.IdentificacionesRowChangeEvent.md)

Row event argument class

 [Index](HavanaApp.Index.md)

 [NuevaZona](HavanaApp.NuevaZona.md)

Ventana para crear una nueva zona.

 [TestDataset](HavanaApp.TestDataset.md)

Represents a strongly typed in-memory cache of data.

 [Trabajo](HavanaApp.Trabajo.md)

Clase parcial que extiende la funcionalidad de la ventana en la aplicación. Gestiona las zonas de trabajo, los registros de producción, y controla los eventos y la interacción con los PLCs.

 [Trazabilidad](HavanaApp.Trazabilidad.md)

Ventana para mostrar la trazabilidad de los transpondedores, mostrando datos y permitiendo buscar historiales.

**Delegates**

 [TestDataset.DataTable1RowChangeEventHandler](HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)

 [TestDataset.IdentificacionesRowChangeEventHandler](HavanaApp.TestDataset.IdentificacionesRowChangeEventHandler.md)



## <a id="HavanaApp_App"></a> Class App

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Lógica de inicio de la aplicación.

```csharp
public class App : Application, IQueryAmbient
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[Application](https://learn.microsoft.com/dotnet/api/system.windows.application) ← 
[App](HavanaApp.App.md)

**Implements**

[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient)


**Constructors**

***<a id="HavanaApp_App__ctor"></a> App\(\)***

Constructor que inicia la aplicación.

```csharp
public App()
```

**Fields**

***<a id="HavanaApp_App_ParametrosAppActuales"></a> ParametrosAppActuales***

Objeto que guarda la configuración de la aplicación.

```csharp
public ParametrosApp ParametrosAppActuales
```

**Field Value**

 ParametrosApp

***<a id="HavanaApp_App_db"></a> db***

Objeto que guarda la conexión a la base de datos.

```csharp
public ConectorSQL db
```

**Field Value**

 ConectorSQL


## <a id="HavanaApp_ArrayExtensions"></a> Class ArrayExtensions

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Clase estática que proporciona métodos de extensión para la desestructuración de arrays en C#.

```csharp
public static class ArrayExtensions
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ArrayExtensions](HavanaApp.ArrayExtensions.md)


**Methods**

***<a id="HavanaApp_ArrayExtensions_Deconstruct__1___0_____0____0____"></a> Deconstruct<T\>\(T\[\], out T, out T\[\]\)***

Descompone un array en su primer elemento y el resto de los elementos en un nuevo array.

```csharp
public static void Deconstruct<T>(this T[] array, out T first, out T[] rest)
```

**Parameters**

`array` T\[\]

El array a descomponer.

`first` T

El primer elemento del array, o el valor predeterminado de T si el array está vacío.

`rest` T\[\]

Un nuevo array que contiene el resto de los elementos después del primero.

**Type Parameters**

`T` 

El tipo de elementos del array.

***<a id="HavanaApp_ArrayExtensions_Deconstruct__1___0_____0____0____0____"></a> Deconstruct<T\>\(T\[\], out T, out T, out T\[\]\)***

Descompone un array en sus dos primeros elementos y el resto de los elementos en un nuevo array.

```csharp
public static void Deconstruct<T>(this T[] array, out T first, out T second, out T[] rest)
```

**Parameters**

`array` T\[\]

El array a descomponer.

`first` T

El primer elemento del array.

`second` T

El segundo elemento del array.

`rest` T\[\]

Un nuevo array que contiene el resto de los elementos después del segundo.

**Type Parameters**

`T` 

El tipo de elementos del array.

***<a id="HavanaApp_ArrayExtensions_Deconstruct__1___0_____0____0____0____0____"></a> Deconstruct<T\>\(T\[\], out T, out T, out T, out T\[\]\)***

Descompone un array en sus tres primeros elementos y el resto de los elementos en un nuevo array.

```csharp
public static void Deconstruct<T>(this T[] array, out T first, out T second, out T third, out T[] rest)
```

**Parameters**

`array` T\[\]

El array a descomponer.

`first` T

El primer elemento del array.

`second` T

El segundo elemento del array.

`third` T

El tercer elemento del array.

`rest` T\[\]

Un nuevo array que contiene el resto de los elementos después del tercer elemento.

**Type Parameters**

`T` 

El tipo de elementos del array.

***<a id="HavanaApp_ArrayExtensions_Deconstruct__1___0_____0____0____0____0____0____"></a> Deconstruct<T\>\(T\[\], out T, out T, out T, out T, out T\[\]\)***

Descompone un array en sus cuatro primeros elementos y el resto de los elementos en un nuevo array.

```csharp
public static void Deconstruct<T>(this T[] array, out T first, out T second, out T third, out T fourth, out T[] rest)
```

**Parameters**

`array` T\[\]

El array a descomponer.

`first` T

El primer elemento del array.

`second` T

El segundo elemento del array.

`third` T

El tercer elemento del array.

`fourth` T

El cuarto elemento del array.

`rest` T\[\]

Un nuevo array que contiene el resto de los elementos después del cuarto elemento.

**Type Parameters**

`T` 

El tipo de elementos del array.

***<a id="HavanaApp_ArrayExtensions_Deconstruct__1___0_____0____0____0____0____0____0____"></a> Deconstruct<T\>\(T\[\], out T, out T, out T, out T, out T, out T\[\]\)***

Descompone un array en sus cinco primeros elementos y el resto de los elementos en un nuevo array.

```csharp
public static void Deconstruct<T>(this T[] array, out T first, out T second, out T third, out T fourth, out T fifth, out T[] rest)
```

**Parameters**

`array` T\[\]

El array a descomponer.

`first` T

El primer elemento del array.

`second` T

El segundo elemento del array.

`third` T

El tercer elemento del array.

`fourth` T

El cuarto elemento del array.

`fifth` T

El quinto elemento del array.

`rest` T\[\]

Un nuevo array que contiene el resto de los elementos después del quinto elemento.

**Type Parameters**

`T` 

El tipo de elementos del array.


## <a id="HavanaApp_BackupBBDD"></a> Class BackupBBDD

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Ventana para realizar copias de seguridad de la base de datos.

```csharp
public class BackupBBDD : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[BackupBBDD](HavanaApp.BackupBBDD.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaApp_BackupBBDD__ctor"></a> BackupBBDD\(\)***

Inicializa una nueva instancia de la clase BackupBBDD.

```csharp
public BackupBBDD()
```


## <a id="HavanaApp_CrearParte"></a> Class CrearParte

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Pantalla que especifica los tipos de partes que se pueden iniciar.

```csharp
public class CrearParte : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[CrearParte](HavanaApp.CrearParte.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)



**Constructors**

***<a id="HavanaApp_CrearParte__ctor_SQLHandler_Parte_SQLHandler_ParteTrabajo_"></a> CrearParte\(Parte, ParteTrabajo\)***

Inicializa una nueva instancia de la clase CrearParte.

```csharp
public CrearParte(Parte TipoParte, ParteTrabajo DatosParte)
```

**Parameters**

`TipoParte` Parte

Tipo de parte de trabajo.

`DatosParte` ParteTrabajo

Datos del parte de trabajo.

**Methods**

***<a id="HavanaApp_CrearParte_OnFormSubmit_SQLHandler_ParteTrabajo_"></a> OnFormSubmit\(ParteTrabajo\)***

Invoca el evento de envío de formulario de parte de trabajo.

```csharp
public void OnFormSubmit(ParteTrabajo Datos)
```

**Parameters**

`Datos` ParteTrabajo

Datos del parte de trabajo.

***<a id="HavanaApp_CrearParte_OnSetTipoParte_SQLHandler_Parte_"></a> OnSetTipoParte\(Parte\)***

Invoca el evento para establecer el tipo de parte.

```csharp
public void OnSetTipoParte(Parte TipoParte)
```

**Parameters**

`TipoParte` Parte

El tipo de parte a establecer.

***<a id="HavanaApp_CrearParte_FormSubmit"></a> FormSubmit***

Evento que se desencadena al enviar un formulario de parte de trabajo.

```csharp
public event EventHandler<ParteTrabajo> FormSubmit
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<ParteTrabajo\>

***<a id="HavanaApp_CrearParte_SetTipoParte"></a> SetTipoParte***

Evento invocado para establecer el tipo de parte.

```csharp
public event EventHandler<Parte> SetTipoParte
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<Parte\>



## <a id="HavanaApp_DiagnosticoDispositivos"></a> Class DiagnosticoDispositivos

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Control de usuario para el diagnóstico de dispositivos.

```csharp
public class DiagnosticoDispositivos : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[DiagnosticoDispositivos](HavanaApp.DiagnosticoDispositivos.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaApp_DiagnosticoDispositivos__ctor"></a> DiagnosticoDispositivos\(\)***

Constructor de la clase DiagnosticoDispositivos.

```csharp
public DiagnosticoDispositivos()
```

**Methods**

***<a id="HavanaApp_DiagnosticoDispositivos_RenderListaRFID_System_Collections_Generic_List_System_String__System_Collections_Generic_List_System_String__"></a> RenderListaRFID\(List<string\>, List<string\>\)***

Renderiza la lista de RFID y sus respectivos puertos para el diagnóstico.

```csharp
public void RenderListaRFID(List<string> ListaRFIDs, List<string> ListaPuertosRFIDs)
```

**Parameters**

`ListaRFIDs` [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Lista de identificadores RFID.

`ListaPuertosRFIDs` [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Lista de puertos asociados a los identificadores RFID.


## <a id="HavanaApp_DiagnosticoRFID"></a> Class DiagnosticoRFID

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Ventana para el diagnóstico de dispositivos RFID.

```csharp
public class DiagnosticoRFID : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[DiagnosticoRFID](HavanaApp.DiagnosticoRFID.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaApp_DiagnosticoRFID__ctor_SQLHandler_ConectorSQL_"></a> DiagnosticoRFID\(ConectorSQL\)***

Constructor de la clase DiagnosticoRFID.

```csharp
public DiagnosticoRFID(ConectorSQL SQL)
```

**Parameters**

`SQL` ConectorSQL

Conector para la base de datos SQL.


## <a id="HavanaApp_ErrorModal"></a> Class ErrorModal

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Ventana modal para mostrar errores.

```csharp
public class ErrorModal : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[ErrorModal](HavanaApp.ErrorModal.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaApp_ErrorModal__ctor"></a> ErrorModal\(\)***

Constructor de la ventana de error.

```csharp
public ErrorModal()
```

**Methods**

***<a id="HavanaApp_ErrorModal_SetDescripcion_System_String_"></a> SetDescripcion\(string\)***

Cambia el texto descriptivo del modal.

```csharp
public void SetDescripcion(string Descripcion)
```

**Parameters**

`Descripcion` [string](https://learn.microsoft.com/dotnet/api/system.string)

****<a id="HavanaApp_ErrorModal_SetTitle_System_String_"></a> SetTitle\(string\)***

Cambia el título del modal.

```csharp
public void SetTitle(string Title)
```

**Parameters**

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)


## <a id="HavanaApp_Index"></a> Class Index

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

```csharp
public class Index : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[Index](HavanaApp.Index.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaApp_Index__ctor"></a> Index\(\)***

Constructor de la ventana, prepara todas las variables previas para el funcionamiento.

```csharp
public Index()
```

**Properties**

***<a id="HavanaApp_Index_UserClass"></a> UserClass***

Clase que alberga el usuario actual.

```csharp
public Usuario UserClass { get; set; }
```

**Property Value**

 Usuario


## <a id="HavanaApp_NuevaZona"></a> Class NuevaZona

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Ventana para crear una nueva zona.

```csharp
public class NuevaZona : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[NuevaZona](HavanaApp.NuevaZona.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaApp_NuevaZona__ctor"></a> NuevaZona\(\)***

Constructor de la clase NuevaZona.

```csharp
public NuevaZona()
```


## <a id="HavanaApp_TestDataset_DataTable1DataTable"></a> Class TestDataset.DataTable1DataTable

Namespace: [[HavanaApp](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.md)](HavanaApp.md)  
Assembly: HavanaApp.dll  

Represents the strongly named DataTable class.

```csharp
[Serializable]
public class TestDataset.DataTable1DataTable : TypedTableBase<TestDataset.DataTable1Row>, IComponent, IDisposable, IServiceProvider, IListSource, ISupportInitializeNotification, ISupportInitialize, ISerializable, IXmlSerializable, IEnumerable<TestDataset.DataTable1Row>, IEnumerable
```

**Inheritance**

[[object](https://learn.microsoft.com/dotnet/api/system.object)](https://learn.microsoft.com/dotnet/api/system.object) ← 
[[MarshalByValueComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.marshalbyvaluecomponent)](https://learn.microsoft.com/dotnet/api/system.componentmodel.marshalbyvaluecomponent) ← 
[[DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable)](https://learn.microsoft.com/dotnet/api/system.data.datatable) ← 
[TypedTableBase<TestDataset.DataTable1Row\>](https://learn.microsoft.com/dotnet/api/system.data.typedtablebase\-1) ← 
[[TestDataset.DataTable1DataTable](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1DataTable.md)](HavanaApp.TestDataset.DataTable1DataTable.md)

**Implements**

[[IComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.icomponent)](https://learn.microsoft.com/dotnet/api/system.componentmodel.icomponent), 
[[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)](https://learn.microsoft.com/dotnet/api/system.idisposable), 
[[IServiceProvider](https://learn.microsoft.com/dotnet/api/system.iserviceprovider)](https://learn.microsoft.com/dotnet/api/system.iserviceprovider), 
[[IListSource](https://learn.microsoft.com/dotnet/api/system.componentmodel.ilistsource)](https://learn.microsoft.com/dotnet/api/system.componentmodel.ilistsource), 
[[ISupportInitializeNotification](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitializenotification)](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitializenotification), 
[[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize)](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable)](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[[IXmlSerializable](https://learn.microsoft.com/dotnet/api/system.xml.serialization.ixmlserializable)](https://learn.microsoft.com/dotnet/api/system.xml.serialization.ixmlserializable), 
[IEnumerable<TestDataset.DataTable1Row\>](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1), 
[[IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable)](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable)

https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)

**Constructors**

***<a id="HavanaApp_TestDataset_DataTable1DataTable__ctor"></a> DataTable1DataTable\(\)***

```csharp
public DataTable1DataTable()
```

***<a id="HavanaApp_TestDataset_DataTable1DataTable__ctor_System_Runtime_Serialization_SerializationInfo_System_Runtime_Serialization_StreamingContext_"></a> DataTable1DataTable\(SerializationInfo, StreamingContext\)***

```csharp
protected DataTable1DataTable(SerializationInfo info, StreamingContext context)
```

**Parameters**

`info` [[SerializationInfo](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo)](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo)

`context` [[StreamingContext](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.streamingcontext)](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.streamingcontext)

**Properties**

***<a id="HavanaApp_TestDataset_DataTable1DataTable_Count"></a> Count***

```csharp
[Browsable(false)]
public int Count { get; }
```

**Property Value**

 [[int](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_EmailColumn"></a> EmailColumn***

```csharp
public DataColumn EmailColumn { get; }
```

**Property Value**

 [[DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_IsAdminColumn"></a> IsAdminColumn***

```csharp
public DataColumn IsAdminColumn { get; }
```

**Property Value**

 [[DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_NombreColumn"></a> NombreColumn***

```csharp
public DataColumn NombreColumn { get; }
```

**Property Value**

 [[DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_Item_System_Int32_"></a> this\[int\]***

```csharp
public TestDataset.DataTable1Row this[int index] { get; }
```

**Property Value**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1Row](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1Row.md)](HavanaApp.TestDataset.DataTable1Row.md)

**Methods**

***<a id="HavanaApp_TestDataset_DataTable1DataTable_AddDataTable1Row_HavanaApp_TestDataset_DataTable1Row_"></a> AddDataTable1Row\(DataTable1Row\)***

```csharp
public void AddDataTable1Row(TestDataset.DataTable1Row row)
```

**Parameters**

`row` [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1Row](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1Row.md)](HavanaApp.TestDataset.DataTable1Row.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_AddDataTable1Row_System_String_System_String_System_Boolean_"></a> AddDataTable1Row\(string, string, bool\)***

```csharp
public TestDataset.DataTable1Row AddDataTable1Row(string Nombre, string Email, bool IsAdmin)
```

**Parameters**

`Nombre` [[string](https://learn.microsoft.com/dotnet/api/system.string)](https://learn.microsoft.com/dotnet/api/system.string)

`Email` [[string](https://learn.microsoft.com/dotnet/api/system.string)](https://learn.microsoft.com/dotnet/api/system.string)

`IsAdmin` [[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

**Returns**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1Row](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1Row.md)](HavanaApp.TestDataset.DataTable1Row.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_Clone"></a> Clone\(\)***

Clones the structure of the <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>, including all <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref> schemas and constraints.

```csharp
public override DataTable Clone()
```

**Returns**

 [[DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable)](https://learn.microsoft.com/dotnet/api/system.data.datatable)

A new <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref> with the same schema as the current <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_CreateInstance"></a> CreateInstance\(\)***

Creates a new instance of <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override DataTable CreateInstance()
```

**Returns**

 [[DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable)](https://learn.microsoft.com/dotnet/api/system.data.datatable)

The new expression.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_GetRowType"></a> GetRowType\(\)***

Gets the row type.

```csharp
protected override Type GetRowType()
```

**Returns**

 [[Type](https://learn.microsoft.com/dotnet/api/system.type)](https://learn.microsoft.com/dotnet/api/system.type)

The type of the <xref href="System.Data.DataRow" data-throw-if-not-resolved="false"></xref>.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_GetTypedTableSchema_System_Xml_Schema_XmlSchemaSet_"></a> GetTypedTableSchema\(XmlSchemaSet\)***

```csharp
public static XmlSchemaComplexType GetTypedTableSchema(XmlSchemaSet xs)
```

**Parameters**

`xs` [[XmlSchemaSet](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemaset)](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemaset)

**Returns**

 [[XmlSchemaComplexType](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemacomplextype)](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemacomplextype)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_NewDataTable1Row"></a> NewDataTable1Row\(\)***

```csharp
public TestDataset.DataTable1Row NewDataTable1Row()
```

**Returns**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1Row](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1Row.md)](HavanaApp.TestDataset.DataTable1Row.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_NewRowFromBuilder_System_Data_DataRowBuilder_"></a> NewRowFromBuilder\(DataRowBuilder\)***

Creates a new row from an existing row.

```csharp
protected override DataRow NewRowFromBuilder(DataRowBuilder builder)
```

**Parameters**

`builder` [[DataRowBuilder](https://learn.microsoft.com/dotnet/api/system.data.datarowbuilder)](https://learn.microsoft.com/dotnet/api/system.data.datarowbuilder)

A <xref href="System.Data.DataRowBuilder" data-throw-if-not-resolved="false"></xref> object.

**Returns**

 [[DataRow](https://learn.microsoft.com/dotnet/api/system.data.datarow)](https://learn.microsoft.com/dotnet/api/system.data.datarow)

A <xref href="System.Data.DataRow" data-throw-if-not-resolved="false"></xref> derived class.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_OnRowChanged_System_Data_DataRowChangeEventArgs_"></a> OnRowChanged\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowChanged" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowChanged(DataRowChangeEventArgs e)
```

**Parameters**

`e` [[DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_OnRowChanging_System_Data_DataRowChangeEventArgs_"></a> OnRowChanging\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowChanging" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowChanging(DataRowChangeEventArgs e)
```

**Parameters**

`e` [[DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_OnRowDeleted_System_Data_DataRowChangeEventArgs_"></a> OnRowDeleted\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowDeleted" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowDeleted(DataRowChangeEventArgs e)
```

**Parameters**

`e` [[DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_OnRowDeleting_System_Data_DataRowChangeEventArgs_"></a> OnRowDeleting\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowDeleting" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowDeleting(DataRowChangeEventArgs e)
```

**Parameters**

`e` [[DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_DataTable1DataTable_RemoveDataTable1Row_HavanaApp_TestDataset_DataTable1Row_"></a> RemoveDataTable1Row\(DataTable1Row\)***

```csharp
public void RemoveDataTable1Row(TestDataset.DataTable1Row row)
```

**Parameters**

`row` [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1Row](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1Row.md)](HavanaApp.TestDataset.DataTable1Row.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_DataTable1RowChanged"></a> DataTable1RowChanged***

```csharp
public event TestDataset.DataTable1RowChangeEventHandler DataTable1RowChanged
```

**Event Type**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1RowChangeEventHandler](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)](HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_DataTable1RowChanging"></a> DataTable1RowChanging***

```csharp
public event TestDataset.DataTable1RowChangeEventHandler DataTable1RowChanging
```

**Event Type**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1RowChangeEventHandler](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)](HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_DataTable1RowDeleted"></a> DataTable1RowDeleted***

```csharp
public event TestDataset.DataTable1RowChangeEventHandler DataTable1RowDeleted
```

**Event Type**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1RowChangeEventHandler](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)](HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_DataTable1DataTable_DataTable1RowDeleting"></a> DataTable1RowDeleting***

```csharp
public event TestDataset.DataTable1RowChangeEventHandler DataTable1RowDeleting
```

**Event Type**

 [[TestDataset](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.md)](HavanaApp.TestDataset.md).[[DataTable1RowChangeEventHandler](https://github.com/yoelc745/Documentacion/wiki/Docs%E2%80%90Havana-APP/HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)](HavanaApp.TestDataset.DataTable1RowChangeEventHandler.md)



## <a id="HavanaApp_TestDataset_DataTable1Row"></a> Class TestDataset.DataTable1Row

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Represents strongly named DataRow class.

```csharp
public class TestDataset.DataTable1Row : DataRow
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DataRow](https://learn.microsoft.com/dotnet/api/system.data.datarow) ← 
[TestDataset.DataTable1Row](HavanaApp.TestDataset.DataTable1Row.md)


**Properties**

***<a id="HavanaApp_TestDataset_DataTable1Row_Email"></a> Email***

```csharp
public string Email { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaApp_TestDataset_DataTable1Row_IsAdmin"></a> IsAdmin***

```csharp
public bool IsAdmin { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_DataTable1Row_Nombre"></a> Nombre***

```csharp
public string Nombre { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="HavanaApp_TestDataset_DataTable1Row_IsEmailNull"></a> IsEmailNull\(\)***

```csharp
public bool IsEmailNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_DataTable1Row_IsIsAdminNull"></a> IsIsAdminNull\(\)***

```csharp
public bool IsIsAdminNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_DataTable1Row_IsNombreNull"></a> IsNombreNull\(\)***

```csharp
public bool IsNombreNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_DataTable1Row_SetEmailNull"></a> SetEmailNull\(\)***

```csharp
public void SetEmailNull()
```

***<a id="HavanaApp_TestDataset_DataTable1Row_SetIsAdminNull"></a> SetIsAdminNull\(\)***

```csharp
public void SetIsAdminNull()
```

***<a id="HavanaApp_TestDataset_DataTable1Row_SetNombreNull"></a> SetNombreNull\(\)***

```csharp
public void SetNombreNull()
```


## <a id="HavanaApp_TestDataset_DataTable1RowChangeEvent"></a> Class TestDataset.DataTable1RowChangeEvent

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Row event argument class

```csharp
public class TestDataset.DataTable1RowChangeEvent : EventArgs
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[TestDataset.DataTable1RowChangeEvent](HavanaApp.TestDataset.DataTable1RowChangeEvent.md)

<details>

<summary> Inherited Members </summary>

[EventArgs.Empty](https://learn.microsoft.com/dotnet/api/system.eventargs.empty), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

**Constructors**

***<a id="HavanaApp_TestDataset_DataTable1RowChangeEvent__ctor_HavanaApp_TestDataset_DataTable1Row_System_Data_DataRowAction_"></a> DataTable1RowChangeEvent\(DataTable1Row, DataRowAction\)***

```csharp
public DataTable1RowChangeEvent(TestDataset.DataTable1Row row, DataRowAction action)
```

**Parameters**

`row` [TestDataset](HavanaApp.TestDataset.md).[DataTable1Row](HavanaApp.TestDataset.DataTable1Row.md)

`action` [DataRowAction](https://learn.microsoft.com/dotnet/api/system.data.datarowaction)

**Properties**

***<a id="HavanaApp_TestDataset_DataTable1RowChangeEvent_Action"></a> Action***

```csharp
public DataRowAction Action { get; }
```

**Property Value**

 [DataRowAction](https://learn.microsoft.com/dotnet/api/system.data.datarowaction)

***<a id="HavanaApp_TestDataset_DataTable1RowChangeEvent_Row"></a> Row***

```csharp
public TestDataset.DataTable1Row Row { get; }
```

**Property Value**

 [TestDataset](HavanaApp.TestDataset.md).[DataTable1Row](HavanaApp.TestDataset.DataTable1Row.md)



## <a id="HavanaApp_TestDataset_DataTable1RowChangeEventHandler"></a> Delegate TestDataset.DataTable1RowChangeEventHandler

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

```csharp
public delegate void TestDataset.DataTable1RowChangeEventHandler(object sender, TestDataset.DataTable1RowChangeEvent e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

`e` [TestDataset](HavanaApp.TestDataset.md).[DataTable1RowChangeEvent](HavanaApp.TestDataset.DataTable1RowChangeEvent.md)


## <a id="HavanaApp_TestDataset_IdentificacionesDataTable"></a> Class TestDataset.IdentificacionesDataTable

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Represents the strongly named DataTable class.

```csharp
[Serializable]
public class TestDataset.IdentificacionesDataTable : TypedTableBase<TestDataset.IdentificacionesRow>, IComponent, IDisposable, IServiceProvider, IListSource, ISupportInitializeNotification, ISupportInitialize, ISerializable, IXmlSerializable, IEnumerable<TestDataset.IdentificacionesRow>, IEnumerable
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MarshalByValueComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.marshalbyvaluecomponent) ← 
[DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable) ← 
[TypedTableBase<TestDataset.IdentificacionesRow\>](https://learn.microsoft.com/dotnet/api/system.data.typedtablebase\-1) ← 
[TestDataset.IdentificacionesDataTable](HavanaApp.TestDataset.IdentificacionesDataTable.md)

<details>

<summary> Implements </summary>

[IComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.icomponent), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable), 
[IServiceProvider](https://learn.microsoft.com/dotnet/api/system.iserviceprovider), 
[IListSource](https://learn.microsoft.com/dotnet/api/system.componentmodel.ilistsource), 
[ISupportInitializeNotification](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitializenotification), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[IXmlSerializable](https://learn.microsoft.com/dotnet/api/system.xml.serialization.ixmlserializable), 
[IEnumerable<TestDataset.IdentificacionesRow\>](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1), 
[IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable)
</details>

**Constructors**

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable__ctor"></a> IdentificacionesDataTable\(\)***

```csharp
public IdentificacionesDataTable()
```

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable__ctor_System_Runtime_Serialization_SerializationInfo_System_Runtime_Serialization_StreamingContext_"></a> IdentificacionesDataTable\(SerializationInfo, StreamingContext\)***

```csharp
protected IdentificacionesDataTable(SerializationInfo info, StreamingContext context)
```

**Parameters**

`info` [SerializationInfo](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo)

`context` [StreamingContext](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.streamingcontext)

**Properties**

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_Codigo_ParteColumn"></a> Codigo\_ParteColumn***

```csharp
public DataColumn Codigo_ParteColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_Count"></a> Count***

```csharp
[Browsable(false)]
public int Count { get; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_FechaColumn"></a> FechaColumn***

```csharp
public DataColumn FechaColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_ID_BarricaColumn"></a> ID\_BarricaColumn**

```csharp
public DataColumn ID_BarricaColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_ID_ZonaColumn"></a> ID\_ZonaColumn***

```csharp
public DataColumn ID_ZonaColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_PesoColumn"></a> PesoColumn***

```csharp
public DataColumn PesoColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_Tiempo_TrabajoColumn"></a> Tiempo\_TrabajoColumn***

```csharp
public DataColumn Tiempo_TrabajoColumn { get; }
```

**Property Value**

 [DataColumn](https://learn.microsoft.com/dotnet/api/system.data.datacolumn)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_Item_System_Int32_"></a> this\[int\]***

```csharp
public TestDataset.IdentificacionesRow this[int index] { get; }
```

**Property Value**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

**Methods**

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_AddIdentificacionesRow_HavanaApp_TestDataset_IdentificacionesRow_"></a> AddIdentificacionesRow\(IdentificacionesRow\)***

```csharp
public void AddIdentificacionesRow(TestDataset.IdentificacionesRow row)
```

**Parameters**

`row` [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_AddIdentificacionesRow_System_DateTime_System_Int64_System_String_System_Int64_System_Int64_System_Int64_"></a> AddIdentificacionesRow\(DateTime, long, string, long, long, long\)***

```csharp
public TestDataset.IdentificacionesRow AddIdentificacionesRow(DateTime Fecha, long Peso, string ID_Barrica, long ID_Zona, long Tiempo_Trabajo, long Codigo_Parte)
```

**Parameters**

`Fecha` [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

`Peso` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ID_Barrica` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ID_Zona` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Tiempo_Trabajo` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Codigo_Parte` [long](https://learn.microsoft.com/dotnet/api/system.int64)

**Returns**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_Clone"></a> Clone\(\)***

Clones the structure of the <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>, including all <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref> schemas and constraints.

```csharp
public override DataTable Clone()
```

**Returns**

 [DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable)

A new <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref> with the same schema as the current <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_CreateInstance"></a> CreateInstance\(\)***

Creates a new instance of <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override DataTable CreateInstance()
```

**Returns**

 [DataTable](https://learn.microsoft.com/dotnet/api/system.data.datatable)

The new expression.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_GetRowType"></a> GetRowType\(\)***

Gets the row type.

```csharp
protected override Type GetRowType()
```

**Returns**

 [Type](https://learn.microsoft.com/dotnet/api/system.type)

The type of the <xref href="System.Data.DataRow" data-throw-if-not-resolved="false"></xref>.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_GetTypedTableSchema_System_Xml_Schema_XmlSchemaSet_"></a> GetTypedTableSchema\(XmlSchemaSet\)***

```csharp
public static XmlSchemaComplexType GetTypedTableSchema(XmlSchemaSet xs)
```

**Parameters**

`xs` [XmlSchemaSet](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemaset)

**Returns**

 [XmlSchemaComplexType](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemacomplextype)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_NewIdentificacionesRow"></a> NewIdentificacionesRow\(\)***

```csharp
public TestDataset.IdentificacionesRow NewIdentificacionesRow()
```

**Returns**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_NewRowFromBuilder_System_Data_DataRowBuilder_"></a> NewRowFromBuilder\(DataRowBuilder\)***

Creates a new row from an existing row.

```csharp
protected override DataRow NewRowFromBuilder(DataRowBuilder builder)
```

**Parameters**

`builder` [DataRowBuilder](https://learn.microsoft.com/dotnet/api/system.data.datarowbuilder)

A <xref href="System.Data.DataRowBuilder" data-throw-if-not-resolved="false"></xref> object.

**Returns**

 [DataRow](https://learn.microsoft.com/dotnet/api/system.data.datarow)

A <xref href="System.Data.DataRow" data-throw-if-not-resolved="false"></xref> derived class.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_OnRowChanged_System_Data_DataRowChangeEventArgs_"></a> OnRowChanged\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowChanged" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowChanged(DataRowChangeEventArgs e)
```

**Parameters**

`e` [DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_OnRowChanging_System_Data_DataRowChangeEventArgs_"></a> OnRowChanging\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowChanging" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowChanging(DataRowChangeEventArgs e)
```

**Parameters**

`e` [DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_OnRowDeleted_System_Data_DataRowChangeEventArgs_"></a> OnRowDeleted\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowDeleted" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowDeleted(DataRowChangeEventArgs e)
```

**Parameters**

`e` [DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_OnRowDeleting_System_Data_DataRowChangeEventArgs_"></a> OnRowDeleting\(DataRowChangeEventArgs\)***

Raises the <xref href="System.Data.DataTable.RowDeleting" data-throw-if-not-resolved="false"></xref> event.

```csharp
protected override void OnRowDeleting(DataRowChangeEventArgs e)
```

**Parameters**

`e` [DataRowChangeEventArgs](https://learn.microsoft.com/dotnet/api/system.data.datarowchangeeventargs)

A <xref href="System.Data.DataRowChangeEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_RemoveIdentificacionesRow_HavanaApp_TestDataset_IdentificacionesRow_"></a> RemoveIdentificacionesRow\(IdentificacionesRow\)***

```csharp
public void RemoveIdentificacionesRow(TestDataset.IdentificacionesRow row)
```

**Parameters**

`row` [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_IdentificacionesRowChanged"></a> IdentificacionesRowChanged***

```csharp
public event TestDataset.IdentificacionesRowChangeEventHandler IdentificacionesRowChanged
```

**Event Type**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRowChangeEventHandler](HavanaApp.TestDataset.IdentificacionesRowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_IdentificacionesRowChanging"></a> IdentificacionesRowChanging***

```csharp
public event TestDataset.IdentificacionesRowChangeEventHandler IdentificacionesRowChanging
```

**Event Type**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRowChangeEventHandler](HavanaApp.TestDataset.IdentificacionesRowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_IdentificacionesRowDeleted"></a> IdentificacionesRowDeleted***

```csharp
public event TestDataset.IdentificacionesRowChangeEventHandler IdentificacionesRowDeleted
```

**Event Type**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRowChangeEventHandler](HavanaApp.TestDataset.IdentificacionesRowChangeEventHandler.md)

***<a id="HavanaApp_TestDataset_IdentificacionesDataTable_IdentificacionesRowDeleting"></a> IdentificacionesRowDeleting***

```csharp
public event TestDataset.IdentificacionesRowChangeEventHandler IdentificacionesRowDeleting
```

**Event Type**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRowChangeEventHandler](HavanaApp.TestDataset.IdentificacionesRowChangeEventHandler.md)



## <a id="HavanaApp_TestDataset_IdentificacionesRow"></a> Class TestDataset.IdentificacionesRow

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Represents strongly named DataRow class.

```csharp
public class TestDataset.IdentificacionesRow : DataRow
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DataRow](https://learn.microsoft.com/dotnet/api/system.data.datarow) ← 
[TestDataset.IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

**Properties**

***<a id="HavanaApp_TestDataset_IdentificacionesRow_Codigo_Parte"></a> Codigo\_Parte***

```csharp
public long Codigo_Parte { get; set; }
```

**Property Value**

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_Fecha"></a> Fecha***

```csharp
public DateTime Fecha { get; set; }
```

**Property Value**

 [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_ID_Barrica"></a> ID\_Barrica***

```csharp
public string ID_Barrica { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_ID_Zona"></a> ID\_Zona***

```csharp
public long ID_Zona { get; set; }
```

**Property Value**

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_Peso"></a> Peso

```csharp
public long Peso { get; set; }
```

**Property Value**

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_Tiempo_Trabajo"></a> Tiempo\_Trabajo***

```csharp
public long Tiempo_Trabajo { get; set; }
```

**Property Value**

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

**Methods**

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsCodigo_ParteNull"></a> IsCodigo\_ParteNull\(\)***

```csharp
public bool IsCodigo_ParteNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsFechaNull"></a> IsFechaNull\(\)***

```csharp
public bool IsFechaNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsID_BarricaNull"></a> IsID\_BarricaNull\(\)***

```csharp
public bool IsID_BarricaNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsID_ZonaNull"></a> IsID\_ZonaNull\(\)***

```csharp
public bool IsID_ZonaNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsPesoNull"></a> IsPesoNull\(\)***

```csharp
public bool IsPesoNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_IsTiempo_TrabajoNull"></a> IsTiempo\_TrabajoNull\(\)***

```csharp
public bool IsTiempo_TrabajoNull()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetCodigo_ParteNull"></a> SetCodigo\_ParteNull\(\)***

```csharp
public void SetCodigo_ParteNull()
```

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetFechaNull"></a> SetFechaNull\(\)***

```csharp
public void SetFechaNull()
```

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetID_BarricaNull"></a> SetID\_BarricaNull\(\)***

```csharp
public void SetID_BarricaNull()
```

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetID_ZonaNull"></a> SetID\_ZonaNull\(\)***

```csharp
public void SetID_ZonaNull()
```

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetPesoNull"></a> SetPesoNull\(\)***

```csharp
public void SetPesoNull()
```

***<a id="HavanaApp_TestDataset_IdentificacionesRow_SetTiempo_TrabajoNull"></a> SetTiempo\_TrabajoNull\(\)***

```csharp
public void SetTiempo_TrabajoNull()
```


## <a id="HavanaApp_TestDataset_IdentificacionesRowChangeEvent"></a> Class TestDataset.IdentificacionesRowChangeEvent

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Row event argument class

```csharp
public class TestDataset.IdentificacionesRowChangeEvent : EventArgs
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[TestDataset.IdentificacionesRowChangeEvent](HavanaApp.TestDataset.IdentificacionesRowChangeEvent.md)

</Details><br>

**Constructors**

***<a id="HavanaApp_TestDataset_IdentificacionesRowChangeEvent__ctor_HavanaApp_TestDataset_IdentificacionesRow_System_Data_DataRowAction_"></a> IdentificacionesRowChangeEvent\(IdentificacionesRow, DataRowAction\)***

```csharp
public IdentificacionesRowChangeEvent(TestDataset.IdentificacionesRow row, DataRowAction action)
```

**Parameters**

`row` [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)

`action` [DataRowAction](https://learn.microsoft.com/dotnet/api/system.data.datarowaction)

**Properties**

***<a id="HavanaApp_TestDataset_IdentificacionesRowChangeEvent_Action"></a> Action***

```csharp
public DataRowAction Action { get; }
```

**Property Value**

 [DataRowAction](https://learn.microsoft.com/dotnet/api/system.data.datarowaction)

***<a id="HavanaApp_TestDataset_IdentificacionesRowChangeEvent_Row"></a> Row***

```csharp
public TestDataset.IdentificacionesRow Row { get; }
```

**Property Value**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRow](HavanaApp.TestDataset.IdentificacionesRow.md)


## <a id="HavanaApp_TestDataset_IdentificacionesRowChangeEventHandler"></a> Delegate TestDataset.IdentificacionesRowChangeEventHandler

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

```csharp
public delegate void TestDataset.IdentificacionesRowChangeEventHandler(object sender, TestDataset.IdentificacionesRowChangeEvent e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

`e` [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesRowChangeEvent](HavanaApp.TestDataset.IdentificacionesRowChangeEvent.md)



## <a id="HavanaApp_TestDataset"></a> Class TestDataset

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Represents a strongly typed in-memory cache of data.

```csharp
[Serializable]
public class TestDataset : DataSet, IComponent, IDisposable, IServiceProvider, IListSource, IXmlSerializable, ISupportInitializeNotification, ISupportInitialize, ISerializable
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MarshalByValueComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.marshalbyvaluecomponent) ← 
[DataSet](https://learn.microsoft.com/dotnet/api/system.data.dataset) ← 
[TestDataset](HavanaApp.TestDataset.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.icomponent), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable), 
[IServiceProvider](https://learn.microsoft.com/dotnet/api/system.iserviceprovider), 
[IListSource](https://learn.microsoft.com/dotnet/api/system.componentmodel.ilistsource), 
[IXmlSerializable](https://learn.microsoft.com/dotnet/api/system.xml.serialization.ixmlserializable), 
[ISupportInitializeNotification](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitializenotification), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable)

</Details><br>

**Constructors**

***<a id="HavanaApp_TestDataset__ctor"></a> TestDataset\(\)***

```csharp
public TestDataset()
```

***<a id="HavanaApp_TestDataset__ctor_System_Runtime_Serialization_SerializationInfo_System_Runtime_Serialization_StreamingContext_"></a> TestDataset\(SerializationInfo, StreamingContext\)***

```csharp
protected TestDataset(SerializationInfo info, StreamingContext context)
```

**Parameters**

`info` [SerializationInfo](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo)

`context` [StreamingContext](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.streamingcontext)

**Properties**

***<a id="HavanaApp_TestDataset_DataTable1"></a> DataTable1***

```csharp
[Browsable(false)]
public TestDataset.DataTable1DataTable DataTable1 { get; }
```

**Property Value**

 [TestDataset](HavanaApp.TestDataset.md).[DataTable1DataTable](HavanaApp.TestDataset.DataTable1DataTable.md)

***<a id="HavanaApp_TestDataset_Identificaciones"></a> Identificaciones***

```csharp
[Browsable(false)]
public TestDataset.IdentificacionesDataTable Identificaciones { get; }
```

**Property Value**

 [TestDataset](HavanaApp.TestDataset.md).[IdentificacionesDataTable](HavanaApp.TestDataset.IdentificacionesDataTable.md)

***<a id="HavanaApp_TestDataset_Relations"></a> Relations***

```csharp
public DataRelationCollection Relations { get; }
```

**Property Value**

 [DataRelationCollection](https://learn.microsoft.com/dotnet/api/system.data.datarelationcollection)

***<a id="HavanaApp_TestDataset_SchemaSerializationMode"></a> SchemaSerializationMode***

Gets or sets a <xref href="System.Data.SchemaSerializationMode" data-throw-if-not-resolved="false"></xref> for a <xref href="System.Data.DataSet" data-throw-if-not-resolved="false"></xref>.

```csharp
[Browsable(true)]
public override SchemaSerializationMode SchemaSerializationMode { get; set; }
```

**Property Value**

 [SchemaSerializationMode](https://learn.microsoft.com/dotnet/api/system.data.schemaserializationmode)

***<a id="HavanaApp_TestDataset_Tables"></a> Tables***

```csharp
public DataTableCollection Tables { get; }
```

**Property Value**

 [DataTableCollection](https://learn.microsoft.com/dotnet/api/system.data.datatablecollection)

**Methods**

***<a id="HavanaApp_TestDataset_Clone"></a> Clone\(\)***

Copies the structure of the <xref href="System.Data.DataSet" data-throw-if-not-resolved="false"></xref>, including all <xref href="System.Data.DataTable" data-throw-if-not-resolved="false"></xref> schemas, relations, and constraints. Does not copy any data.

```csharp
public override DataSet Clone()
```

**Returns**

 [DataSet](https://learn.microsoft.com/dotnet/api/system.data.dataset)

A new <xref href="System.Data.DataSet" data-throw-if-not-resolved="false"></xref> with the same schema as the current <xref href="System.Data.DataSet" data-throw-if-not-resolved="false"></xref>, but none of the data.

***<a id="HavanaApp_TestDataset_GetSchemaSerializable"></a> GetSchemaSerializable\(\)***

Returns a serializable <xref href="System.Xml.Schema.XmlSchema" data-throw-if-not-resolved="false"></xref> instance.

```csharp
protected override XmlSchema GetSchemaSerializable()
```

**Returns**

 [XmlSchema](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschema)

The <xref href="System.Xml.Schema.XmlSchema" data-throw-if-not-resolved="false"></xref> instance.

***<a id="HavanaApp_TestDataset_GetTypedDataSetSchema_System_Xml_Schema_XmlSchemaSet_"></a> GetTypedDataSetSchema\(XmlSchemaSet\)***

```csharp
public static XmlSchemaComplexType GetTypedDataSetSchema(XmlSchemaSet xs)
```

**Parameters**

`xs` [XmlSchemaSet](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemaset)

**Returns**

 [XmlSchemaComplexType](https://learn.microsoft.com/dotnet/api/system.xml.schema.xmlschemacomplextype)

***<a id="HavanaApp_TestDataset_InitializeDerivedDataSet"></a> InitializeDerivedDataSet\(\)***

Deserialize all of the tables data of the DataSet from the binary or XML stream.

```csharp
protected override void InitializeDerivedDataSet()
```

***<a id="HavanaApp_TestDataset_ReadXmlSerializable_System_Xml_XmlReader_"></a> ReadXmlSerializable\(XmlReader\)***

Ignores attributes and returns an empty DataSet.

```csharp
protected override void ReadXmlSerializable(XmlReader reader)
```

**Parameters**

`reader` [XmlReader](https://learn.microsoft.com/dotnet/api/system.xml.xmlreader)

The specified XML reader.

***<a id="HavanaApp_TestDataset_ShouldSerializeRelations"></a> ShouldSerializeRelations\(\)***

Gets a value indicating whether <xref href="System.Data.DataSet.Relations" data-throw-if-not-resolved="false"></xref> property should be persisted.

```csharp
protected override bool ShouldSerializeRelations()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the property value has been changed from its default; otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

***<a id="HavanaApp_TestDataset_ShouldSerializeTables"></a> ShouldSerializeTables\(\)***

Gets a value indicating whether <xref href="System.Data.DataSet.Tables" data-throw-if-not-resolved="false"></xref> property should be persisted.

```csharp
protected override bool ShouldSerializeTables()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the property value has been changed from its default; otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.



## <a id="HavanaApp_Trabajo"></a> Class Trabajo

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Clase parcial que extiende la funcionalidad de la ventana en la aplicación. Gestiona las zonas de trabajo, los registros de producción, y controla los eventos y la interacción con los PLCs.

```csharp
public class Trabajo : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[Trabajo](HavanaApp.Trabajo.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>


**Constructors**

***<a id="HavanaApp_Trabajo__ctor"></a> Trabajo\(\)***

Constructor de la clase Trabajo que inicializa la ventana, configura variables y renderiza zonas.

```csharp
public Trabajo()
```

**Remarks**

Realiza la inicialización de componentes, configuración de variables, conexión a la base de datos,
establece el tamaño de la ventana y configura las zonas.

**Fields**

***<a id="HavanaApp_Trabajo_ListaRegistroBarricas"></a> ListaRegistroBarricas***

Lista de registros de barricas.

```csharp
public List<RegistroBarrica> ListaRegistroBarricas
```

**Field Value**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<RegistroBarrica\>

***<a id="HavanaApp_Trabajo_ListadoGrid"></a> ListadoGrid***

Lista para almacenar registros de barricas utilizada para representar datos en una cuadrícula.

```csharp
public List<RegistroBarrica> ListadoGrid
```

**Field Value**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<RegistroBarrica\>

***<a id="HavanaApp_Trabajo_TipoParte"></a> TipoParte***

Representa el tipo de parte.

```csharp
public Parte TipoParte
```

**Field Value**

 Parte

**Properties**

***<a id="HavanaApp_Trabajo_tipoParte"></a> tipoParte***

Tipo de parte en formato de cadena.

```csharp
public string tipoParte { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="HavanaApp_Trabajo_IniciarParte_System_String_SQLHandler_ParteTrabajo_"></a> IniciarParte\(string, ParteTrabajo\)***

Carga las zonas necesarias dependiendo del tipo de parte que sea.

```csharp
public void IniciarParte(string tipoParte, ParteTrabajo DatosParte)
```

**Parameters**

`tipoParte` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DatosParte` ParteTrabajo

***<a id="HavanaApp_Trabajo_LogAndConsole_ILog_ControlConsola_Consola_System_String_"></a> LogAndConsole\(ILog, Consola, string\)***

Función que loguea y envía al control de la consola el mensaje.

```csharp
public static void LogAndConsole(ILog Logger, Consola Consola, string Message)
```

**Parameters**

`Logger` ILog

`Consola` Consola

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)


## <a id="HavanaApp_Trazabilidad"></a> Class Trazabilidad

Namespace: [HavanaApp](HavanaApp.md)  
Assembly: HavanaApp.dll  

Ventana para mostrar la trazabilidad de los transpondedores, mostrando datos y permitiendo buscar historiales.

```csharp
public class Trazabilidad : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[Window](https://learn.microsoft.com/dotnet/api/system.windows.window) ← 
[Trazabilidad](HavanaApp.Trazabilidad.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>


**Constructors**

***<a id="HavanaApp_Trazabilidad__ctor"></a> Trazabilidad\(\)***

Constructor de la ventana de trazabilidad, inicializa componentes y establece el manejador de eventos del teclado virtual.

```csharp
public Trazabilidad()
```


# <a id="LoginForm"></a> Namespace LoginForm

**Classes**

 [LoginForm](LoginForm.LoginForm.md)

Control de usuario que representa un formulario de inicio de sesión con funcionalidades para obtener datos de usuario, mostrar errores y gestionar la visibilidad.


## <a id="LoginForm_LoginForm"></a> Class LoginForm

Namespace: [LoginForm](LoginForm.md)  
Assembly: LoginForm.dll  

Control de usuario que representa un formulario de inicio de sesión con funcionalidades para obtener datos de usuario, mostrar errores y gestionar la visibilidad.

```csharp
public class LoginForm : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[LoginForm](LoginForm.LoginForm.md)

</Details><br>

**Remarks**

Proporciona métodos para obtener el nombre de usuario y la contraseña, mostrar errores, ocultar y mostrar el formulario, así como para vincular un evento clic al botón de inicio de sesión.

**Constructors**

***<a id="LoginForm_LoginForm__ctor"></a> LoginForm\(\)***

Constructor de la clase LoginForm.

```csharp
public LoginForm()
```

**Remarks**

Inicializa una nueva instancia del formulario de inicio de sesión, estableciendo la fuente de la imagen del logotipo.

**Fields**

***<a id="LoginForm_LoginForm_LogoIconSourceProperty"></a> LogoIconSourceProperty***

Propiedad de dependencia para la fuente de la imagen del ícono del logotipo.

```csharp
public static readonly DependencyProperty LogoIconSourceProperty
```

**Field Value**

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

**Remarks**

Define una propiedad de dependencia para la fuente de la imagen del ícono del logotipo en el formulario de inicio de sesión.

**Properties**

***<a id="LoginForm_LoginForm_LogoIconSource"></a> LogoIconSource***

Fuente de la imagen del ícono del logotipo.

```csharp
public ImageSource LogoIconSource { get; set; }
```

**Property Value**

 [ImageSource](https://learn.microsoft.com/dotnet/api/system.windows.media.imagesource)

**Remarks**

Propiedad que representa la fuente de la imagen del ícono del logotipo en el formulario de inicio de sesión.

**Methods**

***<a id="LoginForm_LoginForm_BindHandler_System_Windows_RoutedEventHandler_"></a> BindHandler\(RoutedEventHandler\)***

Vincula un controlador de eventos al botón de inicio de sesión.

```csharp
public void BindHandler(RoutedEventHandler func)
```

**Parameters**

`func` [RoutedEventHandler](https://learn.microsoft.com/dotnet/api/system.windows.routedeventhandler)

Controlador de eventos a vincular.

**Remarks**

Método que establece un controlador de eventos para el clic del botón de inicio de sesión.

***<a id="LoginForm_LoginForm_GetPassword"></a> GetPassword\(\)***

Obtiene la contraseña ingresada en el formulario.

```csharp
public string GetPassword()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

La contraseña ingresada.

**Remarks**

Método que devuelve la contraseña escrita en el campo correspondiente del formulario de inicio de sesión.

***<a id="LoginForm_LoginForm_GetUsername"></a> GetUsername\(\)***

Obtiene el nombre de usuario ingresado en el formulario.

```csharp
public string GetUsername()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El nombre de usuario ingresado.

**Remarks**

Método que devuelve el nombre de usuario escrito en el campo correspondiente del formulario de inicio de sesión.

***<a id="LoginForm_LoginForm_Hide"></a> Hide\(\)***

Oculta el formulario de inicio de sesión.

```csharp
public void Hide()
```

**Remarks**

Método que establece la visibilidad del formulario como oculta.

***<a id="LoginForm_LoginForm_Show"></a> Show\(\)***

Muestra el formulario de inicio de sesión.

```csharp
public void Show()
```

**Remarks**

Método que establece la visibilidad del formulario como visible.

***<a id="LoginForm_LoginForm_ShowError_System_String_"></a> ShowError\(string\)***

Muestra un mensaje de error en el formulario.

```csharp
public void ShowError(string str)
```

**Parameters**

`str` [string](https://learn.microsoft.com/dotnet/api/system.string)

Mensaje de error a mostrar.

**Remarks**

Método que establece el contenido del mensaje de error en el formulario de inicio de sesión.




# <a id="PLCs"></a> Namespace PLCs

**Classes**

 [EstructurasPLC](PLCs.EstructurasPLC.md)

Clase estática que contiene estructuras relacionadas con las operaciones del PLC.

 [Logger](PLCs.Logger.md)

Clase que proporciona funcionalidades para configurar y gestionar un sistema de registro.

 [PLCLegacy.PLCData](PLCs.PLCLegacy.PLCData.md)

Clase que alberga todas las variables del PLC.

 [PLCLegacy](PLCs.PLCLegacy.md)

Gestiona la comunicación con un PLC legado.

**Structs**

 [EstructurasPLC.DatosPLC](PLCs.EstructurasPLC.DatosPLC.md)

Estructura que representa los datos del PLC.

**Enums**

 [PLCLegacy.TipoDato](PLCs.PLCLegacy.TipoDato.md)

Tipo de dato aceptado por el PLC.

 [EstructurasPLC.TipoOperacion](PLCs.EstructurasPLC.TipoOperacion.md)

Enumeración que define los tipos de operación para el PLC.



## <a id="PLCs_EstructurasPLC_DatosPLC"></a> Struct EstructurasPLC.DatosPLC

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Estructura que representa los datos del PLC.

```csharp
public struct EstructurasPLC.DatosPLC
```

<Details>
<Summary><strong>Implements</strong></Summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype)
</Details>


**Remarks**

Contiene propiedades para la zona, la dirección, el tipo de operación, el valor y la fecha asociados a los datos del PLC.

**Properties**

***<a id="PLCs_EstructurasPLC_DatosPLC_Address"></a> Address***

Dirección asociada a los datos del PLC.

```csharp
public string Address { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Remarks**

Propiedad que representa la dirección en la estructura de datos del PLC.

***<a id="PLCs_EstructurasPLC_DatosPLC_Date"></a> Date***

Fecha asociada a los datos del PLC.

```csharp
public string Date { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Remarks**

Propiedad que representa la fecha en la estructura de datos del PLC.

***<a id="PLCs_EstructurasPLC_DatosPLC_TipoOperacion"></a> TipoOperacion***

Tipo de operación asociada a los datos del PLC.

```csharp
public EstructurasPLC.TipoOperacion TipoOperacion { get; set; }
```

**Property Value**

 [EstructurasPLC](PLCs.EstructurasPLC.md).[TipoOperacion](PLCs.EstructurasPLC.TipoOperacion.md)

**Remarks**

Propiedad que representa el tipo de operación en la estructura de datos del PLC.

***<a id="PLCs_EstructurasPLC_DatosPLC_Value"></a> Value***

Valor asociado a los datos del PLC.

```csharp
public int Value { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

**Remarks**

Propiedad que representa el valor en la estructura de datos del PLC.

***<a id="PLCs_EstructurasPLC_DatosPLC_Zona"></a> Zona***

Número de la zona asociada a los datos del PLC.

```csharp
public int Zona { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

**Remarks**

Propiedad que representa el número de la zona en la estructura de datos del PLC.



## <a id="PLCs_EstructurasPLC_TipoOperacion"></a> Enum EstructurasPLC.TipoOperacion

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Enumeración que define los tipos de operación para el PLC.

```csharp
public enum EstructurasPLC.TipoOperacion
```

**Fields**

`GET = 1` 

`PUT = 0` 

**Remarks**

Define los tipos de operación como "PUT" y "GET" con valores numéricos asociados.



## <a id="PLCs_EstructurasPLC"></a> Class EstructurasPLC

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Clase estática que contiene estructuras relacionadas con las operaciones del PLC.

```csharp
public static class EstructurasPLC
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EstructurasPLC](PLCs.EstructurasPLC.md)

</Details><br>


**Remarks**

Define una enumeración para los tipos de operación y una estructura para los datos del PLC.



## <a id="PLCs_Logger"></a> Class Logger

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Clase que proporciona funcionalidades para configurar y gestionar un sistema de registro.

```csharp
public class Logger
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Logger](PLCs.Logger.md)

</Details><br>


**Remarks**

Permite agregar un dispositivo de registro, configurar opciones de trazado y archivo, y crear instancias de registro.

**Constructors

***<a id="PLCs_Logger__ctor"></a> Logger\(\)***

Constructor de la clase Logger.

```csharp
public Logger()
```

**Remarks**

Inicializa una nueva instancia del logger estableciendo el patrón de conversión al patrón predeterminado y activando las opciones del diseño.

**Properties**

***<a id="PLCs_Logger_DefaultLayout"></a> DefaultLayout***

Diseño predeterminado utilizado para el registro.

```csharp
public PatternLayout DefaultLayout { get; }
```

**Property Value**

 PatternLayout

**Remarks**

Propiedad que devuelve el diseño predeterminado utilizado en el registro de eventos.

***<a id="PLCs_Logger_DefaultPattern"></a> DefaultPattern***

Patrón predeterminado utilizado para el registro.

```csharp
public string DefaultPattern { get; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Remarks**

Propiedad que devuelve el patrón predeterminado utilizado en el registro de eventos.

**Methods**

***<a id="PLCs_Logger_AddAppender_IAppender_"></a> AddAppender\(IAppender\)***

Agrega un dispositivo de registro al sistema de registro.

```csharp
public void AddAppender(IAppender appender)
```

**Parameters**

`appender` IAppender

Dispositivo de registro a agregar.

**Remarks**

Método que agrega un dispositivo de registro al sistema de registro actual.

***<a id="PLCs_Logger_Create"></a> Create\(\)***

Crea una instancia de registro.

```csharp
public static ILog Create()
```

**Returns**

 ILog

Instancia de registro.

**Remarks**

Método estático que devuelve una instancia de registro con el nombre "PLC_Debug".


## <a id="PLCs_PLCLegacy_PLCData"></a> Class PLCLegacy.PLCData

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Clase que alberga todas las variables del PLC.

```csharp
public class PLCLegacy.PLCData
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PLCLegacy.PLCData](PLCs.PLCLegacy.PLCData.md)

</Details><br>


**Properties**

***<a id="PLCs_PLCLegacy_PLCData_EstadoLinea"></a> EstadoLinea***

Estado de la línea.

```csharp
public object EstadoLinea { get; set; }
```

**Property Value**

 [object](https://learn.microsoft.com/dotnet/api/system.object)

***<a id="PLCs_PLCLegacy_PLCData_FotocelulaFinalActiva"></a> FotocelulaFinalActiva***

Indica si la fotocélula final está activa.

```csharp
public bool FotocelulaFinalActiva { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="PLCs_PLCLegacy_PLCData_ListoParaPesar"></a> ListoParaPesar***

Indica si está listo para pesar.

```csharp
public bool ListoParaPesar { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="PLCs_PLCLegacy_PLCData_PesadoCorrectamente"></a> PesadoCorrectamente***

Indica si el pesaje se ha realizado correctamente.

```csharp
public bool PesadoCorrectamente { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="PLCs_PLCLegacy_PLCData_TransponderLeido"></a> TransponderLeido***

Indica si el transpondedor ha sido leído.

```csharp
public bool TransponderLeido { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)



## <a id="PLCs_PLCLegacy_TipoDato"></a> Enum PLCLegacy.TipoDato

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Tipo de dato aceptado por el PLC.

```csharp
public enum PLCLegacy.TipoDato
```

**Fields**

`Bit = 0` 

`Byte = 1` 

`DWord = 3` 

`Real = 4` 

`Word = 2` 



## <a id="PLCs_PLCLegacy"></a> Class PLCLegacy

Namespace: [PLCs](PLCs.md)  
Assembly: PLC.dll  

Gestiona la comunicación con un PLC legado.

```csharp
public class PLCLegacy
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PLCLegacy](PLCs.PLCLegacy.md)

</Details><br>

**Constructors**

***<a id="PLCs_PLCLegacy__ctor_System_String_System_Int16_System_Int16_"></a> PLCLegacy\(string, short, short\)***

Inicializa una nueva instancia de la clase PLCLegacy y establece una conexión con el PLC utilizando la dirección IP, el Rack y el Slot especificados.

```csharp
public PLCLegacy(string IP, short Rack, short Slot)
```

**Parameters**

`IP` [string](https://learn.microsoft.com/dotnet/api/system.string)

Dirección IP del PLC.

`Rack` [short](https://learn.microsoft.com/dotnet/api/system.int16)

Número de rack del PLC.

`Slot` [short](https://learn.microsoft.com/dotnet/api/system.int16)

Número de slot del PLC.

**Fields**

***<a id="PLCs_PLCLegacy_BufferPLC"></a> BufferPLC***

Lista que contiene datos del PLC en el buffer.

```csharp
public List<EstructurasPLC.DatosPLC> BufferPLC
```

**Field Value**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[EstructurasPLC](PLCs.EstructurasPLC.md).[DatosPLC](PLCs.EstructurasPLC.DatosPLC.md)\>

***<a id="PLCs_PLCLegacy_IsWorkingBuffer"></a> IsWorkingBuffer***

Indicador del estado del búfer de trabajo.

```csharp
public bool IsWorkingBuffer
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="PLCs_PLCLegacy_Log"></a> Log***

Logger para registrar información.

```csharp
public ILog Log
```

**Field Value**

 ILog

***<a id="PLCs_PLCLegacy_plc"></a> plc***

Controlador PLC.

```csharp
public Plc plc
```

**Field Value**

 Plc

**Methods**

***<a id="PLCs_PLCLegacy_Disconnect"></a> Disconnect\(\)***

Intenta desconectar el PLC si está actualmente conectado.

```csharp
public bool Disconnect()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Devuelve verdadero si se desconecta correctamente, de lo contrario, falso.

***<a id="PLCs_PLCLegacy_IsConnected"></a> IsConnected\(\)***

Verifica si la conexión con el PLC está activa.

```csharp
public bool IsConnected()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Booleano que indica si la conexión está activa (true) o no (false).

***<a id="PLCs_PLCLegacy_OnBufferProcesado_PLCs_EstructurasPLC_DatosPLC_"></a> OnBufferProcesado\(DatosPLC\)***

```csharp
protected virtual void OnBufferProcesado(EstructurasPLC.DatosPLC Data)
```

**Parameters**

`Data` [EstructurasPLC](PLCs.EstructurasPLC.md).[DatosPLC](PLCs.EstructurasPLC.DatosPLC.md)

***<a id="PLCs_PLCLegacy_ReadAllVars_SQLHandler_ConfiguracionZona_"></a> ReadAllVars\(ConfiguracionZona\)***

Lee todas las variables del PLC especificadas en la configuración de la zona y devuelve un objeto PLCData con los valores obtenidos.

```csharp
public PLCLegacy.PLCData ReadAllVars(ConfiguracionZona ConfigZona)
```

**Parameters**

`ConfigZona` ConfiguracionZona

Configuración de la zona que contiene las direcciones de memoria a leer.

**Returns**

 [PLCLegacy](PLCs.PLCLegacy.md).[PLCData](PLCs.PLCLegacy.PLCData.md)

Objeto PLCData con los valores leídos del PLC.

***<a id="PLCs_PLCLegacy_ReadVariable_System_String_PLCs_PLCLegacy_TipoDato_"></a> ReadVariable\(string, TipoDato\)***

Lee el valor de la variable especificada del PLC y devuelve un objeto del tipo especificado por 'Tipo'.

```csharp
public object ReadVariable(string Variable, PLCLegacy.TipoDato Tipo)
```

**Parameters**

`Variable` [string](https://learn.microsoft.com/dotnet/api/system.string)

Variable a leer en el formato 'VarType.Address'.

`Tipo` [PLCLegacy](PLCs.PLCLegacy.md).[TipoDato](PLCs.PLCLegacy.TipoDato.md)

Tipo de dato que se espera obtener de la lectura (Bit, Byte, DWord, Real).

**Returns**

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Objeto con el valor leído del PLC según el tipo especificado.

**Exceptions**

 [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

Se lanza una excepción si hay un error al leer la variable del PLC.

***<a id="PLCs_PLCLegacy_ReadVars_System_String_"></a> ReadVars\(string\)***

Lee las variables especificadas en una cadena separada por ';' del PLC y devuelve un objeto PLCData con los valores obtenidos.

```csharp
public PLCLegacy.PLCData ReadVars(string Vars)
```

**Parameters**

`Vars` [string](https://learn.microsoft.com/dotnet/api/system.string)

Cadena de variables a leer en formato 'VarType.Address' separadas por ';'.

**Returns**

 [PLCLegacy](PLCs.PLCLegacy.md).[PLCData](PLCs.PLCLegacy.PLCData.md)

Objeto PLCData con los valores leídos del PLC.

***<a id="PLCs_PLCLegacy_SetBufferMode_System_Boolean_"></a> SetBufferMode\(bool\)***

Establece el modo del buffer para el PLC.

```csharp
public void SetBufferMode(bool Status)
```

**Parameters**

`Status` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Estado que indica si el modo de buffer está activado (true) o desactivado (false).

***<a id="PLCs_PLCLegacy_StartBufferMode"></a> StartBufferMode\(\)***

Inicia el modo buffer del PLC para la lectura/escritura infinita de variables

```csharp
public void StartBufferMode()
```

**Remarks**

Este método utiliza un bucle para procesar los elementos del buffer PLC, escribiendo o leyendo valores según la operación definida.

**See Also**

[PLCLegacy](PLCs.PLCLegacy.md).[SetBufferMode](PLCs.PLCLegacy.md\#PLCs\_PLCLegacy\_SetBufferMode\_System\_Boolean\_)\([bool](https://learn.microsoft.com/dotnet/api/system.boolean)\), 
[PLCLegacy](PLCs.PLCLegacy.md).[WriteVariable](PLCs.PLCLegacy.md\#PLCs\_PLCLegacy\_WriteVariable\_System\_String\_System\_Object\_)\([string](https://learn.microsoft.com/dotnet/api/system.string), [object](https://learn.microsoft.com/dotnet/api/system.object)\), 
[PLCLegacy](PLCs.PLCLegacy.md).[ReadVariable](PLCs.PLCLegacy.md\#PLCs\_PLCLegacy\_ReadVariable\_System\_String\_PLCs\_PLCLegacy\_TipoDato\_)\([string](https://learn.microsoft.com/dotnet/api/system.string), [PLCLegacy](PLCs.PLCLegacy.md).[TipoDato](PLCs.PLCLegacy.TipoDato.md)\)

***<a id="PLCs_PLCLegacy_WaitForAddressChange_System_String_System_Boolean_"></a> WaitForAddressChange\(string, bool\)***

Espera a que una dirección de memoria cambie para continuar con el código.

```csharp
public Task WaitForAddressChange(string Variable, bool Value)
```

**Parameters**

`Variable` [string](https://learn.microsoft.com/dotnet/api/system.string)

Variable que estará escuchando el PLC (ej: M157.0).

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Valor que espera para continuar con el código.

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="PLCs_PLCLegacy_WriteVariable_System_String_System_Object_"></a> WriteVariable\(string, object\)***

Escribe el valor especificado en la variable especificada.

```csharp
public void WriteVariable(string Variable, object value)
```

**Parameters**

`Variable` [string](https://learn.microsoft.com/dotnet/api/system.string)

Variable especificada (ej: M157.0)

`value` [object](https://learn.microsoft.com/dotnet/api/system.object)

Valor a escribir en el PLC.

***<a id="PLCs_PLCLegacy_BufferProcesado"></a> BufferProcesado***

Evento que se activa cuando se procesa un buffer.

```csharp
public event EventHandler<EstructurasPLC.DatosPLC> BufferProcesado
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[EstructurasPLC](PLCs.EstructurasPLC.md).[DatosPLC](PLCs.EstructurasPLC.DatosPLC.md)\>



# <a id="SMTPClient"></a> Namespace SMTPClient

**Classes**

 [Client](SMTPClient.Client.md)

Cliente SMTP que expone las funciones necesarias para el envío de correos

 [SMTPConnectionException](SMTPClient.SMTPConnectionException.md)

Excepción producida si falla la conexión con el servidor SMTP

 [SMTPSendException](SMTPClient.SMTPSendException.md)

Excepción producida si ocurre un error a la hora de enviar el correo



## <a id="SMTPClient_Client"></a> Class Client

Namespace: [SMTPClient](SMTPClient.md)  
Assembly: SMTPClient.dll  

Cliente SMTP que expone las funciones necesarias para el envío de correos

```csharp
public class Client
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Client](SMTPClient.Client.md)

</Details><br>

**Constructors**

***<a id="SMTPClient_Client__ctor_System_String_System_Int32_System_Boolean_"></a> Client\(string, int, bool\)***

Constructor del cliente SMTP

```csharp
public Client(string Host, int Port, bool SSL = false)
```

**Parameters**

`Host` [string](https://learn.microsoft.com/dotnet/api/system.string)

Servidor al cual se conectará el cliente SMTP

`Port` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Puerto que usará para la conexión

`SSL` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Especifica si se utilizará SSL para la conexión

**Properties**

***<a id="SMTPClient_Client_Status"></a> Status***

Especifica si el cliente SMTP está conectado

```csharp
public bool Status { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

***<a id="SMTPClient_Client_AttachFile_System_String_"></a> AttachFile\(string\)***

Añade un archivo al cuerpo del mensaje.

```csharp
public bool AttachFile(string FilePath)
```

**Parameters**

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Ruta al archivo a añadir

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="SMTPClient_Client_Authenticate_System_String_System_String_"></a> Authenticate\(string, string\)***

Autentifica al usuario contra el servidor SMTP

```csharp
public void Authenticate(string Username, string Password)
```

**Parameters**

`Username` [string](https://learn.microsoft.com/dotnet/api/system.string)

Nombre de usuario

`Password` [string](https://learn.microsoft.com/dotnet/api/system.string)

Contraseña

***<a id="SMTPClient_Client_AñadirRemitente_System_String_"></a> AñadirRemitente\(string\)***

Especifica el correo remitente

```csharp
public void AñadirRemitente(string To)
```

**Parameters**

`To` [string](https://learn.microsoft.com/dotnet/api/system.string)

Correo al que se enviará

***<a id="SMTPClient_Client_CreateMensaje"></a> CreateMensaje\(\)***

Crea un nuevo mensaje para enviar

```csharp
public void CreateMensaje()
```

***<a id="SMTPClient_Client_EnviarEmail"></a> EnviarEmail\(\)***

Envía el email.

```csharp
public bool EnviarEmail()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="SMTPClient_Client_SetBody_System_String_"></a> SetBody\(string\)***

Especifica el cuerpo del mensaje

```csharp
public void SetBody(string Body)
```

**Parameters**

`Body` [string](https://learn.microsoft.com/dotnet/api/system.string)

Cuerpo a escribir del mensaje

***<a id="SMTPClient_Client_SetFrom_System_String_"></a> SetFrom\(string\)***

Especifica el correo remite

```csharp
public void SetFrom(string From)
```

**Parameters**

`From` [string](https://learn.microsoft.com/dotnet/api/system.string)

Correo que aparecerá como remite

***<a id="SMTPClient_Client_SetSujeto_System_String_"></a> SetSujeto\(string\)***

Especifica el sujeto del mensaje.

```csharp
public void SetSujeto(string Subject)
```

**Parameters**

`Subject` [string](https://learn.microsoft.com/dotnet/api/system.string)

Sujeto a escribir



## <a id="SMTPClient_SMTPConnectionException"></a> Class SMTPConnectionException

Namespace: [SMTPClient](SMTPClient.md)  
Assembly: SMTPClient.dll  

Excepción producida si falla la conexión con el servidor SMTP

```csharp
public class SMTPConnectionException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[SMTPConnectionException](SMTPClient.SMTPConnectionException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="SMTPClient_SMTPConnectionException__ctor"></a> SMTPConnectionException\(\)***

```csharp
public SMTPConnectionException()
```

***<a id="SMTPClient_SMTPConnectionException__ctor_System_String_"></a> SMTPConnectionException\(string\)***

```csharp
public SMTPConnectionException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="SMTPClient_SMTPConnectionException__ctor_System_String_System_Exception_"></a> SMTPConnectionException\(string, Exception\)***

```csharp
public SMTPConnectionException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)



## <a id="SMTPClient_SMTPSendException"></a> Class SMTPSendException

Namespace: [SMTPClient](SMTPClient.md)  
Assembly: SMTPClient.dll  

Excepción producida si ocurre un error a la hora de enviar el correo

```csharp
public class SMTPSendException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[SMTPSendException](SMTPClient.SMTPSendException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="SMTPClient_SMTPSendException__ctor"></a> SMTPSendException\(\)***

```csharp
public SMTPSendException()
```

***<a id="SMTPClient_SMTPSendException__ctor_System_String_"></a> SMTPSendException\(string\)***

```csharp
public SMTPSendException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="SMTPClient_SMTPSendException__ctor_System_String_System_Exception_"></a> SMTPSendException\(string, Exception\)***

```csharp
public SMTPSendException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)



# <a id="Utils"></a> Namespace Utils

**Classes**

 [Utiles](Utils.Utiles.md)

Clase que proporciona métodos útiles para operaciones comunes, como hash de datos y manipulación de fechas.



## <a id="Utils_Utiles"></a> Class Utiles

Namespace: [Utils](Utils.md)  
Assembly: Utiles.dll  

Clase que proporciona métodos útiles para operaciones comunes, como hash de datos y manipulación de fechas.

```csharp
public class Utiles
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Utiles](Utils.Utiles.md)

</Details><br>

**Methods**

***<a id="Utils_Utiles_GetCurrentDate"></a> GetCurrentDate\(\)***

Obtiene la fecha y hora actuales en formato de cadena "yyyyMMdd HH:mm:ss".

```csharp
public static string GetCurrentDate()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

La fecha y hora actuales en formato de cadena.

**Remarks**

Visualmente este es el formato ('2020-01-20 03:23:20')

***<a id="Utils_Utiles_Hash256String_System_String_"></a> Hash256String\(string\)***

Genera un hash SHA256 de la cadena especificada y devuelve el resultado como una cadena hexadecimal.

```csharp
public static string Hash256String(string value)
```

**Parameters**

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

La cadena para la cual se generará el hash.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El hash SHA256 generado como una cadena en formato hexadecimal.

***<a id="Utils_Utiles_Hash512_System_String_System_String_"></a> Hash512\(string, string\)***

Genera un hash SHA512 de la cadena especificada junto con la sal proporcionada (opcional).

```csharp
public static string Hash512(string str, string salt = "")
```

**Parameters**

`str` [string](https://learn.microsoft.com/dotnet/api/system.string)

Cadena a hashear.

`salt` [string](https://learn.microsoft.com/dotnet/api/system.string)

Sal utilizada para el hash (opcional).

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El hash generado como una cadena.


# <a id="VisorEventos"></a> Namespace VisorEventos

**Classes**

 [Visor](VisorEventos.Visor.md)

Clase que representa un visor utilizado para la visualización y gestión de datos.


## <a id="VisorEventos_Visor"></a> Class Visor

Namespace: [VisorEventos](VisorEventos.md)  
Assembly: VisorEventos.dll  

Clase que representa un visor utilizado para la visualización y gestión de datos.

```csharp
public class Visor : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[Visor](VisorEventos.Visor.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>

**Constructors**

***<a id="VisorEventos_Visor__ctor"></a> Visor\(\)***

Constructor de la clase Visor que inicializa y carga elementos al crearse una instancia.

```csharp
public Visor()
```

**Methods**

***<a id="VisorEventos_Visor_DateTimeToMySQLDate_System_String_"></a> DateTimeToMySQLDate\(string\)***

Convierte una fecha y hora en formato de cadena a un formato compatible con MySQL (YYYY-MM-DD HH:mm:ss).

```csharp
public static string DateTimeToMySQLDate(string DateTime)
```

**Parameters**

`DateTime` [string](https://learn.microsoft.com/dotnet/api/system.string)

Fecha y hora en formato de cadena a convertir.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

Fecha y hora en formato MySQL.

***<a id="VisorEventos_Visor_GetTipoFiltro"></a> GetTipoFiltro\(\)***

Obtiene el tipo de filtro seleccionado.

```csharp
public string GetTipoFiltro()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El tipo de filtro seleccionado como una cadena.

***<a id="VisorEventos_Visor_LoadComboBox_System_Collections_Generic_List_System_String__"></a> LoadComboBox\(List<string\>\)***

Carga una lista de cadenas en el origen de datos del ComboBox.

```csharp
public void LoadComboBox(List<string> Lista)
```

**Parameters**

`Lista` [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Lista de cadenas a cargar en el ComboBox.


# <a id="Zonas"></a> Namespace Zonas

**Classes**

 [DetailsZona](Zonas.DetailsZona.md)

Control de usuario para visualización de detalles de zona, incluyendo información gráfica y manejo de eventos.

 [Zona.ExcepcionParadaZona](Zonas.Zona.ExcepcionParadaZona.md)

Representa una excepción personalizada que se produce cuando se produce una parada en una zona del sistema.

 [ZonaTransfer.LecturaRfidIncorrectaException](Zonas.ZonaTransfer.LecturaRfidIncorrectaException.md)

Clase de excepción para la lectura incorrecta de RFID.

 [RegistroBarrica](Zonas.RegistroBarrica.md)

Representa un registro de una barrica en el sistema.

 [ZonaTransfer.ReseteoZonaException](Zonas.ZonaTransfer.ReseteoZonaException.md)

Clase de excepción para el reseteo de zona.

 [ZonaLinea.ReseteoZonaException](Zonas.ZonaLinea.ReseteoZonaException.md)

Clase que representa una excepción personalizada que se produce cuando se necesita resetear una zona.

 [ZonaEntrada.ReseteoZonaException](Zonas.ZonaEntrada.ReseteoZonaException.md)

Excepción que se lanza cuando se produce un error al restablecer la zona.

 [Zona](Zonas.Zona.md)

Lógica de interacción para Zona.xaml

 [ZonaEntrada](Zonas.ZonaEntrada.md)

Lógica de interacción para ZonaLinea.xaml

 [ZonaLinea](Zonas.ZonaLinea.md)

Lógica de interacción para ZonaLinea.xaml

 [ZonaTransfer](Zonas.ZonaTransfer.md)

Lógica de interacción para ZonaTransfer.xaml

**Structs**

 [Zona.ExcepcionZona](Zonas.Zona.ExcepcionZona.md)

**Enums**

 [EstadoLinea](Zonas.EstadoLinea.md)

Define los posibles estados de una línea de producción.



## <a id="Zonas_DetailsZona"></a> Class DetailsZona

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Control de usuario para visualización de detalles de zona, incluyendo información gráfica y manejo de eventos.

```csharp
public class DetailsZona : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[DetailsZona](Zonas.DetailsZona.md)

</Details><br>


**Constructors**

***<a id="Zonas_DetailsZona__ctor_SQLHandler_ConfiguracionZona_System_Boolean_System_Boolean_System_Boolean_Zonas_Zona_"></a> DetailsZona\(ConfiguracionZona, bool, bool, bool, Zona\)***

```csharp
public DetailsZona(ConfiguracionZona configZona, bool basculaActiva, bool PLCActivo, bool RFIDActivo, Zona Zona)
```

**Parameters**

`configZona` ConfiguracionZona

`basculaActiva` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`PLCActivo` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RFIDActivo` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Zona` [Zona](Zonas.Zona.md)

**Fields**

***<a id="Zonas_DetailsZona_Collection"></a> Collection***

Serie de datos para la colección que alimenta el gráfico.

```csharp
public LineSeries Collection
```

**Field Value**

 LineSeries

**Properties**

***<a id="Zonas_DetailsZona_Grafico"></a> Grafico***

Modelo para el gráfico asociado a los datos de la zona.

```csharp
public PlotModel Grafico { get; set; }
```

**Property Value**

 PlotModel

**Methods**

***<a id="Zonas_DetailsZona_AddToCollection_System_Int32_"></a> AddToCollection\(int\)***

Agrega un nuevo punto de datos a la colección para la representación gráfica del pesaje.

```csharp
public void AddToCollection(int Peso)
```

**Parameters**

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Valor del peso a añadir.

***<a id="Zonas_DetailsZona_AñadirPesajeGrafico_System_String_"></a> AñadirPesajeGrafico\(string\)***

Agrega un peso al gráfico.

```csharp
public void AñadirPesajeGrafico(string Peso)
```

**Parameters**

`Peso` [string](https://learn.microsoft.com/dotnet/api/system.string)

Peso a añadir al gráfico.

***<a id="Zonas_DetailsZona_SetDetallesPLC_System_Boolean_System_Boolean_System_Boolean_System_Boolean_System_Object_"></a> SetDetallesPLC\(bool, bool, bool, bool, object\)***

Actualiza los detalles del PLC en la interfaz gráfica.

```csharp
public void SetDetallesPLC(bool StatusTag, bool StatusZona, bool StatusPesaje, bool PesadoOK, object EstadoLinea)
```

**Parameters**

`StatusTag` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Estado del tag.

`StatusZona` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Estado de la zona.

`StatusPesaje` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Estado del pesaje.

`PesadoOK` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si el pesaje fue correcto.

`EstadoLinea` [object](https://learn.microsoft.com/dotnet/api/system.object)

Estado actual de la línea.


## <a id="Zonas_EstadoLinea"></a> Enum EstadoLinea

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Define los posibles estados de una línea de producción.

```csharp
public enum EstadoLinea
```

**Fields**

`ESPERANDO_PALET = 0` 

El estado cuando la línea está esperando un palet.



`ESPERANDO_PESO = 2` 

El estado cuando la línea está esperando un peso.



`ESPERANDO_SALIDA = 3` 

El estado cuando la línea está esperando una salida.



`ESPERANDO_TAG = 1` 

El estado cuando la línea está esperando un tag.



`SALIENDO_PALET = 4` 

El estado cuando un palet está saliendo de la línea.


## <a id="Zonas_RegistroBarrica"></a> Class RegistroBarrica

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Representa un registro de una barrica en el sistema.

```csharp
public class RegistroBarrica
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RegistroBarrica](Zonas.RegistroBarrica.md)

</Details><br>

**Properties**

***<a id="Zonas_RegistroBarrica_Diferencia_Volumen"></a> Diferencia\_Volumen***

Obtiene o establece la diferencia de volumen entre la entrada y la salida de la barrica.

```csharp
public double Diferencia_Volumen { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_RegistroBarrica_Fecha"></a> Fecha***

Obtiene o establece la fecha del registro.

```csharp
public string Fecha { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="Zonas_RegistroBarrica_Finalizado"></a> Finalizado***

Obtiene o establece el estado de finalización de la barrica.

```csharp
public int Finalizado { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_RegistroBarrica_Merma"></a> Merma***

Obtiene o establece la merma de la barrica.

```csharp
public double Merma { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_RegistroBarrica_Tag"></a> Tag***

Obtiene o establece el tag de la barrica.

```csharp
public string Tag { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="Zonas_RegistroBarrica_Volumen_Anterior"></a> Volumen\_Anterior***

Obtiene o establece el volumen anterior de la barrica.

```csharp
public double Volumen_Anterior { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_RegistroBarrica_Volumen_Entrada"></a> Volumen\_Entrada***

Obtiene o establece el volumen de entrada de la barrica.

```csharp
public double Volumen_Entrada { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_RegistroBarrica_Volumen_Salida"></a> Volumen\_Salida***

Obtiene o establece el volumen de salida de la barrica.

```csharp
public double Volumen_Salida { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)



## <a id="Zonas_Zona_ExcepcionParadaZona"></a> Class Zona.ExcepcionParadaZona

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Representa una excepción personalizada que se produce cuando se produce una parada en una zona del sistema.

```csharp
public class Zona.ExcepcionParadaZona : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[Zona.ExcepcionParadaZona](Zonas.Zona.ExcepcionParadaZona.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="Zonas_Zona_ExcepcionParadaZona__ctor"></a> ExcepcionParadaZona\(\)***

Inicializa una nueva instancia de la clase ExcepcionParadaZona.

```csharp
public ExcepcionParadaZona()
```

***<a id="Zonas_Zona_ExcepcionParadaZona__ctor_System_String_"></a> ExcepcionParadaZona\(string\)***

Inicializa una nueva instancia de la clase ExcepcionParadaZona con un mensaje especificado.

```csharp
public ExcepcionParadaZona(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe la excepción.

***<a id="Zonas_Zona_ExcepcionParadaZona__ctor_System_String_System_Exception_"></a> ExcepcionParadaZona\(string, Exception\)***

Inicializa una nueva instancia de la clase ExcepcionParadaZona con un mensaje especificado y una excepción interna.

```csharp
public ExcepcionParadaZona(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe la excepción.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="Zonas_Zona_ExcepcionZona"></a> Struct Zona.ExcepcionZona

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

```csharp
public struct Zona.ExcepcionZona
```
**Properties**

***<a id="Zonas_Zona_ExcepcionZona_Descripcion"></a> Descripcion***

```csharp
public string Descripcion { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="Zonas_Zona_ExcepcionZona_Titulo"></a> Titulo***

```csharp
public string Titulo { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)


## <a id="Zonas_Zona"></a> Class Zona

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Lógica de interacción para Zona.xaml

```csharp
public class Zona : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[Zona](Zonas.Zona.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>

**Constructors**

***<a id="Zonas_Zona__ctor"></a> Zona\(\)***

Constructor por defecto de la clase Zona

```csharp
public Zona()
```

***<a id="Zonas_Zona__ctor_System_Int32_SQLHandler_ConectorSQL_SQLHandler_ParametrosApp_System_Boolean_"></a> Zona\(int, ConectorSQL, ParametrosApp, bool\)***

Constructor de la clase Zona

```csharp
public Zona(int ID, ConectorSQL dbconn, ParametrosApp ConfigActual, bool DebugMode = false)
```

**Parameters**

`ID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El identificador de la zona

`dbconn` ConectorSQL

El conector SQL para la base de datos

`ConfigActual` ParametrosApp

Los parámetros de configuración de la aplicación

`DebugMode` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Un valor booleano que indica si el modo debug está activo o no

**Fields**

***<a id="Zonas_Zona_BarrilReparado"></a> BarrilReparado***

Obtiene o establece si el barril ha sido reparado o no.

```csharp
public bool BarrilReparado
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_BasculaActiva"></a> BasculaActiva***

Obtiene o establece si la báscula está activa o no.

```csharp
public bool BasculaActiva
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_BasculaZona"></a> BasculaZona***

Representa la báscula de la zona.

```csharp
public Bascula BasculaZona
```

**Field Value**

 Bascula

***<a id="Zonas_Zona_CicloCorrecto"></a> CicloCorrecto***

Obtiene o establece si el ciclo de la zona ha sido correcto o no.

```csharp
public bool CicloCorrecto
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_ConfiguracionApp"></a> ConfiguracionApp***

Representa los parámetros de la aplicación.

```csharp
public ParametrosApp ConfiguracionApp
```

**Field Value**

 ParametrosApp

***<a id="Zonas_Zona_DatosPesaje"></a> DatosPesaje***

Representa los datos de pesaje de un palet.

```csharp
public IdentificacionPalet DatosPesaje
```

**Field Value**

 IdentificacionPalet

***<a id="Zonas_Zona_DetallesZona"></a> DetallesZona***

Representa los detalles de la zona.

```csharp
public DetailsZona DetallesZona
```

**Field Value**

 [DetailsZona](Zonas.DetailsZona.md)

***<a id="Zonas_Zona_ErroresZona"></a> ErroresZona***

Representa el temporizador que controla los errores de la zona.

```csharp
public Timer ErroresZona
```

**Field Value**

 [Timer](https://learn.microsoft.com/dotnet/api/system.timers.timer)

***<a id="Zonas_Zona_EstaActivaProperty"></a> EstaActivaProperty***

Representa la propiedad de dependencia que indica si la zona está activa o no.

```csharp
public static readonly DependencyProperty EstaActivaProperty
```

**Field Value**

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

***<a id="Zonas_Zona_EstadoActualLinea"></a> EstadoActualLinea***

Obtiene o establece el estado actual de la línea de producción.

```csharp
public EstadoLinea EstadoActualLinea
```

**Field Value**

 [EstadoLinea](Zonas.EstadoLinea.md)

***<a id="Zonas_Zona_FinalPalet"></a> FinalPalet***

Obtiene o establece si el palet ha llegado al final de la zona o no.

```csharp
public bool FinalPalet
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_HaSidoResetada"></a> HaSidoResetada***

Obtiene o establece si la zona ha sido reseteada.

```csharp
public bool HaSidoResetada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_ID_Actual"></a> ID\_Actual***

Obtiene o establece el identificador actual de la zona.

```csharp
public int ID_Actual
```

**Field Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_Zona_IdPesaje"></a> IdPesaje***

```csharp
public int IdPesaje
```

**Field Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_Zona_IdentificacionCompletada"></a> IdentificacionCompletada***

Obtiene o establece si la identificación del palet ha sido completada o no.

```csharp
public bool IdentificacionCompletada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_InventarioTags"></a> InventarioTags***

```csharp
public ObservableHashSet<string> InventarioTags
```

**Field Value**

 ObservableHashSet<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

***<a id="Zonas_Zona_IsWorkingThreadBascula"></a> IsWorkingThreadBascula***

Obtiene o establece si el hilo ThreadBascula está trabajando o no.

```csharp
public bool IsWorkingThreadBascula
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_IsWorkingThreadIdentification"></a> IsWorkingThreadIdentification***

Obtiene o establece si el hilo ThreadIdentificacion está trabajando o no.

```csharp
public bool IsWorkingThreadIdentification
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_IsWorkingThreadPLCStatus"></a> IsWorkingThreadPLCStatus***

Obtiene o establece si el hilo ThreadPLCStatus está trabajando o no.

```csharp
public bool IsWorkingThreadPLCStatus
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_IsWorkingThreadPLCVariables"></a> IsWorkingThreadPLCVariables***

Obtiene o establece si el hilo ThreadPLCVariables está trabajando o no.

```csharp
public bool IsWorkingThreadPLCVariables
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_IsWorkingThreadRFID"></a> IsWorkingThreadRFID***

Obtiene o establece si el hilo ThreadRFID está trabajando o no.

```csharp
public bool IsWorkingThreadRFID
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_LecturasFotocelulaCorrectasCount"></a> LecturasFotocelulaCorrectasCount***

```csharp
public int LecturasFotocelulaCorrectasCount
```

**Field Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_Zona_ListaRegistros"></a> ListaRegistros***

```csharp
public ObservableCollection<RegistroPesaje> ListaRegistros
```

**Field Value**

 [ObservableCollection](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection\-1)<RegistroPesaje\>

***<a id="Zonas_Zona_Logger"></a> Logger***

```csharp
public ILog Logger
```

**Field Value**

 ILog

***<a id="Zonas_Zona_ModoDebug"></a> ModoDebug***

Obtiene o establece el modo de depuración de la zona.

```csharp
public bool ModoDebug
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_NotificadoError"></a> NotificadoError***

Obtiene o establece si se ha notificado un error en la zona.

```csharp
public bool NotificadoError
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_PLC"></a> PLC***

Representa el PLC de la zona.

```csharp
public PLCLegacy PLC
```

**Field Value**

 PLCLegacy

***<a id="Zonas_Zona_PLCActivado"></a> PLCActivado***

Obtiene o establece si el PLC está activado o no.

```csharp
public bool PLCActivado
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_PersistenciaZona"></a> PersistenciaZona***

Representa la persistencia de la zona en la base de datos.

```csharp
public PersistenciaZona PersistenciaZona
```

**Field Value**

 PersistenciaZona

***<a id="Zonas_Zona_PesosEstables"></a> PesosEstables***

```csharp
public List<double> PesosEstables
```

**Field Value**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

***<a id="Zonas_Zona_RFID"></a> RFID***

Representa el lector TCP de la zona.

```csharp
public LectorTCP RFID
```

**Field Value**

 LectorTCP

***<a id="Zonas_Zona_RFIDActivo"></a> RFIDActivo***

Obtiene o establece si el lector TCP está activo o no.

```csharp
public bool RFIDActivo
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_ThreadBascula"></a> ThreadBascula***

Representa el hilo que se encarga de leer el peso de la báscula de la zona.

```csharp
public Thread ThreadBascula
```

**Field Value**

 [Thread](https://learn.microsoft.com/dotnet/api/system.threading.thread)

***<a id="Zonas_Zona_ThreadIdentificacion"></a> ThreadIdentificacion***

Representa el hilo que se encarga de identificar el palet de la zona.

```csharp
public Thread ThreadIdentificacion
```

**Field Value**

 [Thread](https://learn.microsoft.com/dotnet/api/system.threading.thread)

***<a id="Zonas_Zona_ThreadPLCStatus"></a> ThreadPLCStatus***

Representa el hilo que se encarga de leer el estado del PLC de la zona.

```csharp
public Thread ThreadPLCStatus
```

**Field Value**

 [Thread](https://learn.microsoft.com/dotnet/api/system.threading.thread)

***<a id="Zonas_Zona_ThreadPLCVariables"></a> ThreadPLCVariables***

Representa el hilo que se encarga de leer las variables del PLC de la zona.

```csharp
public Thread ThreadPLCVariables
```

**Field Value**

 [Thread](https://learn.microsoft.com/dotnet/api/system.threading.thread)

***<a id="Zonas_Zona_ThreadRFID"></a> ThreadRFID***

Representa el hilo que se encarga de leer el tag RFID de la zona.

```csharp
public Thread ThreadRFID
```

**Field Value**

 [Thread](https://learn.microsoft.com/dotnet/api/system.threading.thread)

***<a id="Zonas_Zona_TiempoFuncionamiento"></a> TiempoFuncionamiento***

```csharp
public int TiempoFuncionamiento
```

**Field Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_Zona_TimeControl"></a> TimeControl***

Representa el temporizador que controla el tiempo de la zona.

```csharp
public Timer TimeControl
```

**Field Value**

 [Timer](https://learn.microsoft.com/dotnet/api/system.timers.timer)

***<a id="Zonas_Zona_ValoresPLCZona"></a> ValoresPLCZona***

Representa los valores del PLC de la zona.

```csharp
public PLCLegacy.PLCData ValoresPLCZona
```

**Field Value**

 PLCLegacy.PLCData

***<a id="Zonas_Zona_configZona"></a> configZona***

Representa la configuración de la zona.

```csharp
public ConfiguracionZona configZona
```

**Field Value**

 ConfiguracionZona

***<a id="Zonas_Zona_dbconn"></a> dbconn***

Representa el conector SQL para la base de datos.

```csharp
public ConectorSQL dbconn
```

**Field Value**

 ConectorSQL

**Properties**

***<a id="Zonas_Zona_ConfigAdicionalZona"></a> ConfigAdicionalZona***

```csharp
public Reader ConfigAdicionalZona { get; set; }
```

**Property Value**

 Reader

***<a id="Zonas_Zona_DatosTransponderDecodificados"></a> DatosTransponderDecodificados***

Obtiene o establece los datos del transponder decodificados.

```csharp
public string DatosTransponderDecodificados { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="Zonas_Zona_EsZonaDeSalida"></a> EsZonaDeSalida***

Obtiene o establece si la zona es de salida o no.

```csharp
public bool EsZonaDeSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_EstaActiva"></a> EstaActiva***

Obtiene o establece el texto que aparece en la cabecera del control.

```csharp
public bool EstaActiva { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_FechaPesaje"></a> FechaPesaje***

```csharp
public DateTime FechaPesaje { get; set; }
```

**Property Value**

 [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

***<a id="Zonas_Zona_HayPalet"></a> HayPalet***

Obtiene o establece si hay un palet en la zona o no.

```csharp
public bool HayPalet { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_Merma"></a> Merma***

Obtiene o establece la merma detectada.

```csharp
public double Merma { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_Zona_ModoSimulacion"></a> ModoSimulacion***

Obtiene o establece el modo de simulación de la zona.

```csharp
public bool ModoSimulacion { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_PLC_Activo"></a> PLC\_Activo***

Obtiene o establece si el PLC está activo o no.

```csharp
public bool PLC_Activo { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_ParteAsociado"></a> ParteAsociado***

Obtiene o establece el parte de trabajo asociado a la zona.

```csharp
public ParteTrabajo ParteAsociado { get; set; }
```

**Property Value**

 ParteTrabajo

***<a id="Zonas_Zona_PesoAnterior"></a> PesoAnterior***

Obtiene o establece el peso anterior de la báscula.

```csharp
public double PesoAnterior { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_Zona_PesoBasculaValor"></a> PesoBasculaValor***

Obtiene o establece el valor del peso de la báscula.

```csharp
public double PesoBasculaValor { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_Zona_PesoValido"></a> PesoValido***

Obtiene o establece si el peso es válido o no.

```csharp
public bool PesoValido { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_Peso_Valido_Bascula"></a> Peso\_Valido\_Bascula***

Obtiene o establece el peso válido de la báscula.

```csharp
public double Peso_Valido_Bascula { get; set; }
```

**Property Value**

 [double](https://learn.microsoft.com/dotnet/api/system.double)

***<a id="Zonas_Zona_Transponder"></a> Transponder***

Obtiene o establece el transponder de la zona.

```csharp
public string Transponder { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="Zonas_Zona_TransponderReconocido"></a> TransponderReconocido***

Obtiene o establece si el transponder ha sido reconocido o no.

```csharp
public bool TransponderReconocido { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_Zona_Zona_Errors"></a> Zona\_Errors***

Obtiene o establece el conjunto de errores de la zona.

```csharp
public HashSet<string> Zona_Errors { get; set; }
```

**Property Value**

 [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

**Methods**

***<a id="Zonas_Zona_ActivarFondo_System_Windows_DependencyObject_System_Windows_DependencyPropertyChangedEventArgs_"></a> ActivarFondo\(DependencyObject, DependencyPropertyChangedEventArgs\)***

Activa el fondo de la zona cuando cambia el valor de la propiedad EstaActiva.

```csharp
public static void ActivarFondo(DependencyObject source, DependencyPropertyChangedEventArgs e)
```

**Parameters**

`source` [DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject)

El objeto que origina el cambio.

`e` [DependencyPropertyChangedEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.dependencypropertychangedeventargs)

Los datos del evento que contienen el valor anterior y el nuevo.

***<a id="Zonas_Zona_ActualizarCajonPeso_System_Object_System_Double_"></a> ActualizarCajonPeso\(object, double\)***

Actualiza el peso del cajón según el valor recibido

```csharp
public void ActualizarCajonPeso(object sender, double Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`Peso` [double](https://learn.microsoft.com/dotnet/api/system.double)

El peso en kilogramos

***<a id="Zonas_Zona_ActualizarPesoBascula_System_Object_System_Double_"></a> ActualizarPesoBascula\(object, double\)***

Actualiza el peso de la báscula según el valor recibido

```csharp
public void ActualizarPesoBascula(object sender, double Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`Peso` [double](https://learn.microsoft.com/dotnet/api/system.double)

El peso en kilogramos

***<a id="Zonas_Zona_AddHandlers"></a> AddHandlers\(\)***

Añade los manejadores de eventos a las funciones de la zona

```csharp
public void AddHandlers()
```

***<a id="Zonas_Zona_AddLogger_ILog_"></a> AddLogger\(ILog\)***

Añade un logger al objeto

```csharp
public void AddLogger(ILog Logger)
```

**Parameters**

`Logger` ILog

El logger a añadir

***<a id="Zonas_Zona_AddMsgToConsole_System_String_"></a> AddMsgToConsole\(string\)***

Añade un mensaje a la consola

```csharp
public void AddMsgToConsole(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje a añadir

***<a id="Zonas_Zona_AddVariableToPLCBuffer_System_String_PLCs_EstructurasPLC_TipoOperacion_System_Int32_"></a> AddVariableToPLCBuffer\(string, TipoOperacion, int\)***

Añade una variable al buffer del PLC.

```csharp
public void AddVariableToPLCBuffer(string Address, EstructurasPLC.TipoOperacion TipoOperacion, int Value)
```

**Parameters**

`Address` [string](https://learn.microsoft.com/dotnet/api/system.string)

La dirección de la variable.

`TipoOperacion` EstructurasPLC.TipoOperacion

El tipo de operación a realizar.

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El valor de la variable.

***<a id="Zonas_Zona_AsociarListaRegistrosTabla_System_Collections_ObjectModel_ObservableCollection_SQLHandler_RegistroPesaje__"></a> AsociarListaRegistrosTabla\(ObservableCollection<RegistroPesaje\>\)***

Asocia una lista de registros de pesaje a la tabla

```csharp
public void AsociarListaRegistrosTabla(ObservableCollection<RegistroPesaje> ListaRegistros)
```

**Parameters**

`ListaRegistros` [ObservableCollection](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection\-1)<RegistroPesaje\>

La lista de registros de pesaje

***<a id="Zonas_Zona_AsociarParteTrabajo_SQLHandler_ParteTrabajo_"></a> AsociarParteTrabajo\(ParteTrabajo\)***

Asocia una parte de trabajo a la zona

```csharp
public void AsociarParteTrabajo(ParteTrabajo Parte)
```

**Parameters**

`Parte` ParteTrabajo

La parte de trabajo a asociar

***<a id="Zonas_Zona_AsyncTimer_System_Func_System_Threading_Tasks_Task__System_TimeSpan_System_Threading_CancellationToken_"></a> AsyncTimer\(Func<Task\>, TimeSpan, CancellationToken\)***

Recube una tarea cancelable y la ejecuta indefinidamente cada 300 milisegundos

```csharp
public static Task AsyncTimer(Func<Task> action, TimeSpan interval, CancellationToken cancellationToken = default)
```

**Parameters**

`action` [Func](https://learn.microsoft.com/dotnet/api/system.func\-1)<[Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)\>

La tarea a ejecutar

`interval` [TimeSpan](https://learn.microsoft.com/dotnet/api/system.timespan)

(No utilizado) Intervalo de tiempo entre repeticiones

`cancellationToken` [CancellationToken](https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken)

Token de cancelacion para interrumpir la tarea

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="Zonas_Zona_CheckForErrors"></a> CheckForErrors\(\)***

Comprueba si hay errores en la zona

```csharp
public void CheckForErrors()
```

***<a id="Zonas_Zona_CheckIfBarrelIsBroken_SQLHandler_IdentificacionPalet_"></a> CheckIfBarrelIsBroken\(IdentificacionPalet\)***

Comprueba si el barril está roto y ha salido por la zona de "malas".

```csharp
public bool CheckIfBarrelIsBroken(IdentificacionPalet LineaParteAbierta)
```

**Parameters**

`LineaParteAbierta` IdentificacionPalet

La identificación del palet que tiene la parte abierta.

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Verdadero si el barril está roto, falso en caso contrario.

***<a id="Zonas_Zona_CheckPesosEstables"></a> CheckPesosEstables\(\)***

Comprueba si los pesos del array son estables

```csharp
public bool CheckPesosEstables()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Un valor booleano que indica si los pesos son estables o no

***<a id="Zonas_Zona_ConnectBascula_ILog_"></a> ConnectBascula\(ILog\)***

Conecta a la báscula de la zona y maneja las posibles excepciones.

```csharp
public void ConnectBascula(ILog bLogger)
```

**Parameters**

`bLogger` ILog

Objeto que implementa la interfaz ILog para registrar los mensajes.

***<a id="Zonas_Zona_ConnectPLC_PLCs_PLCLegacy_"></a> ConnectPLC\(PLCLegacy\)***

Conecta al PLC de la zona y maneja las posibles excepciones.

```csharp
public void ConnectPLC(PLCLegacy PLCAsociado)
```

**Parameters**

`PLCAsociado` PLCLegacy

El objeto que representa el PLC de la zona.

***<a id="Zonas_Zona_ConnectRFID"></a> ConnectRFID\(\)***

Conecta a la antena RFID de la zona y maneja las posibles excepciones.

```csharp
public void ConnectRFID()
```

***<a id="Zonas_Zona_EnviarReseteoBascula"></a> EnviarReseteoBascula\(\)***

Función que resetea la báscula.

```csharp
public void EnviarReseteoBascula()
```

***<a id="Zonas_Zona_EnviarSeñalLecturaRFID"></a> EnviarSeñalLecturaRFID\(\)***

Envía una señal al PLC para indicar que se ha leído el RFID.

```csharp
public Task EnviarSeñalLecturaRFID()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="Zonas_Zona_EnviarSeñalPesajePlc"></a> EnviarSeñalPesajePlc\(\)***

Envía una señal al PLC para indicar que se ha realizado el pesaje.

```csharp
public Task EnviarSeñalPesajePlc()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="Zonas_Zona_EscribirDatosParteEnTag_LectorFEIG_TagRFID_"></a> EscribirDatosParteEnTag\(TagRFID\)***

Escribe los datos del parte en el tag RFID.

```csharp
public void EscribirDatosParteEnTag(TagRFID Tag)
```

**Parameters**

`Tag` TagRFID

El objeto que representa el tag RFID.

***<a id="Zonas_Zona_EsperarPesoValidoBascula"></a> EsperarPesoValidoBascula\(\)***

Espera a que el peso de la báscula sea válido

```csharp
public Task<bool> EsperarPesoValidoBascula()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<[bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>

Un valor booleano que indica si el peso es válido o no

***<a id="Zonas_Zona_EsperarSalidaPalet"></a> EsperarSalidaPalet\(\)***

Espera a que el palet salga de la zona

```csharp
public Task EsperarSalidaPalet()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona que se completa cuando el palet sale de la zona

***<a id="Zonas_Zona_EventoSalidaPeso_System_Object_System_Boolean_"></a> EventoSalidaPeso\(object, bool\)***

Maneja el evento de salida del peso de la báscula

```csharp
public void EventoSalidaPeso(object sender, bool Salida)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`Salida` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Un valor booleano que indica si el peso ha salido o no

***<a id="Zonas_Zona_ForceResetearZona"></a> ForceResetearZona\(\)***

Ejecuta un reseteo forzado de la zona

```csharp
public Task ForceResetearZona()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona que se completa cuando la zona se resetea

***<a id="Zonas_Zona_GenerarDetallesZona"></a> GenerarDetallesZona\(\)***

Genera los detalles de la zona

```csharp
public void GenerarDetallesZona()
```

***<a id="Zonas_Zona_GetAdditionalConfigFromZona"></a> GetAdditionalConfigFromZona\(\)***

Obtiene la configuración adicional de la zona según su identificador

```csharp
public void GetAdditionalConfigFromZona()
```

***<a id="Zonas_Zona_GetRFID"></a> GetRFID\(\)***

Función de polling de la antena para descubrir los tags.

```csharp
public Task GetRFID()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="Zonas_Zona_GetRFIDSalida"></a> GetRFIDSalida\(\)***

Obtiene el RFID de la zona de salida.

```csharp
public Task GetRFIDSalida()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona.

***<a id="Zonas_Zona_GetValueFromAdditionalConfigFile_System_String_"></a> GetValueFromAdditionalConfigFile\(string\)***

Obtiene el valor de un parámetro de configuración adicional a partir de una clave de búsqueda.

```csharp
public string GetValueFromAdditionalConfigFile(string SearchKey)
```

**Parameters**

`SearchKey` [string](https://learn.microsoft.com/dotnet/api/system.string)

La clave de búsqueda del parámetro.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El valor del parámetro, o null si no se encuentra.

***<a id="Zonas_Zona_GuardarDatosPesaje"></a> GuardarDatosPesaje\(\)***

Guarda los datos del pesaje en la base de datos.

```csharp
public bool GuardarDatosPesaje()
```

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Un valor booleano que indica si el guardado fue exitoso o no.

***<a id="Zonas_Zona_HandleMoreThanOneTransponder_System_Object_System_Collections_Generic_HashSet_System_String__"></a> HandleMoreThanOneTransponder\(object, HashSet<string\>\)***

Maneja el caso de que se detecten más de un transpondedor en la zona.

```csharp
public void HandleMoreThanOneTransponder(object sender, HashSet<string> e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que origina el evento.

`e` [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

El conjunto de etiquetas de los transpondedores detectados.

***<a id="Zonas_Zona_InitZona"></a> InitZona\(\)***

Inicia los temporizadores de la zona.

```csharp
public void InitZona()
```

***<a id="Zonas_Zona_LanzarEventoReseteo"></a> LanzarEventoReseteo\(\)***

Método que lanza el evento de reseteo de la zona.

```csharp
public Task LanzarEventoReseteo()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona.

***<a id="Zonas_Zona_LanzarEventoSalida"></a> LanzarEventoSalida\(\)***

Método que lanza el evento de salida de un palet.

```csharp
public void LanzarEventoSalida()
```

***<a id="Zonas_Zona_LanzarExcepcionZona_System_String_System_String_"></a> LanzarExcepcionZona\(string, string\)***

Lanza una excepción de zona con el mensaje y el título dados

```csharp
public void LanzarExcepcionZona(string MensajeExcepcion, string Titulo)
```

**Parameters**

`MensajeExcepcion` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje de la excepción

`Titulo` [string](https://learn.microsoft.com/dotnet/api/system.string)

El título de la excepción

***<a id="Zonas_Zona_MostrarPesoUIBascula_System_Double_"></a> MostrarPesoUIBascula\(double\)***

Muestra el peso en la interfaz de usuario de la báscula

```csharp
public void MostrarPesoUIBascula(double Peso)
```

**Parameters**

`Peso` [double](https://learn.microsoft.com/dotnet/api/system.double)

El peso en kilogramos

***<a id="Zonas_Zona_MostrarUIPesoInvalido"></a> MostrarUIPesoInvalido\(\)***

Muestra la interfaz de usuario cuando el peso es inválido

```csharp
public void MostrarUIPesoInvalido()
```

***<a id="Zonas_Zona_MostrarUIPesoValido"></a> MostrarUIPesoValido\(\)***

Muestra la interfaz de usuario cuando el peso es válido

```csharp
public void MostrarUIPesoValido()
```

***<a id="Zonas_Zona_ObtenerEstadoLinea"></a> ObtenerEstadoLinea\(\)***

Obtiene el estado de la línea desde el PLC.

```csharp
public void ObtenerEstadoLinea()
```

***<a id="Zonas_Zona_ObtenerEstadoZonaPLC"></a> ObtenerEstadoZonaPLC\(\)***

Obtiene el estado de la zona desde el PLC.

```csharp
public Task ObtenerEstadoZonaPLC()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona.

***<a id="Zonas_Zona_ObtenerTag_System_String_"></a> ObtenerTag\(string\)***

Obtiene el Tag de la base de datos, y lo crea si no existe

```csharp
public TagRFID ObtenerTag(string Transponder)
```

**Parameters**

`Transponder` [string](https://learn.microsoft.com/dotnet/api/system.string)

ID del tag

**Returns**

 TagRFID

***<a id="Zonas_Zona_OnIdentificacionValida_System_Boolean_"></a> OnIdentificacionValida\(bool\)***

Método que invoca el evento IdentificacionCompletadaEvent.

```csharp
public void OnIdentificacionValida(bool IdentificacionCompletada)
```

**Parameters**

`IdentificacionCompletada` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si la identificación se ha completado con éxito.

***<a id="Zonas_Zona_OnPesoValido_System_Double_"></a> OnPesoValido\(double\)***

Método que invoca el evento OnValidPeso.

```csharp
public void OnPesoValido(double Peso)
```

**Parameters**

`Peso` [double](https://learn.microsoft.com/dotnet/api/system.double)

El peso del palet en kilogramos.

***<a id="Zonas_Zona_OnSalidaPalet_System_Boolean_"></a> OnSalidaPalet\(bool\)***

Método que invoca el evento SalidaPalet.

```csharp
public void OnSalidaPalet(bool SalidaPalet)
```

**Parameters**

`SalidaPalet` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si se ha producido la salida de un palet.

***<a id="Zonas_Zona_OnTieneExcepcion_Zonas_Zona_ExcepcionZona_"></a> OnTieneExcepcion\(ExcepcionZona\)***

Método que invoca el evento TieneExcepcion.

```csharp
public void OnTieneExcepcion(Zona.ExcepcionZona Excepcion)
```

**Parameters**

`Excepcion` [Zona](Zonas.Zona.md).[ExcepcionZona](Zonas.Zona.ExcepcionZona.md)

La excepción que se ha producido.

***<a id="Zonas_Zona_OnZonaDisponible_System_Boolean_"></a> OnZonaDisponible\(bool\)***

Método que invoca el evento ZonaDisponible.

```csharp
public void OnZonaDisponible(bool ZonaDisponible)
```

**Parameters**

`ZonaDisponible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si la zona está disponible.

***<a id="Zonas_Zona_PararTimersZona"></a> PararTimersZona\(\)***

Detiene los timers de la zona

```csharp
public void PararTimersZona()
```

***<a id="Zonas_Zona_PesarBascula_System_Object_System_Timers_ElapsedEventArgs_"></a> PesarBascula\(object, ElapsedEventArgs\)***

Pesa la báscula, en dependencia de si el hilo de manejo de la báscula está en ejecucion

```csharp
public void PesarBascula(object sender, ElapsedEventArgs e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`e` [ElapsedEventArgs](https://learn.microsoft.com/dotnet/api/system.timers.elapsedeventargs)

Los argumentos del evento

***<a id="Zonas_Zona_QuitarSeñalLecturaRFID"></a> QuitarSeñalLecturaRFID\(\)***

Quita la señal al PLC que indica que se ha leído el RFID.

```csharp
public Task QuitarSeñalLecturaRFID()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

***<a id="Zonas_Zona_RaiseExceptionZona_System_String_System_String_System_String_"></a> RaiseExceptionZona\(string, string, string\)***

Genera una excepción de zona con la descripción, el título y el texto de error dados

```csharp
public void RaiseExceptionZona(string Descripcion, string Titulo, string TextoErrorZona)
```

**Parameters**

`Descripcion` [string](https://learn.microsoft.com/dotnet/api/system.string)

La descripción de la excepción

`Titulo` [string](https://learn.microsoft.com/dotnet/api/system.string)

El título de la excepción

`TextoErrorZona` [string](https://learn.microsoft.com/dotnet/api/system.string)

El texto de error de la zona

***<a id="Zonas_Zona_ResetearBascula_System_Object_System_Windows_RoutedEventArgs_"></a> ResetearBascula\(object, RoutedEventArgs\)***

Resetea la báscula a cero

```csharp
public void ResetearBascula(object sender, RoutedEventArgs e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`e` [RoutedEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.routedeventargs)

Los argumentos del evento

***<a id="Zonas_Zona_ResetearZona"></a> ResetearZona\(\)***

Resetea la zona

```csharp
public Task ResetearZona()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona que se completa cuando la zona se resetea

***<a id="Zonas_Zona_RunTareasTagEntrada_System_String_"></a> RunTareasTagEntrada\(string\)***

Ejecuta las tareas para procesar la etiqueta RFID en la zona de entrada.

```csharp
public void RunTareasTagEntrada(string Transponder)
```

**Parameters**

`Transponder` [string](https://learn.microsoft.com/dotnet/api/system.string)

La etiqueta del transpondedor.

***<a id="Zonas_Zona_RunTareasTagSalida_System_String_"></a> RunTareasTagSalida\(string\)***

Ejecuta las tareas para la etiqueta RFID en la zona de salida.

```csharp
public void RunTareasTagSalida(string Transponder)
```

**Parameters**

`Transponder` [string](https://learn.microsoft.com/dotnet/api/system.string)

La etiqueta del transpondedor.

***<a id="Zonas_Zona_SafeUIConsoleLog_System_String_"></a> SafeUIConsoleLog\(string\)***

Añade un mensaje al registro de la consola de forma segura

```csharp
public void SafeUIConsoleLog(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje a añadir

***<a id="Zonas_Zona_SafeUIContentText_System_Windows_Controls_Label_System_String_"></a> SafeUIContentText\(Label, string\)***

Establece el contenido de texto de un elemento de la interfaz de usuario de forma segura

```csharp
public void SafeUIContentText(Label Element, string Content)
```

**Parameters**

`Element` [Label](https://learn.microsoft.com/dotnet/api/system.windows.controls.label)

El elemento de la interfaz de usuario

`Content` [string](https://learn.microsoft.com/dotnet/api/system.string)

El contenido de texto

***<a id="Zonas_Zona_SafeUIPLCColors"></a> SafeUIPLCColors\(\)***

Cambia el color de la interfaz de usuario según el estado del PLC, en colores verde o rojo segun el estado de las operaciones.

```csharp
public void SafeUIPLCColors()
```

***<a id="Zonas_Zona_SetValidPeso_System_Double_"></a> SetValidPeso\(double\)***

Establece el peso válido según el valor recibido

```csharp
public Task SetValidPeso(double Peso)
```

**Parameters**

`Peso` [double](https://learn.microsoft.com/dotnet/api/system.double)

El peso en kilogramos

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea asíncrona que se completa cuando el peso es válido

***<a id="Zonas_Zona_SetValidTransponder_System_String_"></a> SetValidTransponder\(string\)***

Establece el transpondedor como válido y envía una señal al PLC.

```csharp
public void SetValidTransponder(string Tag)
```

**Parameters**

`Tag` [string](https://learn.microsoft.com/dotnet/api/system.string)

La etiqueta del transpondedor.

***<a id="Zonas_Zona_ShowErrors_System_Object_System_Windows_Input_MouseButtonEventArgs_"></a> ShowErrors\(object, MouseButtonEventArgs\)***

Muestra los errores de la zona en un mensaje

```csharp
public void ShowErrors(object sender, MouseButtonEventArgs e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

Los argumentos del evento

***<a id="Zonas_Zona_ShowInfo_System_Object_System_Windows_Input_MouseButtonEventArgs_"></a> ShowInfo\(object, MouseButtonEventArgs\)***

Muestra la información de la zona en una ventana

```csharp
public void ShowInfo(object sender, MouseButtonEventArgs e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que llama al método

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

Los argumentos del evento

***<a id="Zonas_Zona_ShowZonaDesactivada"></a> ShowZonaDesactivada\(\)***

Muestra la interfaz de usuario cuando la zona está desactivada

```csharp
public void ShowZonaDesactivada()
```

***<a id="Zonas_Zona_StartSimulation"></a> StartSimulation\(\)***

Inicia o detiene la simulación de la zona

```csharp
public void StartSimulation()
```

***<a id="Zonas_Zona_StartZona_PLCs_PLCLegacy_"></a> StartZona\(PLCLegacy\)***

Inicia la zona con el PLC asociado

```csharp
public void StartZona(PLCLegacy PLCAsociado)
```

**Parameters**

`PLCAsociado` PLCLegacy

El PLC asociado a la zona

***<a id="Zonas_Zona_StopZona"></a> StopZona\(\)***

Detiene la zona

```csharp
public void StopZona()
```

***<a id="Zonas_Zona_TransponderReconocidoEnLinea_System_Object_System_Collections_Generic_HashSet_System_String__"></a> TransponderReconocidoEnLinea\(object, HashSet<string\>\)***

Evento que se ejecuta cada vez que se detecta un tag en la zona.

```csharp
public void TransponderReconocidoEnLinea(object sender, HashSet<string> e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

`e` [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

***<a id="Zonas_Zona_UnsetValidPeso"></a> UnsetValidPeso\(\)***

Desestablece el peso válido y lo pone a 0

```csharp
public void UnsetValidPeso()
```

***<a id="Zonas_Zona_UnsetValidTransponder"></a> UnsetValidTransponder\(\)***

Desacopla el transponder y elimina la señal del PLC.

```csharp
public void UnsetValidTransponder()
```

***<a id="Zonas_Zona_IdentificacionCompletadaEvent"></a> IdentificacionCompletadaEvent***

Evento que se produce cuando se completa la identificación de la zona.

```csharp
public event EventHandler<bool> IdentificacionCompletadaEvent
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>

***<a id="Zonas_Zona_OnValidPeso"></a> OnValidPeso***

Evento que se produce cuando se valida el peso de un palet.

```csharp
public event EventHandler<double> OnValidPeso
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

***<a id="Zonas_Zona_SalidaPalet"></a> SalidaPalet***

Evento que se produce cuando se produce la salida de un palet.

```csharp
public event EventHandler<bool> SalidaPalet
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>

***<a id="Zonas_Zona_TieneExcepcion"></a> TieneExcepcion***

Evento que se produce cuando se detecta una excepción en la zona.

```csharp
public event EventHandler<Zona.ExcepcionZona> TieneExcepcion
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[Zona](Zonas.Zona.md).[ExcepcionZona](Zonas.Zona.ExcepcionZona.md)\>

***<a id="Zonas_Zona_ZonaDisponible"></a> ZonaDisponible***

Evento que se produce cuando la zona está disponible para recibir un palet.

```csharp
public event EventHandler<bool> ZonaDisponible
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<[bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>




## <a id="Zonas_ZonaEntrada_ReseteoZonaException"></a> Class ZonaEntrada.ReseteoZonaException

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Excepción que se lanza cuando se produce un error al restablecer la zona.

```csharp
public class ZonaEntrada.ReseteoZonaException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ZonaEntrada.ReseteoZonaException](Zonas.ZonaEntrada.ReseteoZonaException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>


**Constructors**

***<a id="Zonas_ZonaEntrada_ReseteoZonaException__ctor_System_String_"></a> ReseteoZonaException\(string\)***

Inicializa una nueva instancia de la clase ReseteoZonaException con un mensaje de error especificado.

```csharp
public ReseteoZonaException(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

Mensaje de error que explica la razón de la excepción.


## <a id="Zonas_ZonaEntrada"></a> Class ZonaEntrada

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Lógica de interacción para ZonaLinea.xaml

```csharp
public class ZonaEntrada : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[ZonaEntrada](Zonas.ZonaEntrada.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>

**Constructors**

***<a id="Zonas_ZonaEntrada__ctor"></a> ZonaEntrada\(\)***

Inicializa una nueva instancia de la clase ZonaEntrada.

```csharp
public ZonaEntrada()
```

**Fields**

***<a id="Zonas_ZonaEntrada_AntenaConectada"></a> AntenaConectada***

Obtiene o establece un valor que indica si la antena está conectada.

```csharp
public bool AntenaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_BasculaConectada"></a> BasculaConectada***

Obtiene o establece un valor que indica si la báscula está conectada.

```csharp
public bool BasculaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_IsWorkingThreadAntena"></a> IsWorkingThreadAntena***

Obtiene o establece un valor que indica si el subproceso de antena está en funcionamiento.

```csharp
public bool IsWorkingThreadAntena
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_IsWorkingThreadEstadoZona"></a> IsWorkingThreadEstadoZona***

Obtiene o establece un valor que indica si el subproceso de estado de la zona está en funcionamiento.

```csharp
public bool IsWorkingThreadEstadoZona
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_IsWorkingThreadVariablesPlc"></a> IsWorkingThreadVariablesPlc***

Obtiene o establece un valor que indica si el subproceso de variables PLC está en funcionamiento.

```csharp
public bool IsWorkingThreadVariablesPlc
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_PlcConectado"></a> PlcConectado***

Obtiene o establece un valor que indica si el PLC está conectado.

```csharp
public bool PlcConectado
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Properties**

***<a id="Zonas_ZonaEntrada_AnomaliaSalida"></a> AnomaliaSalida***

Obtiene o establece un valor que indica si hay una anomalía de salida.

```csharp
public bool AnomaliaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_ContadorCiclos"></a> ContadorCiclos***

Obtiene o establece el contador de ciclos.

```csharp
public int ContadorCiclos { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaEntrada_ExisteRegistroAnterior"></a> ExisteRegistroAnterior***

Obtiene o establece un valor que indica si existe un registro anterior.

```csharp
public bool ExisteRegistroAnterior { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_HayPaletEnFinal"></a> HayPaletEnFinal***

Propiedad que indica si hay un pallet en la posición final de la zona.

```csharp
public bool HayPaletEnFinal { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_IdZona"></a> IdZona***

Obtiene o establece el identificador de la zona.

```csharp
public int IdZona { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaEntrada_NecesitaReseteo"></a> NecesitaReseteo***

Obtiene o establece un valor que indica si se necesita un restablecimiento.

```csharp
public bool NecesitaReseteo { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_PesajeCompletado"></a> PesajeCompletado***

Obtiene o establece un valor que indica si el pesaje se ha completado.

```csharp
public bool PesajeCompletado { get; set; }
```

***Property Value***

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_PresenciaSalida"></a> PresenciaSalida***

Obtiene o establece un valor que indica si hay presencia de salida.

```csharp
public bool PresenciaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaEntrada_TransponderEnviado"></a> TransponderEnviado***

Obtiene o establece un valor que indica si el transpondedor se ha enviado.

```csharp
public bool TransponderEnviado { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

***<a id="Zonas_ZonaEntrada_AsociarParteZona_SQLHandler_ParteTrabajo_"></a> AsociarParteZona\(ParteTrabajo\)***

Método que asocia un parte de trabajo a la zona.

```csharp
public void AsociarParteZona(ParteTrabajo DatosParte)
```

**Parameters**

`DatosParte` ParteTrabajo

Los datos del parte de trabajo.

***<a id="Zonas_ZonaEntrada_AsociarPlc_PLCs_PLCLegacy_"></a> AsociarPlc\(PLCLegacy\)***

Función que asocia el Plc a la zona e inicia el modo buffer.

```csharp
public void AsociarPlc(PLCLegacy PlcAsociado)
```

**Parameters**

`PlcAsociado` PLCLegacy

***<a id="Zonas_ZonaEntrada_CargarConfiguracionZona_System_Int32_SQLHandler_ConectorSQL_"></a> CargarConfiguracionZona\(int, ConectorSQL\)***

Método que carga la configuración de la zona desde la base de datos.

```csharp
public void CargarConfiguracionZona(int IdZona, ConectorSQL dbconn)
```

**Parameters**

`IdZona` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El identificador de la zona.

`dbconn` ConectorSQL

La conexión SQL con la base de datos.

***<a id="Zonas_ZonaEntrada_ConectarAntena"></a> ConectarAntena\(\)***

Método que conecta la antena RFID con la zona y suscribe el evento de transponder reconocido.

```csharp
public void ConectarAntena()
```

***<a id="Zonas_ZonaEntrada_ConectarBascula"></a> ConectarBascula\(\)***

Método que conecta la báscula con la zona y suscribe los eventos de detección de peso y pesaje estable.

```csharp
public void ConectarBascula()
```

***<a id="Zonas_ZonaEntrada_DesconectarBascula"></a> DesconectarBascula\(\)***

Método que desconecta la báscula de la zona.

```csharp
public void DesconectarBascula()
```

***<a id="Zonas_ZonaEntrada_EsperarTagValido"></a> EsperarTagValido\(\)***

Método asíncrono que espera a que se reconozca un tag válido por la antena RFID.

```csharp
public Task EsperarTagValido()
```
**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea que se completa cuando se reconoce el tag o se produce una excepción.

***<a id="Zonas_ZonaEntrada_HandleTransponderReconocido_System_Object_System_Collections_Generic_HashSet_System_String__"></a> HandleTransponderReconocido\(object, HashSet<string\>\)***

(Actualmente no funcional) Método que maneja el evento de transponder reconocido por la antena RFID .

```csharp
public void HandleTransponderReconocido(object sender, HashSet<string> Transponders)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Transponders` [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

El conjunto de tags RFID que se reconocen.

***<a id="Zonas_ZonaEntrada_IniciarHilosPlc"></a> IniciarHilosPlc\(\)***

Método que inicia los hilos que se encargan de comunicarse con el PLC.

```csharp
public void IniciarHilosPlc()
```

***<a id="Zonas_ZonaEntrada_LeerPesoBascula_System_Object_System_Int32_"></a> LeerPesoBascula\(object, int\)***

Método que lee el peso de la báscula cuando se detecta un peso.

```csharp
public void LeerPesoBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso detectado.

***<a id="Zonas_ZonaEntrada_LeerPesoEstableBascula_System_Object_System_Int32_"></a> LeerPesoEstableBascula\(object, int\)***

Método que lee el peso de la báscula cuando se estabiliza el pesaje.

```csharp
public void LeerPesoEstableBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso estabilizado.

***<a id="Zonas_ZonaEntrada_ProcesarVariablePlc_PLCs_EstructurasPLC_DatosPLC_"></a> ProcesarVariablePlc\(DatosPLC\)***

Método que procesa una variable del PLC que se recibe directamente.

```csharp
public void ProcesarVariablePlc(EstructurasPLC.DatosPLC Data)
```

**Parameters**

`Data` EstructurasPLC.DatosPLC

Los datos del PLC que se reciben.

***<a id="Zonas_ZonaEntrada_StartHiloAntena"></a> StartHiloAntena\(\)***

Método que inicia el hilo que se encarga de leer el inventario de la antena RFID cada cierto tiempo.

```csharp
public void StartHiloAntena()
```

***<a id="Zonas_ZonaEntrada_StartHiloBascula"></a> StartHiloBascula\(\)***

Método que inicia el hilo que se encarga de enviar el comando de lectura a la báscula cada cierto tiempo.

```csharp
public void StartHiloBascula()
```

***<a id="Zonas_ZonaEntrada_StartZona"></a> StartZona\(\)***

Método que inicia la zona y sus componentes si está activa.

```csharp
public void StartZona()
```


## <a id="Zonas_ZonaLinea_ReseteoZonaException"></a> Class ZonaLinea.ReseteoZonaException

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Clase que representa una excepción personalizada que se produce cuando se necesita resetear una zona.

```csharp
public class ZonaLinea.ReseteoZonaException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ZonaLinea.ReseteoZonaException](Zonas.ZonaLinea.ReseteoZonaException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="Zonas_ZonaLinea_ReseteoZonaException__ctor_System_String_"></a> ReseteoZonaException\(string\)***

Constructor que recibe un mensaje como parámetro e inicializa la excepción con ese mensaje.

```csharp
public ReseteoZonaException(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje de la excepción.


## <a id="Zonas_ZonaLinea"></a> Class ZonaLinea

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Lógica de interacción para ZonaLinea.xaml

```csharp
public class ZonaLinea : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[ZonaLinea](Zonas.ZonaLinea.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>


**Constructors**

***<a id="Zonas_ZonaLinea__ctor"></a> ZonaLinea\(\)***

Constructor que inicializa los componentes de la zona de línea.

```csharp
public ZonaLinea()
```

**Fields**

***<a id="Zonas_ZonaLinea_AntenaConectada"></a> AntenaConectada***

Propiedad que indica si la antena está conectada.

```csharp
public bool AntenaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_BasculaConectada"></a> BasculaConectada***

Propiedad que indica si la báscula está conectada.

```csharp
public bool BasculaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_IsWorkingThreadAntena"></a> IsWorkingThreadAntena***

Propiedad que indica si el hilo de la antena RFID está trabajando.

```csharp
public bool IsWorkingThreadAntena
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_IsWorkingThreadEstadoZona"></a> IsWorkingThreadEstadoZona***

Propiedad que indica si el hilo de estado de la zona está trabajando.

```csharp
public bool IsWorkingThreadEstadoZona
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_IsWorkingThreadVariablesPlc"></a> IsWorkingThreadVariablesPlc***

Propiedad que indica si el hilo de variables del PLC está trabajando.

```csharp
public bool IsWorkingThreadVariablesPlc
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**<a id="Zonas_ZonaLinea_PlcConectado"></a> PlcConectado**

Propiedad que indica si el PLC está conectado.

```csharp
public bool PlcConectado
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Properties**

***<a id="Zonas_ZonaLinea_AnomaliaSalida"></a> AnomaliaSalida***

Propiedad que indica si hay una anomalía en la salida de la zona.

```csharp
public bool AnomaliaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_ContadorCiclos"></a> ContadorCiclos***

Propiedad que almacena el contador de ciclos de la zona.

```csharp
public int ContadorCiclos { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaLinea_ExisteRegistroAnterior"></a> ExisteRegistroAnterior***

Propiedad que indica si existe un registro anterior de la zona en la base de datos.

```csharp
public bool ExisteRegistroAnterior { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_HayPaletEnFinal"></a> HayPaletEnFinal***

Propiedad que indica si hay un pallet en la posición final de la zona.

```csharp
public bool HayPaletEnFinal { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_IdZona"></a> IdZona***

Propiedad que almacena el identificador de la zona.

```csharp
public int IdZona { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaLinea_PesajeCompletado"></a> PesajeCompletado***

Propiedad que indica si el pesaje ha sido completado.

```csharp
public bool PesajeCompletado { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_PresenciaSalida"></a> PresenciaSalida***

Propiedad que indica si hay presencia en la salida de la zona.

```csharp
public bool PresenciaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaLinea_TransponderEnviado"></a> TransponderEnviado***

Propiedad que indica si el transponder ha sido enviado.

```csharp
public bool TransponderEnviado { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

****<a id="Zonas_ZonaLinea_AsociarParteZona_SQLHandler_ParteTrabajo_"></a> AsociarParteZona\(ParteTrabajo\)***

Método que asocia un parte de trabajo a la zona.

```csharp
public void AsociarParteZona(ParteTrabajo DatosParte)
```

**Parameters**

`DatosParte` ParteTrabajo

Los datos del parte de trabajo.

***<a id="Zonas_ZonaLinea_AsociarPlc_PLCs_PLCLegacy_"></a> AsociarPlc\(PLCLegacy\)***

Función que asocia el Plc a la zona e inicia el modo buffer.

```csharp
public void AsociarPlc(PLCLegacy PlcAsociado)
```

**Parameters**

`PlcAsociado` PLCLegacy

***<a id="Zonas_ZonaLinea_CargarConfiguracionZona_System_Int32_SQLHandler_ConectorSQL_"></a> CargarConfiguracionZona\(int, ConectorSQL\)***

Método que carga la configuración de la zona desde la base de datos.

```csharp
public void CargarConfiguracionZona(int IdZona, ConectorSQL dbconn)
```

**Parameters**

`IdZona` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El identificador de la zona.

`dbconn` ConectorSQL

La conexión SQL con la base de datos.

***<a id="Zonas_ZonaLinea_ConectarAntena"></a> ConectarAntena\(\)***

Método que conecta la antena RFID con la zona y suscribe el evento de transponder reconocido.

```csharp
public void ConectarAntena()
```

***<a id="Zonas_ZonaLinea_ConectarBascula"></a> ConectarBascula\(\)***

Método que conecta la báscula con la zona y suscribe los eventos de detección de peso y pesaje estable.

```csharp
public void ConectarBascula()
```

***<a id="Zonas_ZonaLinea_DesconectarBascula"></a> DesconectarBascula\(\)***

Método que desconecta la báscula de la zona.

```csharp
public void DesconectarBascula()
```

***<a id="Zonas_ZonaLinea_EsperarTagValido"></a> EsperarTagValido\(\)***

Método asíncrono que espera a que se reconozca un tag válido por la antena RFID.

```csharp
public Task EsperarTagValido()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea que se completa cuando se reconoce el tag o se produce una excepción.

***<a id="Zonas_ZonaLinea_HandleTransponderReconocido_System_Object_System_Collections_Generic_HashSet_System_String__"></a> HandleTransponderReconocido\(object, HashSet<string\>\)***

Método que maneja el evento de transponder reconocido por la antena RFID.

```csharp
public void HandleTransponderReconocido(object sender, HashSet<string> Transponders)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Transponders` [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

El conjunto de tags RFID que se reconocen.

***<a id="Zonas_ZonaLinea_IniciarHilosPlc"></a> IniciarHilosPlc\(\)***

Método que inicia los hilos que se encargan de comunicarse con el PLC.

```csharp
public void IniciarHilosPlc()
```

***<a id="Zonas_ZonaLinea_LeerPesoBascula_System_Object_System_Int32_"></a> LeerPesoBascula\(object, int\)***

Método que lee el peso de la báscula cuando se detecta un peso.

```csharp
public void LeerPesoBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso detectado.

***<a id="Zonas_ZonaLinea_LeerPesoEstableBascula_System_Object_System_Int32_"></a> LeerPesoEstableBascula\(object, int\)***

Método que lee el peso de la báscula cuando se estabiliza el pesaje.

```csharp
public void LeerPesoEstableBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que envía el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso estabilizado.

***<a id="Zonas_ZonaLinea_ProcesarVariablePlc_PLCs_EstructurasPLC_DatosPLC_"></a> ProcesarVariablePlc\(DatosPLC\)***

Método que procesa una variable del PLC que se recibe directamente.

```csharp
public void ProcesarVariablePlc(EstructurasPLC.DatosPLC Data)
```

**Parameters**

`Data` EstructurasPLC.DatosPLC

Los datos del PLC que se reciben.

***<a id="Zonas_ZonaLinea_StartHiloAntena"></a> StartHiloAntena\(\)***

Método que inicia el hilo que se encarga de leer el inventario de la antena RFID cada cierto tiempo.

```csharp
public void StartHiloAntena()
```

***<a id="Zonas_ZonaLinea_StartHiloBascula"></a> StartHiloBascula\(\)***

Método que inicia el hilo que se encarga de enviar el comando de lectura a la báscula cada cierto tiempo.

```csharp
public void StartHiloBascula()
```

***<a id="Zonas_ZonaLinea_StartZona"></a> StartZona\(\)***

Método que inicia la zona y sus componentes si está activa.

```csharp
public void StartZona()
```


## <a id="Zonas_ZonaTransfer_LecturaRfidIncorrectaException"></a> Class ZonaTransfer.LecturaRfidIncorrectaException

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Clase de excepción para la lectura incorrecta de RFID.

```csharp
public class ZonaTransfer.LecturaRfidIncorrectaException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ZonaTransfer.LecturaRfidIncorrectaException](Zonas.ZonaTransfer.LecturaRfidIncorrectaException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>


**Constructors**

***<a id="Zonas_ZonaTransfer_LecturaRfidIncorrectaException__ctor_System_String_"></a> LecturaRfidIncorrectaException\(string\)***

Constructor de la clase LecturaRfidIncorrectaException.

```csharp
public LecturaRfidIncorrectaException(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

Mensaje de la excepción.


## <a id="Zonas_ZonaTransfer_ReseteoZonaException"></a> Class ZonaTransfer.ReseteoZonaException

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Clase de excepción para el reseteo de zona.

```csharp
public class ZonaTransfer.ReseteoZonaException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ZonaTransfer.ReseteoZonaException](Zonas.ZonaTransfer.ReseteoZonaException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="Zonas_ZonaTransfer_ReseteoZonaException__ctor_System_String_"></a> ReseteoZonaException\(string\)***

Constructor de la clase ReseteoZonaException.

```csharp
public ReseteoZonaException(string Message)
```

**Parameters**

`Message` [string](https://learn.microsoft.com/dotnet/api/system.string)

Mensaje de la excepción.




## <a id="Zonas_ZonaTransfer"></a> Class ZonaTransfer

Namespace: [Zonas](Zonas.md)  
Assembly: Zonas.dll  

Lógica de interacción para ZonaTransfer.xaml

```csharp
public class ZonaTransfer : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ContentControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol) ← 
[UserControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol) ← 
[ZonaTransfer](Zonas.ZonaTransfer.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

</Details><br>

**Constructors**

***<a id="Zonas_ZonaTransfer__ctor"></a> ZonaTransfer\(\)***

Constructor de la clase ZonaTransfer.

```csharp
public ZonaTransfer()
```

**Fields**

***<a id="Zonas_ZonaTransfer_AntenaConectada"></a> AntenaConectada***

Indica si la antena está conectada.

```csharp
public bool AntenaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_BasculaConectada"></a> BasculaConectada***

Indica si la báscula está conectada.

```csharp
public bool BasculaConectada
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_IsWorkingThreadAntena"></a> IsWorkingThreadAntena***

Indica si el hilo para la antena está trabajando.

```csharp
public bool IsWorkingThreadAntena
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_IsWorkingThreadEstadoZona"></a> IsWorkingThreadEstadoZona***

Indica si el hilo para el estado de la zona está trabajando.

```csharp
public bool IsWorkingThreadEstadoZona
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_IsWorkingThreadVariablesPlc"></a> IsWorkingThreadVariablesPlc***

Indica si el hilo para las variables del PLC está trabajando.

```csharp
public bool IsWorkingThreadVariablesPlc
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_PlcConectado"></a> PlcConectado***

Indica si el PLC está conectado.

```csharp
public bool PlcConectado
```

**Field Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Properties**

***<a id="Zonas_ZonaTransfer_AnomaliaSalida"></a> AnomaliaSalida***

Indica si hay una anomalía de salida.

```csharp
public bool AnomaliaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_ContadorCiclos"></a> ContadorCiclos***

Contador de ciclos.

```csharp
public int ContadorCiclos { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaTransfer_ContenidoArchivoTag"></a> ContenidoArchivoTag***

Almacena el contenido del archivo de transferencia.

```csharp
public Dictionary<string, string> ContenidoArchivoTag { get; set; }
```

**Property Value**

 [Dictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

***<a id="Zonas_ZonaTransfer_ExisteRegistroAnterior"></a> ExisteRegistroAnterior***

Indica si existe un registro anterior.

```csharp
public bool ExisteRegistroAnterior { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_HayArchivoTag"></a> HayArchivoTag***

Indica si hay un archivo de transferencia disponible.

```csharp
public bool HayArchivoTag { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_HayPaletEnFinal"></a> HayPaletEnFinal***

Indica si hay un palet en la posición final.

```csharp
public bool HayPaletEnFinal { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**<a id="Zonas_ZonaTransfer_IdZona"></a> IdZona**

Identificador de la zona.

```csharp
public int IdZona { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="Zonas_ZonaTransfer_PesajeCompletado"></a> PesajeCompletado***

Indica si el pesaje se ha completado.

```csharp
public bool PesajeCompletado { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_PresenciaSalida"></a> PresenciaSalida***

Indica la presencia de salida.

```csharp
public bool PresenciaSalida { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_TransferActivo"></a> TransferActivo***

Indica si el proceso de transferencia está activo.

```csharp
public bool TransferActivo { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

***<a id="Zonas_ZonaTransfer_TransponderEnviado"></a> TransponderEnviado***

Indica si el transpondedor ha sido enviado.

```csharp
public bool TransponderEnviado { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

***<a id="Zonas_ZonaTransfer_AsociarPartesZona_SQLHandler_ParteTrabajo_SQLHandler_ParteTrabajo_"></a> AsociarPartesZona\(ParteTrabajo, ParteTrabajo\)***

Asocia las partes de trabajo a la zona.

```csharp
public void AsociarPartesZona(ParteTrabajo ParteLlenado, ParteTrabajo ParteVaciado)
```

**Parameters**

`ParteLlenado` ParteTrabajo

El parte de trabajo del llenado.

`ParteVaciado` ParteTrabajo

El parte de trabajo del vaciado.

***<a id="Zonas_ZonaTransfer_AsociarPlc_PLCs_PLCLegacy_"></a> AsociarPlc\(PLCLegacy\)***

Función que asocia el Plc a la zona e inicia el modo buffer.

```csharp
public void AsociarPlc(PLCLegacy PlcAsociado)
```

**Parameters**

`PlcAsociado` PLCLegacy

***<a id="Zonas_ZonaTransfer_CargarConfiguracionZona_System_Int32_SQLHandler_ConectorSQL_"></a> CargarConfiguracionZona\(int, ConectorSQL\)***

Carga la configuración de la zona.

```csharp
public void CargarConfiguracionZona(int IdZona, ConectorSQL dbconn)
```

**Parameters**

`IdZona` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El identificador de la zona.

`dbconn` ConectorSQL

La conexión a la base de datos.

***<a id="Zonas_ZonaTransfer_ConectarAntena"></a> ConectarAntena\(\)***

Conecta la antena.

```csharp
public void ConectarAntena()
```

***<a id="Zonas_ZonaTransfer_ConectarBascula"></a> ConectarBascula\(\)***

Conecta la báscula.

```csharp
public void ConectarBascula()
```

***<a id="Zonas_ZonaTransfer_DesconectarBascula"></a> DesconectarBascula\(\)***

Desconecta la báscula.

```csharp
public void DesconectarBascula()
```

***<a id="Zonas_ZonaTransfer_EsperarTagValido"></a> EsperarTagValido\(\)***

Espera a que se reconozca un transpondedor válido.

```csharp
public Task EsperarTagValido()
```

**Returns**

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Una tarea que se completa cuando se reconoce un transpondedor válido.

***<a id="Zonas_ZonaTransfer_HandleTransponderReconocido_System_Object_System_Collections_Generic_HashSet_System_String__"></a> HandleTransponderReconocido\(object, HashSet<string\>\)***

Maneja el reconocimiento del transpondedor.

```csharp
public void HandleTransponderReconocido(object sender, HashSet<string> Transponders)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el evento.

`Transponders` [HashSet](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

El conjunto de transpondedores reconocidos.

***<a id="Zonas_ZonaTransfer_IniciarHilosPlc"></a> IniciarHilosPlc\(\)***

Inicia los hilos del PLC.

```csharp
public void IniciarHilosPlc()
```

***<a id="Zonas_ZonaTransfer_LeerPesoBascula_System_Object_System_Int32_"></a> LeerPesoBascula\(object, int\)***

Lee el peso de la báscula.

```csharp
public void LeerPesoBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso leído.

***<a id="Zonas_ZonaTransfer_LeerPesoEstableBascula_System_Object_System_Int32_"></a> LeerPesoEstableBascula\(object, int\)***

Lee el peso estable de la báscula.

```csharp
public void LeerPesoEstableBascula(object sender, int Peso)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el evento.

`Peso` [int](https://learn.microsoft.com/dotnet/api/system.int32)

El peso leído.

***<a id="Zonas_ZonaTransfer_ProcesarVariablePlc_PLCs_EstructurasPLC_DatosPLC_"></a> ProcesarVariablePlc\(DatosPLC\)***

Procesa la variable del PLC.

```csharp
public void ProcesarVariablePlc(EstructurasPLC.DatosPLC Data)
```
**Parameters**

`Data` EstructurasPLC.DatosPLC

Los datos del PLC.

***<a id="Zonas_ZonaTransfer_StartHiloBascula"></a> StartHiloBascula\(\)***

Inicia el hilo de la báscula.

```csharp
public void StartHiloBascula()
```

***<a id="Zonas_ZonaTransfer_StartZona"></a> StartZona\(\)***

Método que inicia la zona y sus componentes si está activa.

```csharp
public void StartZona()
```