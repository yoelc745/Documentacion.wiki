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

<details>

<summary> Inherited Members </summary>

[Application.Run\(\)](https://learn.microsoft.com/dotnet/api/system.windows.application.run\#system\-windows\-application\-run), 
[Application.Run\(Window\)](https://learn.microsoft.com/dotnet/api/system.windows.application.run\#system\-windows\-application\-run\(system\-windows\-window\)), 
[Application.Shutdown\(\)](https://learn.microsoft.com/dotnet/api/system.windows.application.shutdown\#system\-windows\-application\-shutdown), 
[Application.Shutdown\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.application.shutdown\#system\-windows\-application\-shutdown\(system\-int32\)), 
[Application.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.application.findresource), 
[Application.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.application.tryfindresource), 
[Application.LoadComponent\(object, Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.loadcomponent\#system\-windows\-application\-loadcomponent\(system\-object\-system\-uri\)), 
[Application.LoadComponent\(Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.loadcomponent\#system\-windows\-application\-loadcomponent\(system\-uri\)), 
[Application.GetResourceStream\(Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.getresourcestream), 
[Application.GetContentStream\(Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.getcontentstream), 
[Application.GetRemoteStream\(Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.getremotestream), 
[Application.GetCookie\(Uri\)](https://learn.microsoft.com/dotnet/api/system.windows.application.getcookie), 
[Application.SetCookie\(Uri, string\)](https://learn.microsoft.com/dotnet/api/system.windows.application.setcookie), 
[Application.OnStartup\(StartupEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onstartup), 
[Application.OnExit\(ExitEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onexit), 
[Application.OnActivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onactivated), 
[Application.OnDeactivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.ondeactivated), 
[Application.OnSessionEnding\(SessionEndingCancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onsessionending), 
[Application.OnNavigating\(NavigatingCancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onnavigating), 
[Application.OnNavigated\(NavigationEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onnavigated), 
[Application.OnNavigationProgress\(NavigationProgressEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onnavigationprogress), 
[Application.OnNavigationFailed\(NavigationFailedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onnavigationfailed), 
[Application.OnLoadCompleted\(NavigationEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onloadcompleted), 
[Application.OnNavigationStopped\(NavigationEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onnavigationstopped), 
[Application.OnFragmentNavigation\(FragmentNavigationEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.application.onfragmentnavigation), 
[Application.Current](https://learn.microsoft.com/dotnet/api/system.windows.application.current), 
[Application.Windows](https://learn.microsoft.com/dotnet/api/system.windows.application.windows), 
[Application.MainWindow](https://learn.microsoft.com/dotnet/api/system.windows.application.mainwindow), 
[Application.ShutdownMode](https://learn.microsoft.com/dotnet/api/system.windows.application.shutdownmode), 
[Application.Resources](https://learn.microsoft.com/dotnet/api/system.windows.application.resources), 
[Application.StartupUri](https://learn.microsoft.com/dotnet/api/system.windows.application.startupuri), 
[Application.Properties](https://learn.microsoft.com/dotnet/api/system.windows.application.properties), 
[Application.ResourceAssembly](https://learn.microsoft.com/dotnet/api/system.windows.application.resourceassembly), 
[Application.Startup](https://learn.microsoft.com/dotnet/api/system.windows.application.startup), 
[Application.Exit](https://learn.microsoft.com/dotnet/api/system.windows.application.exit), 
[Application.Activated](https://learn.microsoft.com/dotnet/api/system.windows.application.activated), 
[Application.Deactivated](https://learn.microsoft.com/dotnet/api/system.windows.application.deactivated), 
[Application.SessionEnding](https://learn.microsoft.com/dotnet/api/system.windows.application.sessionending), 
[Application.DispatcherUnhandledException](https://learn.microsoft.com/dotnet/api/system.windows.application.dispatcherunhandledexception), 
[Application.Navigating](https://learn.microsoft.com/dotnet/api/system.windows.application.navigating), 
[Application.Navigated](https://learn.microsoft.com/dotnet/api/system.windows.application.navigated), 
[Application.NavigationProgress](https://learn.microsoft.com/dotnet/api/system.windows.application.navigationprogress), 
[Application.NavigationFailed](https://learn.microsoft.com/dotnet/api/system.windows.application.navigationfailed), 
[Application.LoadCompleted](https://learn.microsoft.com/dotnet/api/system.windows.application.loadcompleted), 
[Application.NavigationStopped](https://learn.microsoft.com/dotnet/api/system.windows.application.navigationstopped), 
[Application.FragmentNavigation](https://learn.microsoft.com/dotnet/api/system.windows.application.fragmentnavigation), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

<details>

<summary> Inherited Members </summary>

[Window.TaskbarItemInfoProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfoproperty), 
[Window.DpiChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichangedevent), 
[Window.AllowsTransparencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparencyproperty), 
[Window.TitleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.titleproperty), 
[Window.IconProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.iconproperty), 
[Window.SizeToContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontentproperty), 
[Window.TopProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topproperty), 
[Window.LeftProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.leftproperty), 
[Window.ShowInTaskbarProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbarproperty), 
[Window.IsActiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.isactiveproperty), 
[Window.WindowStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyleproperty), 
[Window.WindowStateProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstateproperty), 
[Window.ResizeModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemodeproperty), 
[Window.TopmostProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topmostproperty), 
[Window.ShowActivatedProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivatedproperty), 
[Window.Show\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.show), 
[Window.Hide\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.hide), 
[Window.Close\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.close), 
[Window.DragMove\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.dragmove), 
[Window.ShowDialog\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.showdialog), 
[Window.Activate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.activate), 
[Window.GetWindow\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.getwindow), 
[Window.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncreateautomationpeer), 
[Window.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondpichanged), 
[Window.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualparentchanged), 
[Window.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.measureoverride), 
[Window.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.arrangeoverride), 
[Window.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentchanged), 
[Window.OnSourceInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onsourceinitialized), 
[Window.OnActivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onactivated), 
[Window.OnDeactivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondeactivated), 
[Window.OnStateChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onstatechanged), 
[Window.OnLocationChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onlocationchanged), 
[Window.OnClosing\(CancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosing), 
[Window.OnClosed\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosed), 
[Window.OnContentRendered\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentrendered), 
[Window.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualchildrenchanged), 
[Window.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onmanipulationboundaryfeedback), 
[Window.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.window.logicalchildren), 
[Window.TaskbarItemInfo](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfo), 
[Window.AllowsTransparency](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparency), 
[Window.Title](https://learn.microsoft.com/dotnet/api/system.windows.window.title), 
[Window.Icon](https://learn.microsoft.com/dotnet/api/system.windows.window.icon), 
[Window.SizeToContent](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontent), 
[Window.Top](https://learn.microsoft.com/dotnet/api/system.windows.window.top), 
[Window.Left](https://learn.microsoft.com/dotnet/api/system.windows.window.left), 
[Window.RestoreBounds](https://learn.microsoft.com/dotnet/api/system.windows.window.restorebounds), 
[Window.WindowStartupLocation](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstartuplocation), 
[Window.ShowInTaskbar](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbar), 
[Window.IsActive](https://learn.microsoft.com/dotnet/api/system.windows.window.isactive), 
[Window.Owner](https://learn.microsoft.com/dotnet/api/system.windows.window.owner), 
[Window.OwnedWindows](https://learn.microsoft.com/dotnet/api/system.windows.window.ownedwindows), 
[Window.DialogResult](https://learn.microsoft.com/dotnet/api/system.windows.window.dialogresult), 
[Window.WindowStyle](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyle), 
[Window.WindowState](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstate), 
[Window.ResizeMode](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemode), 
[Window.Topmost](https://learn.microsoft.com/dotnet/api/system.windows.window.topmost), 
[Window.ShowActivated](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivated), 
[Window.SourceInitialized](https://learn.microsoft.com/dotnet/api/system.windows.window.sourceinitialized), 
[Window.DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichanged), 
[Window.Activated](https://learn.microsoft.com/dotnet/api/system.windows.window.activated), 
[Window.Deactivated](https://learn.microsoft.com/dotnet/api/system.windows.window.deactivated), 
[Window.StateChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.statechanged), 
[Window.LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.locationchanged), 
[Window.Closing](https://learn.microsoft.com/dotnet/api/system.windows.window.closing), 
[Window.Closed](https://learn.microsoft.com/dotnet/api/system.windows.window.closed), 
[Window.ContentRendered](https://learn.microsoft.com/dotnet/api/system.windows.window.contentrendered), 
[ContentControl.ContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentproperty), 
[ContentControl.HasContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontentproperty), 
[ContentControl.ContentTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateproperty), 
[ContentControl.ContentTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselectorproperty), 
[ContentControl.ContentStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformatproperty), 
[ContentControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addchild), 
[ContentControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addtext), 
[ContentControl.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentchanged), 
[ContentControl.OnContentTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplatechanged), 
[ContentControl.OnContentTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplateselectorchanged), 
[ContentControl.OnContentStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentstringformatchanged), 
[ContentControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.logicalchildren), 
[ContentControl.Content](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.content), 
[ContentControl.HasContent](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontent), 
[ContentControl.ContentTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplate), 
[ContentControl.ContentTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselector), 
[ContentControl.ContentStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformat), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

<details>

<summary> Inherited Members </summary>

[Window.TaskbarItemInfoProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfoproperty), 
[Window.DpiChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichangedevent), 
[Window.AllowsTransparencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparencyproperty), 
[Window.TitleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.titleproperty), 
[Window.IconProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.iconproperty), 
[Window.SizeToContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontentproperty), 
[Window.TopProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topproperty), 
[Window.LeftProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.leftproperty), 
[Window.ShowInTaskbarProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbarproperty), 
[Window.IsActiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.isactiveproperty), 
[Window.WindowStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyleproperty), 
[Window.WindowStateProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstateproperty), 
[Window.ResizeModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemodeproperty), 
[Window.TopmostProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topmostproperty), 
[Window.ShowActivatedProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivatedproperty), 
[Window.Show\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.show), 
[Window.Hide\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.hide), 
[Window.Close\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.close), 
[Window.DragMove\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.dragmove), 
[Window.ShowDialog\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.showdialog), 
[Window.Activate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.activate), 
[Window.GetWindow\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.getwindow), 
[Window.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncreateautomationpeer), 
[Window.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondpichanged), 
[Window.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualparentchanged), 
[Window.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.measureoverride), 
[Window.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.arrangeoverride), 
[Window.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentchanged), 
[Window.OnSourceInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onsourceinitialized), 
[Window.OnActivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onactivated), 
[Window.OnDeactivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondeactivated), 
[Window.OnStateChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onstatechanged), 
[Window.OnLocationChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onlocationchanged), 
[Window.OnClosing\(CancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosing), 
[Window.OnClosed\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosed), 
[Window.OnContentRendered\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentrendered), 
[Window.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualchildrenchanged), 
[Window.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onmanipulationboundaryfeedback), 
[Window.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.window.logicalchildren), 
[Window.TaskbarItemInfo](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfo), 
[Window.AllowsTransparency](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparency), 
[Window.Title](https://learn.microsoft.com/dotnet/api/system.windows.window.title), 
[Window.Icon](https://learn.microsoft.com/dotnet/api/system.windows.window.icon), 
[Window.SizeToContent](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontent), 
[Window.Top](https://learn.microsoft.com/dotnet/api/system.windows.window.top), 
[Window.Left](https://learn.microsoft.com/dotnet/api/system.windows.window.left), 
[Window.RestoreBounds](https://learn.microsoft.com/dotnet/api/system.windows.window.restorebounds), 
[Window.WindowStartupLocation](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstartuplocation), 
[Window.ShowInTaskbar](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbar), 
[Window.IsActive](https://learn.microsoft.com/dotnet/api/system.windows.window.isactive), 
[Window.Owner](https://learn.microsoft.com/dotnet/api/system.windows.window.owner), 
[Window.OwnedWindows](https://learn.microsoft.com/dotnet/api/system.windows.window.ownedwindows), 
[Window.DialogResult](https://learn.microsoft.com/dotnet/api/system.windows.window.dialogresult), 
[Window.WindowStyle](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyle), 
[Window.WindowState](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstate), 
[Window.ResizeMode](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemode), 
[Window.Topmost](https://learn.microsoft.com/dotnet/api/system.windows.window.topmost), 
[Window.ShowActivated](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivated), 
[Window.SourceInitialized](https://learn.microsoft.com/dotnet/api/system.windows.window.sourceinitialized), 
[Window.DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichanged), 
[Window.Activated](https://learn.microsoft.com/dotnet/api/system.windows.window.activated), 
[Window.Deactivated](https://learn.microsoft.com/dotnet/api/system.windows.window.deactivated), 
[Window.StateChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.statechanged), 
[Window.LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.locationchanged), 
[Window.Closing](https://learn.microsoft.com/dotnet/api/system.windows.window.closing), 
[Window.Closed](https://learn.microsoft.com/dotnet/api/system.windows.window.closed), 
[Window.ContentRendered](https://learn.microsoft.com/dotnet/api/system.windows.window.contentrendered), 
[ContentControl.ContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentproperty), 
[ContentControl.HasContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontentproperty), 
[ContentControl.ContentTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateproperty), 
[ContentControl.ContentTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselectorproperty), 
[ContentControl.ContentStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformatproperty), 
[ContentControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addchild), 
[ContentControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addtext), 
[ContentControl.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentchanged), 
[ContentControl.OnContentTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplatechanged), 
[ContentControl.OnContentTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplateselectorchanged), 
[ContentControl.OnContentStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentstringformatchanged), 
[ContentControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.logicalchildren), 
[ContentControl.Content](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.content), 
[ContentControl.HasContent](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontent), 
[ContentControl.ContentTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplate), 
[ContentControl.ContentTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselector), 
[ContentControl.ContentStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformat), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

<details>

<summary> Inherited Members </summary>

[UserControl.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.usercontrol.oncreateautomationpeer), 
[ContentControl.ContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentproperty), 
[ContentControl.HasContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontentproperty), 
[ContentControl.ContentTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateproperty), 
[ContentControl.ContentTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselectorproperty), 
[ContentControl.ContentStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformatproperty), 
[ContentControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addchild), 
[ContentControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addtext), 
[ContentControl.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentchanged), 
[ContentControl.OnContentTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplatechanged), 
[ContentControl.OnContentTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplateselectorchanged), 
[ContentControl.OnContentStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentstringformatchanged), 
[ContentControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.logicalchildren), 
[ContentControl.Content](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.content), 
[ContentControl.HasContent](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontent), 
[ContentControl.ContentTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplate), 
[ContentControl.ContentTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselector), 
[ContentControl.ContentStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformat), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

<details>

<summary> Inherited Members </summary>

[Window.TaskbarItemInfoProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfoproperty), 
[Window.DpiChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichangedevent), 
[Window.AllowsTransparencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparencyproperty), 
[Window.TitleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.titleproperty), 
[Window.IconProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.iconproperty), 
[Window.SizeToContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontentproperty), 
[Window.TopProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topproperty), 
[Window.LeftProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.leftproperty), 
[Window.ShowInTaskbarProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbarproperty), 
[Window.IsActiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.isactiveproperty), 
[Window.WindowStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyleproperty), 
[Window.WindowStateProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstateproperty), 
[Window.ResizeModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemodeproperty), 
[Window.TopmostProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topmostproperty), 
[Window.ShowActivatedProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivatedproperty), 
[Window.Show\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.show), 
[Window.Hide\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.hide), 
[Window.Close\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.close), 
[Window.DragMove\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.dragmove), 
[Window.ShowDialog\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.showdialog), 
[Window.Activate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.activate), 
[Window.GetWindow\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.getwindow), 
[Window.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncreateautomationpeer), 
[Window.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondpichanged), 
[Window.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualparentchanged), 
[Window.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.measureoverride), 
[Window.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.arrangeoverride), 
[Window.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentchanged), 
[Window.OnSourceInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onsourceinitialized), 
[Window.OnActivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onactivated), 
[Window.OnDeactivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondeactivated), 
[Window.OnStateChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onstatechanged), 
[Window.OnLocationChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onlocationchanged), 
[Window.OnClosing\(CancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosing), 
[Window.OnClosed\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosed), 
[Window.OnContentRendered\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentrendered), 
[Window.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualchildrenchanged), 
[Window.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onmanipulationboundaryfeedback), 
[Window.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.window.logicalchildren), 
[Window.TaskbarItemInfo](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfo), 
[Window.AllowsTransparency](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparency), 
[Window.Title](https://learn.microsoft.com/dotnet/api/system.windows.window.title), 
[Window.Icon](https://learn.microsoft.com/dotnet/api/system.windows.window.icon), 
[Window.SizeToContent](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontent), 
[Window.Top](https://learn.microsoft.com/dotnet/api/system.windows.window.top), 
[Window.Left](https://learn.microsoft.com/dotnet/api/system.windows.window.left), 
[Window.RestoreBounds](https://learn.microsoft.com/dotnet/api/system.windows.window.restorebounds), 
[Window.WindowStartupLocation](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstartuplocation), 
[Window.ShowInTaskbar](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbar), 
[Window.IsActive](https://learn.microsoft.com/dotnet/api/system.windows.window.isactive), 
[Window.Owner](https://learn.microsoft.com/dotnet/api/system.windows.window.owner), 
[Window.OwnedWindows](https://learn.microsoft.com/dotnet/api/system.windows.window.ownedwindows), 
[Window.DialogResult](https://learn.microsoft.com/dotnet/api/system.windows.window.dialogresult), 
[Window.WindowStyle](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyle), 
[Window.WindowState](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstate), 
[Window.ResizeMode](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemode), 
[Window.Topmost](https://learn.microsoft.com/dotnet/api/system.windows.window.topmost), 
[Window.ShowActivated](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivated), 
[Window.SourceInitialized](https://learn.microsoft.com/dotnet/api/system.windows.window.sourceinitialized), 
[Window.DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichanged), 
[Window.Activated](https://learn.microsoft.com/dotnet/api/system.windows.window.activated), 
[Window.Deactivated](https://learn.microsoft.com/dotnet/api/system.windows.window.deactivated), 
[Window.StateChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.statechanged), 
[Window.LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.locationchanged), 
[Window.Closing](https://learn.microsoft.com/dotnet/api/system.windows.window.closing), 
[Window.Closed](https://learn.microsoft.com/dotnet/api/system.windows.window.closed), 
[Window.ContentRendered](https://learn.microsoft.com/dotnet/api/system.windows.window.contentrendered), 
[ContentControl.ContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentproperty), 
[ContentControl.HasContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontentproperty), 
[ContentControl.ContentTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateproperty), 
[ContentControl.ContentTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselectorproperty), 
[ContentControl.ContentStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformatproperty), 
[ContentControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addchild), 
[ContentControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addtext), 
[ContentControl.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentchanged), 
[ContentControl.OnContentTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplatechanged), 
[ContentControl.OnContentTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplateselectorchanged), 
[ContentControl.OnContentStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentstringformatchanged), 
[ContentControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.logicalchildren), 
[ContentControl.Content](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.content), 
[ContentControl.HasContent](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontent), 
[ContentControl.ContentTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplate), 
[ContentControl.ContentTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselector), 
[ContentControl.ContentStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformat), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

<details>

<summary> Inherited Members </summary>

[Window.TaskbarItemInfoProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfoproperty), 
[Window.DpiChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichangedevent), 
[Window.AllowsTransparencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparencyproperty), 
[Window.TitleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.titleproperty), 
[Window.IconProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.iconproperty), 
[Window.SizeToContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontentproperty), 
[Window.TopProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topproperty), 
[Window.LeftProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.leftproperty), 
[Window.ShowInTaskbarProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbarproperty), 
[Window.IsActiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.isactiveproperty), 
[Window.WindowStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyleproperty), 
[Window.WindowStateProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstateproperty), 
[Window.ResizeModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemodeproperty), 
[Window.TopmostProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.topmostproperty), 
[Window.ShowActivatedProperty](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivatedproperty), 
[Window.Show\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.show), 
[Window.Hide\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.hide), 
[Window.Close\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.close), 
[Window.DragMove\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.dragmove), 
[Window.ShowDialog\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.showdialog), 
[Window.Activate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.activate), 
[Window.GetWindow\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.getwindow), 
[Window.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncreateautomationpeer), 
[Window.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondpichanged), 
[Window.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualparentchanged), 
[Window.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.measureoverride), 
[Window.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.window.arrangeoverride), 
[Window.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentchanged), 
[Window.OnSourceInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onsourceinitialized), 
[Window.OnActivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onactivated), 
[Window.OnDeactivated\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.ondeactivated), 
[Window.OnStateChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onstatechanged), 
[Window.OnLocationChanged\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onlocationchanged), 
[Window.OnClosing\(CancelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosing), 
[Window.OnClosed\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onclosed), 
[Window.OnContentRendered\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.oncontentrendered), 
[Window.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onvisualchildrenchanged), 
[Window.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.window.onmanipulationboundaryfeedback), 
[Window.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.window.logicalchildren), 
[Window.TaskbarItemInfo](https://learn.microsoft.com/dotnet/api/system.windows.window.taskbariteminfo), 
[Window.AllowsTransparency](https://learn.microsoft.com/dotnet/api/system.windows.window.allowstransparency), 
[Window.Title](https://learn.microsoft.com/dotnet/api/system.windows.window.title), 
[Window.Icon](https://learn.microsoft.com/dotnet/api/system.windows.window.icon), 
[Window.SizeToContent](https://learn.microsoft.com/dotnet/api/system.windows.window.sizetocontent), 
[Window.Top](https://learn.microsoft.com/dotnet/api/system.windows.window.top), 
[Window.Left](https://learn.microsoft.com/dotnet/api/system.windows.window.left), 
[Window.RestoreBounds](https://learn.microsoft.com/dotnet/api/system.windows.window.restorebounds), 
[Window.WindowStartupLocation](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstartuplocation), 
[Window.ShowInTaskbar](https://learn.microsoft.com/dotnet/api/system.windows.window.showintaskbar), 
[Window.IsActive](https://learn.microsoft.com/dotnet/api/system.windows.window.isactive), 
[Window.Owner](https://learn.microsoft.com/dotnet/api/system.windows.window.owner), 
[Window.OwnedWindows](https://learn.microsoft.com/dotnet/api/system.windows.window.ownedwindows), 
[Window.DialogResult](https://learn.microsoft.com/dotnet/api/system.windows.window.dialogresult), 
[Window.WindowStyle](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstyle), 
[Window.WindowState](https://learn.microsoft.com/dotnet/api/system.windows.window.windowstate), 
[Window.ResizeMode](https://learn.microsoft.com/dotnet/api/system.windows.window.resizemode), 
[Window.Topmost](https://learn.microsoft.com/dotnet/api/system.windows.window.topmost), 
[Window.ShowActivated](https://learn.microsoft.com/dotnet/api/system.windows.window.showactivated), 
[Window.SourceInitialized](https://learn.microsoft.com/dotnet/api/system.windows.window.sourceinitialized), 
[Window.DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.dpichanged), 
[Window.Activated](https://learn.microsoft.com/dotnet/api/system.windows.window.activated), 
[Window.Deactivated](https://learn.microsoft.com/dotnet/api/system.windows.window.deactivated), 
[Window.StateChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.statechanged), 
[Window.LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.window.locationchanged), 
[Window.Closing](https://learn.microsoft.com/dotnet/api/system.windows.window.closing), 
[Window.Closed](https://learn.microsoft.com/dotnet/api/system.windows.window.closed), 
[Window.ContentRendered](https://learn.microsoft.com/dotnet/api/system.windows.window.contentrendered), 
[ContentControl.ContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentproperty), 
[ContentControl.HasContentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontentproperty), 
[ContentControl.ContentTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateproperty), 
[ContentControl.ContentTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselectorproperty), 
[ContentControl.ContentStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformatproperty), 
[ContentControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addchild), 
[ContentControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.addtext), 
[ContentControl.OnContentChanged\(object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentchanged), 
[ContentControl.OnContentTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplatechanged), 
[ContentControl.OnContentTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontenttemplateselectorchanged), 
[ContentControl.OnContentStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.oncontentstringformatchanged), 
[ContentControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.logicalchildren), 
[ContentControl.Content](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.content), 
[ContentControl.HasContent](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.hascontent), 
[ContentControl.ContentTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplate), 
[ContentControl.ContentTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contenttemplateselector), 
[ContentControl.ContentStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.contentcontrol.contentstringformat), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)
</details>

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

## Methods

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

## Properties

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

## Properties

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

***<a id="HavanaApp_TestDataset_IdentificacionesRow_Peso"></a> Peso***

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

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EventArgs](https://learn.microsoft.com/dotnet/api/system.eventargs) ← 
[TestDataset.IdentificacionesRowChangeEvent](HavanaApp.TestDataset.IdentificacionesRowChangeEvent.md)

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

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MarshalByValueComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.marshalbyvaluecomponent) ← 
[DataSet](https://learn.microsoft.com/dotnet/api/system.data.dataset) ← 
[TestDataset](HavanaApp.TestDataset.md)

**Implements**

[IComponent](https://learn.microsoft.com/dotnet/api/system.componentmodel.icomponent), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable), 
[IServiceProvider](https://learn.microsoft.com/dotnet/api/system.iserviceprovider), 
[IListSource](https://learn.microsoft.com/dotnet/api/system.componentmodel.ilistsource), 
[IXmlSerializable](https://learn.microsoft.com/dotnet/api/system.xml.serialization.ixmlserializable), 
[ISupportInitializeNotification](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitializenotification), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable)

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
[Trabajo](HavanaApp.Trabajo.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaApp_Trabajo__ctor"></a> Trabajo\(\)***

Constructor de la clase Trabajo que inicializa la ventana, configura variables y renderiza zonas.

```csharp
public Trabajo()
```

**Remarks**

Realiza la inicialización de componentes, configuración de variables, conexión a la base de datos,
establece el tamaño de la ventana y configura las zonas.

## Fields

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
[Trazabilidad](HavanaApp.Trazabilidad.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaApp_Trazabilidad__ctor"></a> Trazabilidad\(\)***

Constructor de la ventana de trazabilidad, inicializa componentes y establece el manejador de eventos del teclado virtual.

```csharp
public Trazabilidad()
```
