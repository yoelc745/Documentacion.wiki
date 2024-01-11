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

## Methods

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
