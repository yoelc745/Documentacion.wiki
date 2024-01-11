# <a id="HavanaTablet"></a> Namespace HavanaTablet

**Classes**

 [App](HavanaTablet.App.md)

Clase de aplicación principal que gestiona la lógica global de la aplicación.

 [Configuracion](HavanaTablet.Configuracion.md)

Clase que representa una configuración concreta.
Implementa la interfaz INotifyPropertyChanged para notificar cambios en las propiedades.

 [ConfiguracionSQL](HavanaTablet.ConfiguracionSQL.md)

Clase que contiene la configuración para la conexión a una base de datos SQL.

 [LoginWindow](HavanaTablet.LoginWindow.md)

Ventana de inicio de sesión.

 [MainWindow](HavanaTablet.MainWindow.md)

Clase principal de la ventana principal de la aplicación.

 [MigrarRegistros](HavanaTablet.MigrarRegistros.md)

Lógica de interacción para MigrarRegistros.xaml

 [ReadWriteTag](HavanaTablet.ReadWriteTag.md)

Lógica de interacción para ReadWriteTag.xaml

 [RegrabarTag](HavanaTablet.RegrabarTag.md)

Lógica de interacción para RegrabarTag.xaml

**Delegates**

 [MigrarRegistros.FormManualSubmit](HavanaTablet.MigrarRegistros.FormManualSubmit.md)

Delegado que define el evento de enviar el formulario de escritura manual de datos en un tag.

 [MigrarRegistros.FormSubmit](HavanaTablet.MigrarRegistros.FormSubmit.md)

Delegado que define el evento de enviar el formulario de migración de datos.




## <a id="HavanaTablet_Configuracion"></a> Class Configuracion

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Clase que representa una configuración concreta.
Implementa la interfaz INotifyPropertyChanged para notificar cambios en las propiedades.

```csharp
public class Configuracion : INotifyPropertyChanged
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Configuracion](HavanaTablet.Configuracion.md)

**Implements**

[INotifyPropertyChanged](https://learn.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged)


**Properties**

***<a id="HavanaTablet_Configuracion_Descripcion"></a> Descripcion***

Descripción de la configuración.

```csharp
public string Descripcion { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_Configuracion_Id"></a> Id***

Identificador de la configuración.

```csharp
public int Id { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="HavanaTablet_Configuracion_Nombre"></a> Nombre***

Nombre de la configuración.

```csharp
public string Nombre { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_Configuracion_Valor"></a> Valor***

Valor asociado a la configuración.

```csharp
public string Valor { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="HavanaTablet_Configuracion_NotifyPropertyChanged_System_String_"></a> NotifyPropertyChanged\(string\)***

Método para notificar cambios en una propiedad.

```csharp
public void NotifyPropertyChanged(string propertyName)
```

**Parameters**

`propertyName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Nombre de la propiedad que ha cambiado.

***<a id="HavanaTablet_Configuracion_PropertyChanged"></a> PropertyChanged***

Evento que se dispara cuando una propiedad cambia su valor.

```csharp
public event PropertyChangedEventHandler PropertyChanged
```

**Event Type**

 [PropertyChangedEventHandler](https://learn.microsoft.com/dotnet/api/system.componentmodel.propertychangedeventhandler)



## <a id="HavanaTablet_ConfiguracionSQL"></a> Class ConfiguracionSQL

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Clase que contiene la configuración para la conexión a una base de datos SQL.

```csharp
public class ConfiguracionSQL
```

**Inheritance**

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ConfiguracionSQL](HavanaTablet.ConfiguracionSQL.md)


**Properties**

***<a id="HavanaTablet_ConfiguracionSQL_Database"></a> Database***

Nombre de la base de datos a la que se va a conectar.

```csharp
public string Database { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_ConfiguracionSQL_Host"></a> Host***

Dirección IP o nombre de host del servidor SQL.

```csharp
public string Host { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_ConfiguracionSQL_Instance"></a> Instance***

Nombre de la instancia del servidor SQL.

```csharp
public string Instance { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_ConfiguracionSQL_Password"></a> Password***

Contraseña para la conexión a la base de datos.

```csharp
public string Password { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="HavanaTablet_ConfiguracionSQL_Port"></a> Port***

Puerto para la conexión al servidor SQL.

```csharp
public int Port { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="HavanaTablet_ConfiguracionSQL_Username"></a> Username***

Nombre de usuario para la conexión a la base de datos.

```csharp
public string Username { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="HavanaTablet_ConfiguracionSQL_GetDSN"></a> GetDSN\(\)***

Obtiene el DSN (Data Source Name) para la conexión a la base de datos.

```csharp
public string GetDSN()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

DSN para la conexión a la base de datos.



## <a id="HavanaTablet_LoginWindow"></a> Class LoginWindow

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Ventana de inicio de sesión.

```csharp
public class LoginWindow : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[LoginWindow](HavanaTablet.LoginWindow.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaTablet_LoginWindow__ctor"></a> LoginWindow\(\)***

Constructor de la clase LoginWindow.

```csharp
public LoginWindow()
```

**Methods**

**<a id="HavanaTablet_LoginWindow_GetPassword"></a> GetPassword\(\)

Obtiene la contraseña escrita en el formulario.

```csharp
public string GetPassword()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

La contraseña.

***<a id="HavanaTablet_LoginWindow_GetUsername"></a> GetUsername\(\)***

Obtiene el nombre de usuario escrito en el formulario.

```csharp
public string GetUsername()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El nombre de usuario.

***<a id="HavanaTablet_LoginWindow_ShowError_System_String_"></a> ShowError\(string\)***

Muestra el error en el formulario.

```csharp
public void ShowError(string str)
```

**Parameters**

`str` [string](https://learn.microsoft.com/dotnet/api/system.string)

Error a mostrar.



## <a id="HavanaTablet_MainWindow"></a> Class MainWindow

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Clase principal de la ventana principal de la aplicación.

```csharp
public class MainWindow : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[MainWindow](HavanaTablet.MainWindow.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaTablet_MainWindow__ctor_SQLHandler_Usuario_"></a> MainWindow\(Usuario\)***

Constructor de la clase MainWindow.

```csharp
public MainWindow(Usuario UsuarioActual)
```

**Parameters**

`UsuarioActual` Usuario

El usuario actual que accede a la ventana.

**Fields**

***<a id="HavanaTablet_MainWindow_AntenaRFID"></a> AntenaRFID***

Representa una instancia del lector RFID para operaciones de lectura y escritura.

```csharp
public LectorCOM AntenaRFID
```

**Field Value**

 LectorCOM

**Methods**

***<a id="HavanaTablet_MainWindow_CambiarPestaña_System_Object_HandyControl_Data_FunctionEventArgs_System_Object__"></a> CambiarPestaña\(object, FunctionEventArgs<object\>\)***

Cambia la pestaña de la interfaz según la opción seleccionada en el menú lateral.

```csharp
public void CambiarPestaña(object sender, HandyControl.Data.FunctionEventArgs<object> e)
```

**Parameters**

`sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el cambio de pestaña.

`e` HandyControl.Data.FunctionEventArgs<[object](https://learn.microsoft.com/dotnet/api/system.object)\>

Argumentos del evento que contienen información sobre la pestaña seleccionada.

***<a id="HavanaTablet_MainWindow_GetBluetoothDeviceAddressFromComPort_System_String_"></a> GetBluetoothDeviceAddressFromComPort\(string\)***

Obtiene la dirección del dispositivo Bluetooth asociado al puerto COM especificado.

```csharp
public string GetBluetoothDeviceAddressFromComPort(string comPort)
```

**Parameters**

`comPort` [string](https://learn.microsoft.com/dotnet/api/system.string)

El puerto COM del que se obtendrá la dirección del dispositivo Bluetooth.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

La dirección del dispositivo Bluetooth o null si no se encuentra.

***<a id="HavanaTablet_MainWindow_GetComPortOfDeviceWithName_System_String_"></a> GetComPortOfDeviceWithName\(string\)***

Obtiene el puerto COM del dispositivo Bluetooth con el nombre especificado.

```csharp
public string GetComPortOfDeviceWithName(string name)
```

**Parameters**

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

El nombre del dispositivo Bluetooth.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El puerto COM del dispositivo Bluetooth correspondiente al nombre dado.

***<a id="HavanaTablet_MainWindow_ShowGrid_System_String_"></a> ShowGrid\(string\)***

Método que muestra una cuadrícula específica en la interfaz de usuario.

```csharp
public void ShowGrid(string Grid)
```

**Parameters**

`Grid` [string](https://learn.microsoft.com/dotnet/api/system.string)

El nombre de la cuadrícula a mostrar.



## <a id="HavanaTablet_MigrarRegistros_FormManualSubmit"></a> Delegate MigrarRegistros.FormManualSubmit

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Delegado que define el evento de enviar el formulario de escritura manual de datos en un tag.

```csharp
public delegate void MigrarRegistros.FormManualSubmit(object source, TagData Datos)
```

**Parameters**

`source` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el evento.

`Datos` TagData

Los datos del tag a escribir.



## <a id="HavanaTablet_MigrarRegistros_FormSubmit"></a> Delegate MigrarRegistros.FormSubmit

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Delegado que define el evento de enviar el formulario de migración de datos.

```csharp
public delegate void MigrarRegistros.FormSubmit(object source, RegistroPesaje Datos)
```

**Parameters**

`source` [object](https://learn.microsoft.com/dotnet/api/system.object)

El objeto que desencadena el evento.

`Datos` RegistroPesaje

Los datos del registro de pesaje a migrar.



## <a id="HavanaTablet_MigrarRegistros"></a> Class MigrarRegistros

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Lógica de interacción para MigrarRegistros.xaml

```csharp
public class MigrarRegistros : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[MigrarRegistros](HavanaTablet.MigrarRegistros.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)


**Constructors**

***<a id="HavanaTablet_MigrarRegistros__ctor_System_Data_SqlClient_SqlConnection_"></a> MigrarRegistros\(SqlConnection\)***

Constructor de la clase MigrarRegistros.

```csharp
public MigrarRegistros(SqlConnection ConnectionDB)
```

**Parameters**

`ConnectionDB` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

La conexión a la base de datos SQL.

**Fields**

***<a id="HavanaTablet_MigrarRegistros_ConectorDB"></a> ConectorDB***

La conexión a la base de datos SQL.

```csharp
public SqlConnection ConectorDB
```

**Field Value//

 [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

***<a id="HavanaTablet_MigrarRegistros_DatosTag"></a> DatosTag***

Los datos del tag a escribir manualmente.

```csharp
public TagData DatosTag
```

**Field Value**

 TagData

**Properties**

***<a id="HavanaTablet_MigrarRegistros_Datos"></a> Datos***

Los datos del registro de pesaje seleccionado.

```csharp
public RegistroPesaje Datos { get; set; }
```

**Property Value**

 RegistroPesaje

**Methods**

***<a id="HavanaTablet_MigrarRegistros_GetDatosHistoricosFromDB_System_String_"></a> GetDatosHistoricosFromDB\(string\)***

Obtiene los datos históricos de un lote desde la base de datos SQL.

```csharp
public RegistroPesaje GetDatosHistoricosFromDB(string Lote)
```

**Parameters**

`Lote` [string](https://learn.microsoft.com/dotnet/api/system.string)

El número de lote a consultar.

**Returns**

 RegistroPesaje

Los datos del registro de pesaje asociado al lote.

***<a id="HavanaTablet_MigrarRegistros_GetHistoricoLotesFromDB"></a> GetHistoricoLotesFromDB\(\)***

Obtiene la lista de lotes históricos desde la base de datos SQL.

```csharp
public List<string> GetHistoricoLotesFromDB()
```

**Returns**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

La lista de lotes históricos.

***<a id="HavanaTablet_MigrarRegistros_RaiseFormSubmit_SQLHandler_RegistroPesaje_"></a> RaiseFormSubmit\(RegistroPesaje\)***

Invoca el evento de enviar el formulario de migración de datos.

```csharp
protected virtual void RaiseFormSubmit(RegistroPesaje Datos)
```

**Parameters**

`Datos` RegistroPesaje

Los datos del registro de pesaje a migrar.

***<a id="HavanaTablet_MigrarRegistros_SetComboBoxes"></a> SetComboBoxes\(\)***

Establece los elementos del combo box de lotes con la lista de lotes históricos.

```csharp
public void SetComboBoxes()
```

***<a id="HavanaTablet_MigrarRegistros_OnFormManualSubmit"></a> OnFormManualSubmit***

El evento que se produce cuando se envía el formulario de escritura manual de datos en un tag.

```csharp
public event MigrarRegistros.FormManualSubmit OnFormManualSubmit
```

**Event Type**

 [MigrarRegistros](HavanaTablet.MigrarRegistros.md).[FormManualSubmit](HavanaTablet.MigrarRegistros.FormManualSubmit.md)

***<a id="HavanaTablet_MigrarRegistros_OnFormSubmit"></a> OnFormSubmit***

El evento que se produce cuando se envía el formulario de migración de datos.

```csharp
public event MigrarRegistros.FormSubmit OnFormSubmit
```

**Event Type**

 [MigrarRegistros](HavanaTablet.MigrarRegistros.md).[FormSubmit](HavanaTablet.MigrarRegistros.FormSubmit.md)



## <a id="HavanaTablet_MigrarRegistros"></a> Class MigrarRegistros

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Lógica de interacción para MigrarRegistros.xaml

```csharp
public class MigrarRegistros : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[MigrarRegistros](HavanaTablet.MigrarRegistros.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaTablet_MigrarRegistros__ctor_System_Data_SqlClient_SqlConnection_"></a> MigrarRegistros\(SqlConnection\)***

Constructor de la clase MigrarRegistros.

```csharp
public MigrarRegistros(SqlConnection ConnectionDB)
```

**Parameters**

`ConnectionDB` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

La conexión a la base de datos SQL.

**Fields**

***a id="HavanaTablet_MigrarRegistros_ConectorDB"></a> ConectorDB***

La conexión a la base de datos SQL.

```csharp
public SqlConnection ConectorDB
```

**Field Value**

 [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

***<a id="HavanaTablet_MigrarRegistros_DatosTag"></a> DatosTag***

Los datos del tag a escribir manualmente.

```csharp
public TagData DatosTag
```

**Field Value**

 TagData

**Properties**

***<a id="HavanaTablet_MigrarRegistros_Datos"></a> Datos***

Los datos del registro de pesaje seleccionado.

```csharp
public RegistroPesaje Datos { get; set; }
```

**Property Value**

 RegistroPesaje

**Methods**

***<a id="HavanaTablet_MigrarRegistros_GetDatosHistoricosFromDB_System_String_"></a> GetDatosHistoricosFromDB\(string\)***

Obtiene los datos históricos de un lote desde la base de datos SQL.

```csharp
public RegistroPesaje GetDatosHistoricosFromDB(string Lote)
```

**Parameters**

`Lote` [string](https://learn.microsoft.com/dotnet/api/system.string)

El número de lote a consultar.

**Returns**

 RegistroPesaje

Los datos del registro de pesaje asociado al lote.

***<a id="HavanaTablet_MigrarRegistros_GetHistoricoLotesFromDB"></a> GetHistoricoLotesFromDB\(\)***

Obtiene la lista de lotes históricos desde la base de datos SQL.

```csharp
public List<string> GetHistoricoLotesFromDB()
```

**Returns**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

La lista de lotes históricos.

***<a id="HavanaTablet_MigrarRegistros_RaiseFormSubmit_SQLHandler_RegistroPesaje_"></a> RaiseFormSubmit\(RegistroPesaje\)***

Invoca el evento de enviar el formulario de migración de datos.

```csharp
protected virtual void RaiseFormSubmit(RegistroPesaje Datos)
```

**Parameters**

`Datos` RegistroPesaje

Los datos del registro de pesaje a migrar.

***<a id="HavanaTablet_MigrarRegistros_SetComboBoxes"></a> SetComboBoxes\(\)***

Establece los elementos del combo box de lotes con la lista de lotes históricos.

```csharp
public void SetComboBoxes()
```

***<a id="HavanaTablet_MigrarRegistros_OnFormManualSubmit"></a> OnFormManualSubmit***

El evento que se produce cuando se envía el formulario de escritura manual de datos en un tag.

```csharp
public event MigrarRegistros.FormManualSubmit OnFormManualSubmit
```

**Event Type**

 [MigrarRegistros](HavanaTablet.MigrarRegistros.md).[FormManualSubmit](HavanaTablet.MigrarRegistros.FormManualSubmit.md)

***<a id="HavanaTablet_MigrarRegistros_OnFormSubmit"></a> OnFormSubmit***

El evento que se produce cuando se envía el formulario de migración de datos.

```csharp
public event MigrarRegistros.FormSubmit OnFormSubmit
```

**Event Type**

 [MigrarRegistros](HavanaTablet.MigrarRegistros.md).[FormSubmit](HavanaTablet.MigrarRegistros.FormSubmit.md)



## <a id="HavanaTablet_RegrabarTag"></a> Class RegrabarTag

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Lógica de interacción para RegrabarTag.xaml

```csharp
public class RegrabarTag : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[RegrabarTag](HavanaTablet.RegrabarTag.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaTablet_RegrabarTag__ctor_System_Data_SqlClient_SqlConnection_LectorFEIG_LectorCOM_"></a> RegrabarTag\(SqlConnection, LectorCOM\)***

Constructor de la clase.

```csharp
public RegrabarTag(SqlConnection dbconn, LectorCOM LectorRFID)
```

**Parameters**

`dbconn` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

Conexión a la base de datos.

`LectorRFID` LectorCOM

Lector RFID.




## <a id="HavanaTablet_ReadWriteTag"></a> Class ReadWriteTag

Namespace: [HavanaTablet](HavanaTablet.md)  
Assembly: HavanaTablet.dll  

Lógica de interacción para ReadWriteTag.xaml

```csharp
public class ReadWriteTag : Window, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[ReadWriteTag](HavanaTablet.ReadWriteTag.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

**Constructors**

***<a id="HavanaTablet_ReadWriteTag__ctor_LectorFEIG_LectorCOM_"></a> ReadWriteTag\(LectorCOM\)***

El constructor de la clase, que inicializa los componentes de la interfaz gráfica y asigna el objeto LectorFEIG.LectorCOM al campo AntenaRFID.

```csharp
public ReadWriteTag(LectorCOM AntenaRFID)
```

**Parameters**

`AntenaRFID` LectorCOM

El objeto LectorFEIG.LectorCOM que se comunica con la antena RFID.

**Fields**

***<a id="HavanaTablet_ReadWriteTag_AntenaRFID"></a> AntenaRFID***

El objeto LectorFEIG.LectorCOM que se comunica con la antena RFID.

```csharp
public LectorCOM AntenaRFID
```

**Field Value**

 LectorCOM



# <a id="ModalesApp"></a> Namespace ModalesApp

**Classes**

 [DatosTransponder](ModalesApp.DatosTransponder.md)

Interfaz de usuario para gestionar los datos de transponder, incluyendo la migración de datos históricos y la inserción manual de datos.

 [HistorialBarrica](ModalesApp.HistorialBarrica.md)

Control de usuario que muestra el historial de una barrica.

 [SustitucionTag](ModalesApp.SustitucionTag.md)

UserControl para gestionar la sustitución de tags RFID.

**Delegates**

 [DatosTransponder.FormManualSubmit](ModalesApp.DatosTransponder.FormManualSubmit.md)

Delegado para el evento de envío manual de datos de transponder.

 [DatosTransponder.FormSubmit](ModalesApp.DatosTransponder.FormSubmit.md)

Delegado para el evento de envío de datos de histórico.


## <a id="ModalesApp_DatosTransponder_FormManualSubmit"></a> Delegate DatosTransponder.FormManualSubmit

Namespace: [ModalesApp](ModalesApp.md)  
Assembly: ModalesApp.dll  

Delegado para el evento de envío manual de datos de transponder.

```csharp
public delegate void DatosTransponder.FormManualSubmit(object source, TagData Datos)
```

**Parameters**

`source` [object](https://learn.microsoft.com/dotnet/api/system.object)

`Datos` TagData


## <a id="ModalesApp_DatosTransponder_FormSubmit"></a> Delegate DatosTransponder.FormSubmit

Namespace: [ModalesApp](ModalesApp.md)  
Assembly: ModalesApp.dll  

Delegado para el evento de envío de datos de histórico.

```csharp
public delegate void DatosTransponder.FormSubmit(object source, HistoricoData Datos)
```

**Parameters**

`source` [object](https://learn.microsoft.com/dotnet/api/system.object)

`Datos` HistoricoData


## <a id="ModalesApp_DatosTransponder"></a> Class DatosTransponder

Namespace: [ModalesApp](ModalesApp.md)  
Assembly: ModalesApp.dll  

Interfaz de usuario para gestionar los datos de transponder, incluyendo la migración de datos históricos y la inserción manual de datos.

```csharp
public class DatosTransponder : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[DatosTransponder](ModalesApp.DatosTransponder.md)

**Implements**

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild)

