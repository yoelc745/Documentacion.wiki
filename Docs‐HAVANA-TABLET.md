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

**Constructors**

***<a id="ModalesApp_DatosTransponder__ctor_System_Data_SqlClient_SqlConnection_"></a> DatosTransponder\(SqlConnection\)***

Constructor de la clase DatosTransponder.

```csharp
public DatosTransponder(SqlConnection ConnectionDB)
```

**Parameters**

`ConnectionDB` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

Conexión a la base de datos.

**Fields**

***<a id="ModalesApp_DatosTransponder_ConectorDB"></a> ConectorDB***

Conexión a la base de datos SQL.

```csharp
public SqlConnection ConectorDB
```

**Field Value**

 [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

***<a id="ModalesApp_DatosTransponder_Datos"></a> Datos***

Almacena datos históricos.

```csharp
public HistoricoData Datos
```

**Field Value**

 HistoricoData

***<a id="ModalesApp_DatosTransponder_DatosTag"></a> DatosTag***

Almacena datos de un transponder.

```csharp
public TagData DatosTag
```

#### Field Value

 TagData

**Methods**

***<a id="ModalesApp_DatosTransponder_GetDatosHistoricosFromDB_System_String_System_String_"></a> GetDatosHistoricosFromDB\(string, string\)***

Obtiene datos históricos de la base de datos correspondientes a un lote y número de paleta específicos.

```csharp
public HistoricoData GetDatosHistoricosFromDB(string Lote, string NumeroPaleta)
```

**Parameters**

`Lote` [string](https://learn.microsoft.com/dotnet/api/system.string)

Número de lote para filtrar los datos históricos.

`NumeroPaleta` [string](https://learn.microsoft.com/dotnet/api/system.string)

Número de paleta para filtrar los datos históricos.

**Returns**

 HistoricoData

Objeto HistoricoData que contiene los datos históricos recuperados de la base de datos.

***<a id="ModalesApp_DatosTransponder_GetHistoricoLotesFromDB"></a> GetHistoricoLotesFromDB\(\)***

Obtiene una lista de números de lotes históricos que aún no han sido migrados.
Devuelve una lista de cadenas que representan los números de lote.

```csharp
public List<string> GetHistoricoLotesFromDB()
```

**Returns**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Lista de cadenas que representan los números de lote no migrados.

***<a id="ModalesApp_DatosTransponder_GetHistoricoPaletsFromLote_System_String_"></a> GetHistoricoPaletsFromLote\(string\)***

Obtiene una lista de números de paletas históricas asociadas a un lote específico que aún no han sido migradas.

```csharp
public List<string> GetHistoricoPaletsFromLote(string Lote)
```

**Parameters**

`Lote` [string](https://learn.microsoft.com/dotnet/api/system.string)

Número de lote para el cual se busca el historial de paletas.

**Returns**

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Una lista de números de paletas históricas no migradas asociadas al lote.

***<a id="ModalesApp_DatosTransponder_RaiseFormSubmit_SQLHandler_HistoricoData_"></a> RaiseFormSubmit\(HistoricoData\)***

Método para disparar el evento de envío de datos históricos.

```csharp
protected virtual void RaiseFormSubmit(HistoricoData Datos)
```

**Parameters**

`Datos` HistoricoData

Datos históricos a enviar.

***<a id="ModalesApp_DatosTransponder_SetComboBoxes"></a> SetComboBoxes\(\)***

Configura el origen de datos para ComboBoxLote con la lista de lotes históricos obtenidos de la base de datos.

```csharp
public void SetComboBoxes()
```

***<a id="ModalesApp_DatosTransponder_OnFormManualSubmit"></a> OnFormManualSubmit***

Evento que se activa al enviar manualmente los datos del transponder.

```csharp
public event DatosTransponder.FormManualSubmit OnFormManualSubmit
```

**Event Type**

 [DatosTransponder](ModalesApp.DatosTransponder.md).[FormManualSubmit](ModalesApp.DatosTransponder.FormManualSubmit.md)

***<a id="ModalesApp_DatosTransponder_OnFormSubmit"></a> OnFormSubmit***

Evento que se dispara cuando se envían los datos del histórico.

```csharp
public event DatosTransponder.FormSubmit OnFormSubmit
```

**Event Type**

 [DatosTransponder](ModalesApp.DatosTransponder.md).[FormSubmit](ModalesApp.DatosTransponder.FormSubmit.md)



## <a id="ModalesApp_HistorialBarrica"></a> Class HistorialBarrica

Namespace: [ModalesApp](ModalesApp.md)  
Assembly: ModalesApp.dll  

Control de usuario que muestra el historial de una barrica.

```csharp
public class HistorialBarrica : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[HistorialBarrica](ModalesApp.HistorialBarrica.md)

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

***<a id="ModalesApp_HistorialBarrica__ctor_LectorFEIG_LectorCOM_SQLHandler_ConectorSQL_"></a> HistorialBarrica\(LectorCOM, ConectorSQL\)***

Constructor de la clase HistorialBarrica.

```csharp
public HistorialBarrica(LectorCOM AntenaRFID, ConectorSQL dbconn)
```

**Parameters**

`AntenaRFID` LectorCOM

Antena RFID para escaneo.

`dbconn` ConectorSQL

Conexión a la base de datos.

**Fields**

***<a id="ModalesApp_HistorialBarrica_Antena"></a> Antena***

Antena RFID utilizada para escanear transponders.

```csharp
public LectorCOM Antena
```

**Field Value**

 LectorCOM

***<a id="ModalesApp_HistorialBarrica_BotonHistorial"></a> BotonHistorial***

Botón para acceder al historial.

```csharp
public Button BotonHistorial
```

**Field Value**

 [Button](https://learn.microsoft.com/dotnet/api/system.windows.controls.button)

***<a id="ModalesApp_HistorialBarrica_ListaProduccion"></a> ListaProduccion***

DataGrid que muestra la producción.

```csharp
public DataGrid ListaProduccion
```

**Field Value**

 [DataGrid](https://learn.microsoft.com/dotnet/api/system.windows.controls.datagrid)

***<a id="ModalesApp_HistorialBarrica__IntroducirDatos"></a> \_IntroducirDatos***

Representa la cuadrícula de introducción de datos.

```csharp
public Grid _IntroducirDatos
```

**Field Value**

 [Grid](https://learn.microsoft.com/dotnet/api/system.windows.controls.grid)

***<a id="ModalesApp_HistorialBarrica__Tabla"></a> \_Tabla***

Representa la cuadrícula de datos.

```csharp
public Grid _Tabla
```

**Field Value**

 [Grid](https://learn.microsoft.com/dotnet/api/system.windows.controls.grid)

**Methods**

***<a id="ModalesApp_HistorialBarrica_GetTransponderIntroducido"></a> GetTransponderIntroducido\(\)***

Obtiene el valor del transpondedor introducido.

```csharp
public string GetTransponderIntroducido()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El valor del transpondedor introducido.



## <a id="ModalesApp_SustitucionTag"></a> Class SustitucionTag

Namespace: [ModalesApp](ModalesApp.md)  
Assembly: ModalesApp.dll  

UserControl para gestionar la sustitución de tags RFID.

```csharp
public class SustitucionTag : UserControl, IAnimatable, IFrameworkInputElement, IInputElement, ISupportInitialize, IQueryAmbient, IAddChild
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
[SustitucionTag](ModalesApp.SustitucionTag.md)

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

***<a id="ModalesApp_SustitucionTag__ctor_LectorFEIG_LectorCOM_System_Data_SqlClient_SqlConnection_"></a> SustitucionTag\(LectorCOM, SqlConnection\)***

Constructor para la clase SustitucionTag.

```csharp
public SustitucionTag(LectorCOM Antena, SqlConnection Conn)
```

**Parameters**

`Antena` LectorCOM

Instancia del lector RFID.

`Conn` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

Instancia de la conexión SQL.



# <a id="RFID"></a> Namespace RFID

**Classes**

 [DuplicatedTagException](RFID.DuplicatedTagException.md)

Excepción que se lanza cuando se encuentra una etiqueta duplicada.

 [EmptyDataTagException](RFID.EmptyDataTagException.md)

Excepción que se lanza cuando se encuentra una etiqueta de datos vacía.

 [ErrorConnectingException](RFID.ErrorConnectingException.md)

Excepción que se lanza cuando hay un error de conexión.

 [ErrorWritingTagException](RFID.ErrorWritingTagException.md)

Excepción que se lanza cuando hay un error al escribir una etiqueta.

 [RFID](RFID.RFID.md)

Clase obsoleta con la versión antigua de lector RFID.

 [RFIDError](RFID.RFIDError.md)

Excepción que se lanza cuando hay un error en el RFID.

 [RFIDFunctions](RFID.RFIDFunctions.md)

Funciones externas asociadas al RFID, no necesita ser instanciado.

 [RFIDNotConnectedException](RFID.RFIDNotConnectedException.md)

Excepción que se lanza cuando no se puede conectar al RFID.

 [SQLsRFID](RFID.SQLsRFID.md)

Clase abstracta que contiene las consultas SQL utilizadas para interactuar con la base de datos.

 [TagData](RFID.TagData.md)

Clase que representa los datos de una etiqueta.

 [TagDataOutOfRangeException](RFID.TagDataOutOfRangeException.md)

Excepción que se lanza cuando los datos de la etiqueta están fuera del rango.

 [TagInsertionError](RFID.TagInsertionError.md)

Excepción que se lanza cuando hay un error al insertar una etiqueta.

 [TagIntegrityErrorException](RFID.TagIntegrityErrorException.md)

Excepción que se lanza cuando se encuentra un error de integridad de etiquetas.

 [TagNotSupportedException](RFID.TagNotSupportedException.md)

Excepción que se lanza cuando se encuentra una etiqueta no compatible.

 [TagRFID](RFID.TagRFID.md)

Clase que representa una etiqueta RFID.

 [TagUpdateError](RFID.TagUpdateError.md)

Excepción que se lanza cuando hay un error al actualizar una etiqueta.

**Enums**

 [TagType](RFID.TagType.md)

Enumeración que define los tipos de etiquetas RFID.



## <a id="RFID_EmptyDataTagException"></a> Class EmptyDataTagException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando se encuentra una etiqueta de datos vacía.

```csharp
public class EmptyDataTagException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[EmptyDataTagException](RFID.EmptyDataTagException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_EmptyDataTagException__ctor"></a> EmptyDataTagException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.EmptyDataTagException" data-throw-if-not-resolved="false"></xref>.

```csharp
public EmptyDataTagException()
```

***<a id="RFID_EmptyDataTagException__ctor_System_String_"></a> EmptyDataTagException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.EmptyDataTagException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public EmptyDataTagException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_EmptyDataTagException__ctor_System_String_System_Exception_"></a> EmptyDataTagException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.EmptyDataTagException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public EmptyDataTagException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_ErrorConnectingException"></a> Class ErrorConnectingException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando hay un error de conexión.

```csharp
public class ErrorConnectingException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ErrorConnectingException](RFID.ErrorConnectingException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_ErrorConnectingException__ctor"></a> ErrorConnectingException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorConnectingException" data-throw-if-not-resolved="false"></xref>.

```csharp
public ErrorConnectingException()
```

***<a id="RFID_ErrorConnectingException__ctor_System_String_"></a> ErrorConnectingException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorConnectingException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public ErrorConnectingException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_ErrorConnectingException__ctor_System_String_System_Exception_"></a> ErrorConnectingException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorConnectingException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public ErrorConnectingException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_ErrorWritingTagException"></a> Class ErrorWritingTagException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando hay un error al escribir una etiqueta.

```csharp
public class ErrorWritingTagException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[ErrorWritingTagException](RFID.ErrorWritingTagException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_ErrorWritingTagException__ctor"></a> ErrorWritingTagException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorWritingTagException" data-throw-if-not-resolved="false"></xref>.

```csharp
public ErrorWritingTagException()
```

***<a id="RFID_ErrorWritingTagException__ctor_System_String_"></a> ErrorWritingTagException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorWritingTagException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public ErrorWritingTagException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_ErrorWritingTagException__ctor_System_String_System_Exception_"></a> ErrorWritingTagException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.ErrorWritingTagException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public ErrorWritingTagException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)



## <a id="RFID_RFID"></a> Class RFID

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Clase obsoleta con la versión antigua de lector RFID.

```csharp
public class RFID
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RFID](RFID.RFID.md)

</Details><br>

<Details>
<Summary><strong>Inherited Members</strong></Summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)

</Details><br>

**Fields**

***<a id="RFID_RFID_SQLConnection"></a> SQLConnection***

Obtiene o establece la conexión SQL.

```csharp
public SqlConnection SQLConnection
```

**Field Value**

 [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

***<a id="RFID_RFID_TransponderActual"></a> TransponderActual***

Obtiene o establece la etiqueta RFID actual.

```csharp
public TagRFID TransponderActual
```

**Field Value**

 [TagRFID](RFID.TagRFID.md)

**Properties**

***<a id="RFID_RFID_IdTransponder"></a> IdTransponder***

Obtiene o establece el identificador del transpondedor.

```csharp
public string IdTransponder { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_RFID_IsReadingBRM"></a> IsReadingBRM***

Obtiene o establece un valor que indica si se está leyendo el BRM.

```csharp
public bool IsReadingBRM { get; set; }
```

**Property Value**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

**Methods**

***<a id="RFID_RFID_OnFewTransponders_ObservableHashSet_System_String__"></a> OnFewTransponders\(ObservableHashSet<string\>\)***

Genera el evento <xref href="RFID.RFID.FewTransponders" data-throw-if-not-resolved="false"></xref>.

```csharp
protected virtual void OnFewTransponders(ObservableHashSet<string> Transponders)
```

**Parameters**

`Transponders` ObservableHashSet<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Los transpondedores detectados.

***<a id="RFID_RFID_OnTransponderReconocido_ObservableHashSet_System_String__"></a> OnTransponderReconocido\(ObservableHashSet<string\>\)***

Genera el evento <xref href="RFID.RFID.TransponderReconocido" data-throw-if-not-resolved="false"></xref>.

```csharp
protected virtual void OnTransponderReconocido(ObservableHashSet<string> Transponder)
```

**Parameters**

`Transponder` ObservableHashSet<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

El transpondedor reconocido.

***<a id="RFID_RFID_FewTransponders"></a> FewTransponders***

Evento que se produce cuando se detectan pocos transpondedores.

```csharp
public event EventHandler<ObservableHashSet<string>> FewTransponders
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<ObservableHashSet<[string](https://learn.microsoft.com/dotnet/api/system.string)\>\>

***<a id="RFID_RFID_TransponderReconocido"></a> TransponderReconocido***

Evento que envía el RFID cuando se han reconocido transponders.

```csharp
public event EventHandler<ObservableHashSet<string>> TransponderReconocido
```

**Event Type**

 [EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler\-1)<ObservableHashSet<[string](https://learn.microsoft.com/dotnet/api/system.string)\>\>



## <a id="RFID_RFIDError"></a> Class RFIDError

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando hay un error en el RFID.

```csharp
public class RFIDError : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[RFIDError](RFID.RFIDError.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_RFIDError__ctor"></a> RFIDError\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDError" data-throw-if-not-resolved="false"></xref>.

```csharp
public RFIDError()
```

***<a id="RFID_RFIDError__ctor_System_String_"></a> RFIDError\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public RFIDError(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_RFIDError__ctor_System_String_System_Exception_"></a> RFIDError\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public RFIDError(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.



## <a id="RFID_RFIDFunctions"></a> Class RFIDFunctions

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Funciones externas asociadas al RFID, no necesita ser instanciado.

```csharp
public static class RFIDFunctions
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RFIDFunctions](RFID.RFIDFunctions.md)

</Details><br>

<Details>
<Summary><strong>Inherited Members</strong></Summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)

</Details><br>

**Methods**

***<a id="RFID_RFIDFunctions_ClearDBDataFromTag_System_Data_SqlClient_SqlConnection_System_String_System_Boolean_"></a> ClearDBDataFromTag\(SqlConnection, string, bool\)***

Borra los datos de la base de datos asociados a una etiqueta.

```csharp
public static bool ClearDBDataFromTag(SqlConnection Connection, string IDTag, bool FromTablet = false)
```

**Parameters**

`Connection` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

Conexión a la base de datos.

`IDTag` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identificador de la etiqueta.

`FromTablet` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si la eliminación se realizó desde una tableta.

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Verdadero si se eliminaron los datos correctamente, falso en caso contrario.

***<a id="RFID_RFIDFunctions_EncodeData_System_String_"></a> EncodeData\(string\)***

Codifica los datos en Brotli para introducirlos en el transponder.

```csharp
public static string EncodeData(string Data)
```

**Parameters**

`Data` [string](https://learn.microsoft.com/dotnet/api/system.string)

String a codificar.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

Representacion en Base64 de la cadena codificada en Brotli

***<a id="RFID_RFIDFunctions_Hash256String_System_String_"></a> Hash256String\(string\)***

Calcula el hash SHA256 de una cadena de texto.

```csharp
public static string Hash256String(string value)
```

**Parameters**

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

Cadena de texto a la que se le calculará el hash.

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

El hash SHA256 de la cadena de texto.

***<a id="RFID_RFIDFunctions_LoadTagFromDB_System_Data_SqlClient_SqlConnection_System_String_"></a> LoadTagFromDB\(SqlConnection, string\)***

Obtiene la información del tag especificado desde la base de datos.

```csharp
public static TagRFID LoadTagFromDB(SqlConnection Connection, string IDTag)
```

**Parameters**

`Connection` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

`IDTag` [string](https://learn.microsoft.com/dotnet/api/system.string)

**Returns**

 [TagRFID](RFID.TagRFID.md)

Un objeto <code>Tag</code> o <code>null</code> si no existe.

**Exceptions**

 [DuplicatedTagException](RFID.DuplicatedTagException.md)

Si existe más de un tag

***<a id="RFID_RFIDFunctions_SubstituteTagData_System_Data_SqlClient_SqlConnection_System_String_System_String_System_Boolean_"></a> SubstituteTagData\(SqlConnection, string, string, bool\)***

Reemplaza los datos de una etiqueta por los de otra en la base de datos.

```csharp
public static bool SubstituteTagData(SqlConnection Connection, string OldTag, string NewTag, bool FromTablet = false)
```

**Parameters**

`Connection` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)

Conexión a la base de datos.

`OldTag` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identificador de la etiqueta a reemplazar.

`NewTag` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identificador de la nueva etiqueta.

`FromTablet` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Indica si el reemplazo se realizó desde una tableta.

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Verdadero si se reemplazaron los datos correctamente, falso en caso contrario.



## <a id="RFID_RFIDNotConnectedException"></a> Class RFIDNotConnectedException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando no se puede conectar al RFID.

```csharp
public class RFIDNotConnectedException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[RFIDNotConnectedException](RFID.RFIDNotConnectedException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_RFIDNotConnectedException__ctor"></a> RFIDNotConnectedException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDNotConnectedException" data-throw-if-not-resolved="false"></xref>.

```csharp
public RFIDNotConnectedException()
```

***<a id="RFID_RFIDNotConnectedException__ctor_System_String_"></a> RFIDNotConnectedException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDNotConnectedException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public RFIDNotConnectedException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_RFIDNotConnectedException__ctor_System_String_System_Exception_"></a> RFIDNotConnectedException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.RFIDNotConnectedException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public RFIDNotConnectedException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_SQLsRFID"></a> Class SQLsRFID

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Clase abstracta que contiene las consultas SQL utilizadas para interactuar con la base de datos.

```csharp
public abstract class SQLsRFID
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SQLsRFID](RFID.SQLsRFID.md)

</Details><br>

<Details>
<Summary><strong>Inherited Members</strong></Summary>

[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object, object\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone)

</Details><br>

**Fields**

**<a id="RFID_SQLsRFID_SQLClearHash"></a> SQLClearHash**

Consulta SQL para borrar el hash y el último contenido de una etiqueta en la base de datos.

```csharp
public static readonly string SQLClearHash
```

**Field Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_SQLsRFID_SQLInsertTag"></a> SQLInsertTag***

Consulta SQL para insertar una nueva etiqueta en la base de datos.

```csharp
public static readonly string SQLInsertTag
```

**Field Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_SQLsRFID_SQLReplaceTag"></a> SQLReplaceTag***

Consulta SQL para reemplazar una etiqueta por otra en la base de datos.

```csharp
public static readonly string SQLReplaceTag
```

**Field Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_SQLsRFID_SQLSelectTag"></a> SQLSelectTag***

Consulta SQL para seleccionar una etiqueta de la base de datos.

```csharp
public static readonly string SQLSelectTag
```

**Field Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_SQLsRFID_SQLUpdateTag"></a> SQLUpdateTag***

Consulta SQL para actualizar los datos de una etiqueta en la base de datos.

```csharp
public static readonly string SQLUpdateTag
```

**Field Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)


## <a id="RFID_TagData"></a> Class TagData

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Clase que representa los datos de una etiqueta.

```csharp
public class TagData
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TagData](RFID.TagData.md)

</Details><br>

**Properties**

***<a id="RFID_TagData_CodigoBarril"></a> CodigoBarril***

Obtiene o establece el código de barril.

```csharp
public string CodigoBarril { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_CodigoPalet"></a> CodigoPalet***

Obtiene o establece el código de palet.

```csharp
public string CodigoPalet { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_Densidad"></a> Densidad***

Obtiene o establece la densidad.

```csharp
public string Densidad { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_Fecha"></a> Fecha***

Obtiene o establece la fecha.

```csharp
public string Fecha { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_GradoAlcoholico"></a> GradoAlcoholico***

Obtiene o establece el grado alcohólico.

```csharp
public string GradoAlcoholico { get; set; }
```

***Property Value***

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_Localizacion"></a> Localizacion***

Obtiene o establece la localización.

```csharp
public string Localizacion { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_Lote"></a> Lote***

Obtiene o establece el lote.

```csharp
public string Lote { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_TipoBase"></a> TipoBase***

Obtiene o establece el tipo de base.

```csharp
public string TipoBase { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagData_Volumen"></a> Volumen***

Obtiene o establece el volumen.

```csharp
public string Volumen { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="RFID_TagData_DestructureToString"></a> DestructureToString\(\)***

Devuelve una cadena que representa los datos de la etiqueta.

```csharp
public string DestructureToString()
```

**Returns**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

Una cadena que representa los datos de la etiqueta.

***<a id="RFID_TagData_GetFromString_System_String_"></a> GetFromString\(string\)***

Devuelve una instancia de <xref href="RFID.TagData" data-throw-if-not-resolved="false"></xref> a partir de una cadena.

```csharp
public static TagData GetFromString(string Data)
```

**Parameters**

`Data` [string](https://learn.microsoft.com/dotnet/api/system.string)

La cadena que contiene los datos de la etiqueta.

**Returns**

 [TagData](RFID.TagData.md)

Una instancia de <xref href="RFID.TagData" data-throw-if-not-resolved="false"></xref>.


## <a id="RFID_TagDataOutOfRangeException"></a> Class TagDataOutOfRangeException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando los datos de la etiqueta están fuera del rango.

```csharp
public class TagDataOutOfRangeException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[TagDataOutOfRangeException](RFID.TagDataOutOfRangeException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_TagDataOutOfRangeException__ctor"></a> TagDataOutOfRangeException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagDataOutOfRangeException" data-throw-if-not-resolved="false"></xref>.

```csharp
public TagDataOutOfRangeException()
```

***<a id="RFID_TagDataOutOfRangeException__ctor_System_String_"></a> TagDataOutOfRangeException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagDataOutOfRangeException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public TagDataOutOfRangeException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_TagDataOutOfRangeException__ctor_System_String_System_Exception_"></a> TagDataOutOfRangeException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagDataOutOfRangeException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public TagDataOutOfRangeException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_TagInsertionError"></a> Class TagInsertionError

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando hay un error al insertar una etiqueta.

```csharp
public class TagInsertionError : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[TagInsertionError](RFID.TagInsertionError.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>


**Constructors**

***<a id="RFID_TagInsertionError__ctor"></a> TagInsertionError\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagInsertionError" data-throw-if-not-resolved="false"></xref>.

```csharp
public TagInsertionError()
```

***<a id="RFID_TagInsertionError__ctor_System_String_"></a> TagInsertionError\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagInsertionError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public TagInsertionError(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_TagInsertionError__ctor_System_String_System_Exception_"></a> TagInsertionError\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagInsertionError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public TagInsertionError(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_TagIntegrityErrorException"></a> Class TagIntegrityErrorException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando se encuentra un error de integridad de etiquetas.

```csharp
public class TagIntegrityErrorException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[TagIntegrityErrorException](RFID.TagIntegrityErrorException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_TagIntegrityErrorException__ctor"></a> TagIntegrityErrorException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagIntegrityErrorException" data-throw-if-not-resolved="false"></xref>.

```csharp
public TagIntegrityErrorException()
```

***<a id="RFID_TagIntegrityErrorException__ctor_System_String_"></a> TagIntegrityErrorException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagIntegrityErrorException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public TagIntegrityErrorException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_TagIntegrityErrorException__ctor_System_String_System_Exception_"></a> TagIntegrityErrorException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagIntegrityErrorException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public TagIntegrityErrorException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


## <a id="RFID_TagNotSupportedException"></a> Class TagNotSupportedException

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando se encuentra una etiqueta no compatible.

```csharp
public class TagNotSupportedException : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[TagNotSupportedException](RFID.TagNotSupportedException.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>

**Constructors**

***<a id="RFID_TagNotSupportedException__ctor"></a> TagNotSupportedException\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagNotSupportedException" data-throw-if-not-resolved="false"></xref>.

```csharp
public TagNotSupportedException()
```

***<a id="RFID_TagNotSupportedException__ctor_System_String_"></a> TagNotSupportedException\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagNotSupportedException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public TagNotSupportedException(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_TagNotSupportedException__ctor_System_String_System_Exception_"></a> TagNotSupportedException\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagNotSupportedException" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public TagNotSupportedException(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.



## <a id="RFID_TagRFID"></a> Class TagRFID

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Clase que representa una etiqueta RFID.

```csharp
public class TagRFID
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TagRFID](RFID.TagRFID.md)

</Details><br>

**Constructors**

***<a id="RFID_TagRFID__ctor_System_String_System_String_RFID_TagType_"></a> TagRFID\(string, string, TagType\)***

Constructor de la clase TagRFID.

```csharp
public TagRFID(string TagId, string CreationDate, TagType TagType)
```

**Parameters**

`TagId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identificador de la etiqueta.

`CreationDate` [string](https://learn.microsoft.com/dotnet/api/system.string)

Fecha de creación de la etiqueta.

`TagType` [TagType](RFID.TagType.md)

Tipo de la etiqueta.

***<a id="RFID_TagRFID__ctor"></a> TagRFID\(\)***

Constructor vacío de la clase TagRFID.

```csharp
public TagRFID()
```

**Properties**

***<a id="RFID_TagRFID_Creation_Date"></a> Creation\_Date***

Obtiene o establece la fecha de creación de la etiqueta.

```csharp
public string Creation_Date { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_Cycles"></a> Cycles***

Obtiene o establece el número de ciclos de la etiqueta.

```csharp
public int Cycles { get; set; }
```

**Property Value**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="RFID_TagRFID_Hash_Last_Content"></a> Hash\_Last\_Content***

Obtiene o establece el hash del último contenido de la etiqueta.

```csharp
public string Hash_Last_Content { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_LastContent"></a> LastContent***

Obtiene o establece el último contenido de la etiqueta.

```csharp
public string LastContent { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_Removal_Date"></a> Removal\_Date***

Obtiene o establece la fecha de eliminación de la etiqueta.

```csharp
public string Removal_Date { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_ReplacedWith"></a> ReplacedWith***

Obtiene o establece el identificador de la etiqueta que la reemplaza.

```csharp
public string ReplacedWith { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_TagId"></a> TagId***

Obtiene o establece el identificador de la etiqueta.

```csharp
public string TagId { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_Type"></a> Type***

Obtiene o establece el tipo de la etiqueta.

```csharp
public TagType Type { get; set; }
```

**Property Value**

 [TagType](RFID.TagType.md)

***<a id="RFID_TagRFID_Use"></a> Use***

Obtiene o establece el uso de la etiqueta.

```csharp
public string Use { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_Warning"></a> Warning***

Obtiene o establece el nivel de advertencia de la etiqueta.

```csharp
public int Warning { get; set; }
```

***Property Value***

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

***<a id="RFID_TagRFID_WarningDate"></a> WarningDate***

Obtiene o establece la fecha de la advertencia de la etiqueta.

```csharp
public string WarningDate { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

***<a id="RFID_TagRFID_WarningText"></a> WarningText***

Obtiene o establece el texto de la advertencia de la etiqueta.

```csharp
public string WarningText { get; set; }
```

**Property Value**

 [string](https://learn.microsoft.com/dotnet/api/system.string)

**Methods**

***<a id="RFID_TagRFID_AddCycle"></a> AddCycle\(\)***

Añade un ciclo de lectura/escritura al tag.

```csharp
public int AddCycle()
```

**Returns**

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

El número de ciclos que tiene el tag

***<a id="RFID_TagRFID_SaveChangesToDB_System_Data_SqlClient_SqlConnection_"></a> SaveChangesToDB\(SqlConnection\)***

Guarda los datos del Tag en la base de datos.

```csharp
public void SaveChangesToDB(SqlConnection Connection)
```

**Parameters**

`Connection` [SqlConnection](https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlconnection)



## <a id="RFID_TagType"></a> Enum TagType

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Enumeración que define los tipos de etiquetas RFID.

```csharp
public enum TagType
```

**Fields**

`ECMA340 = 1` 

`ISO14223 = 5` 

`ISO14443A = 3` 

`ISO144443 = 4` 

`ISO15693 = 0` 

`ISO180002 = 6` 

`ISO18092 = 2` 



## <a id="RFID_TagUpdateError"></a> Class TagUpdateError

Namespace: [RFID](RFID.md)  
Assembly: RFID.dll  

Excepción que se lanza cuando hay un error al actualizar una etiqueta.

```csharp
public class TagUpdateError : Exception, ISerializable, _Exception
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Exception](https://learn.microsoft.com/dotnet/api/system.exception) ← 
[TagUpdateError](RFID.TagUpdateError.md)

</Details><br>

<Details>
<Summary><strong>Implements</strong></Summary>

[ISerializable](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.iserializable), 
[\_Exception](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.\_exception)

</Details><br>


**Constructors**

***<a id="RFID_TagUpdateError__ctor"></a> TagUpdateError\(\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagUpdateError" data-throw-if-not-resolved="false"></xref>.

```csharp
public TagUpdateError()
```

***<a id="RFID_TagUpdateError__ctor_System_String_"></a> TagUpdateError\(string\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagUpdateError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado.

```csharp
public TagUpdateError(string message)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

***<a id="RFID_TagUpdateError__ctor_System_String_System_Exception_"></a> TagUpdateError\(string, Exception\)***

Inicializa una nueva instancia de la clase <xref href="RFID.TagUpdateError" data-throw-if-not-resolved="false"></xref> con un mensaje de error especificado y una referencia a la excepción interna que es la causa de esta excepción.

```csharp
public TagUpdateError(string message, Exception inner)
```

**Parameters**

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

El mensaje que describe el error.

`inner` [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

La excepción que es la causa de la excepción actual.


# <a id="SocketClient"></a> Namespace SocketClient

**Classes**

 [TCPClient](SocketClient.TCPClient.md)

Cliente TCP que se conectará a la aplicación de lectura RFID


## <a id="SocketClient_TCPClient"></a> Class TCPClient

Namespace: [SocketClient](SocketClient.md)  
Assembly: SocketClient.dll  

Cliente TCP que se conectará a la aplicación de lectura RFID

```csharp
public class TCPClient
```

<Details>
<Summary><strong>Inheritance</strong></Summary>

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TCPClient](SocketClient.TCPClient.md)

</Details><br>

**Constructors**

***<a id="SocketClient_TCPClient__ctor_System_String_System_Int32_"></a> TCPClient\(string, int\)***

Conecta el cliente a la dirección especificada

```csharp
public TCPClient(string Host, int Port)
```

**Parameters**

`Host` [string](https://learn.microsoft.com/dotnet/api/system.string)

IP o servidor al cuál conectarse

`Port` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Puerto al cuál conectarse

**Methods**

***<a id="SocketClient_TCPClient_Connect"></a> Connect\(\)***

Función deprecada, no usar

```csharp
public void Connect()
```

***<a id="SocketClient_TCPClient_Disconnect"></a> Disconnect\(\)***

Desconecta el cliente TCP del servidor y libera los recursos asociados.

```csharp
public void Disconnect()
```

***<a id="SocketClient_TCPClient_SendData_System_String_"></a> SendData\(string\)***

Envía datos al socket para ser recibidos por el servidor.

```csharp
public bool SendData(string Data)
```

**Parameters**

`Data` [string](https://learn.microsoft.com/dotnet/api/system.string)

Una string con los datos a enviar

**Returns**

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)