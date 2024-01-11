Namespace Basculas

# Classes

Bascula

Clase que representa una báscula con funcionalidades de conexión y comunicación.

# Structs

Bascula.Comandos

Estructura que alberga los comandos disponibles para la báscula (pag 55).

Class Bascula

Namespace: Basculas Assembly: Bascula.dll

Clase que representa una báscula con funcionalidades de conexión y comunicación. public class Bascula

![img](file:///C:/Users/Yosvi/AppData/Local/Temp/msohtmlclip1/01/clip_image049.gif)**Inheritance Inherited Members**

Constructors

# Bascula(string, int, ILog)

Conecta con la báscula y expone las funcionalidades básicas. public Bascula(string IP, int Port, ILog logger = null)

Parameters

IP [[strin](https://learn.microsoft.com/dotnet/api/system.string)](https://learn.microsoft.com/dotnet/api/system.strin[g](https://learn.microsoft.com/dotnet/api/system.string))[g](https://learn.microsoft.com/dotnet/api/system.string)[[](https://learn.microsoft.com/dotnet/api/system.string)](https://learn.microsoft.com/dotnet/api/system.string)

IP en la cual se encuentra la báscula

Port [[int](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

Puerto en el cual se encuentra la báscula logger ILog

Log handler de log4net

Properties

# Debug

Especifica si devuelve datos de debug. (por defecto false)

public bool Debug { get; set; }

Property Value

[[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

# DelayLectura

Especifica el tiempo de retraso en milisegundos en leer los datos recibidos. (por defecto

100ms)

public int DelayLectura { get; set; }

Property Value

[[int](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

# Estable

Especifica si la báscula está estable. public bool Estable { get; set; }

Property Value

[[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

Methods

# ComprobarConexion(bool)

Comprueba si la báscula está conectada correctamente y la reconecta si se especifica. public bool ComprobarConexion(bool Reconnect)

Parameters

Reconnect [[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

Returns

[[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

Booleano

# ComprobarEstabilidad()

Verifica si la balanza está en un estado estable.

public bool ComprobarEstabilidad()

Returns

[[bool](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

Booleano que indica si la balanza está estable.

# ConectarBascula()

Intenta establecer una conexión con la balanza. public void ConectarBascula()

Remarks

Si la conexión tiene éxito, establece el estado de conexión a verdadero. Si falla, establece el estado de conexión a falso y registra un error en el logger si está disponible.

# Disconnect()

Desconecta y libera los recursos asociados al socket de la balanza. public void Disconnect()

# EnviarComando(byte[])

Envía el comando especificado a la báscula. public Task<string> EnviarComando(byte[] Comando)

Parameters

Comando [[b](https://learn.microsoft.com/dotnet/api/system.byte)](https://learn.microsoft.com/dotnet/api/s[y](https://learn.microsoft.com/dotnet/api/system.byte)s[te](https://learn.microsoft.com/dotnet/api/system.byte)m.byte)[y](https://learn.microsoft.com/dotnet/api/system.byte)[te](https://learn.microsoft.com/dotnet/api/system.byte)[[](https://learn.microsoft.com/dotnet/api/system.byte)](https://learn.microsoft.com/dotnet/api/system.byte)[]

Comando de la báscula

Returns

[[Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1)](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1)[[](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1)](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1)<[[strin](https://learn.microsoft.com/dotnet/api/system.string)[g](https://learn.microsoft.com/dotnet/api/system.string)[](https://learn.microsoft.com/dotnet/api/system.string)[](https://github.com/yoelc745/Documentacion/wiki/%5Bstrin%5D(https://learn.microsoft.com/dotnet/api/system.string)%5Bg%5D(https://learn.microsoft.com/dotnet/api/system.string)%5B%EF%87%85%5D(https://learn.microsoft.com/dotnet/api/system.string)%5B)>](https://learn.microsoft.com/dotnet/api/system.string)

String con la respuesta

# OnPesajeEstable(int)

protected virtual void OnPesajeEstable(int peso)

Parameters

peso [[int](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

# OnPeso(int)

protected virtual void OnPeso(int peso)

Parameters

peso [[int](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

# OnSalidaPeso(bool)

protected virtual void OnSalidaPeso(bool SalidaPeso)

Parameters

SalidaPeso[ ](https://learn.microsoft.com/dotnet/api/system.[bool](https://learn.microsoft.com/dotnet/api/system.boolean)ean)[bool](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)

# ReconectarBascula()

Intenta reconectar la balanza de manera continua. public Task ReconectarBascula()

Returns

[[Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)[[](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

Tarea asincrónica de la reconexión.

Remarks

Si no puede conectar, continuará reintentando cada segundo.

# DetectadoPeso

Devuelve el valor de la báscula cuando se ha detectado peso. public event EventHandler<int> DetectadoPeso

Event Type

[[EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[<](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.[int](https://learn.microsoft.com/dotnet/api/system.int32)32)[int](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[>](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

# PesajeEstable

Devuelve el valor de la báscula después de estabilizarse pesando. public event EventHandler<int> PesajeEstable

Event Type

[[EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[<](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.[int](https://learn.microsoft.com/dotnet/api/system.int32)32)[int](https://learn.microsoft.com/dotnet/api/system.int32)[[](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)[[>](https://learn.microsoft.com/dotnet/api/system.int32)](https://learn.microsoft.com/dotnet/api/system.int32)

# SalidaPeso

Evento lanzado cuando el peso sale de la báscula. public event EventHandler<bool> SalidaPeso

Event Type

[[EventHandler](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)](https://learn.microsoft.com/dotnet/api/system.eventhandler-1)[[<](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.[bool](https://learn.microsoft.com/dotnet/api/system.boolean)ean)[bool](https://learn.microsoft.com/dotnet/api/system.boolean)[[](https://learn.microsoft.com/dotnet/api/system.boolean)](https://learn.microsoft.com/dotnet/api/system.boolean)>

Struct Bascula.Comandos

Namespace: Basculas Assembly: Bascula.dll

Estructura que alberga los comandos disponibles para la báscula (pag 55). public struct Bascula.Comandos

Inherited Members

[[ob](https://learn.microsoft.com/dotnet/api/system.object.tostring)](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.tostring)ect.tostring)[j](https://learn.microsoft.com/dotnet/api/system.object.tostring)[[ect.ToStrin](https://learn.microsoft.com/dotnet/api/system.object.tostring)](https://learn.microsoft.com/dotnet/api/system.object.tostring)[[g()](https://learn.microsoft.com/dotnet/api/system.object.tostring)](https://learn.microsoft.com/dotnet/api/system.object.tostring)[[](https://learn.microsoft.com/dotnet/api/system.object.tostring)](https://learn.microsoft.com/dotnet/api/system.object.tostring), [[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))ect.equals#system-object-equals(system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[[ect.Equals](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))][(](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))https://learn.microsoft.com/dotnet/api/system.[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))ect.equals#system-object-equals(system-obj[ect)](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)))[(](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[ect)](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))[[](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object))](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)), [[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))ect.equals#system-object-equals(system-object-system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[[ect.Equals](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))][(](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))https://learn.microsoft.com/dotnet/api/system.[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[ect](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object)).equals#system-object-equals(system-object-system-object))[(](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[ect](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[[,](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[[ ob](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))ect.equals#system-object-equals(system-object-system-obj[ect)](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object)))[j](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[ect)](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))[[](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object))](https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object-system-object)), [[ob](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)ect.referenceequals)[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[[ect.ReferenceEquals](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)][(](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)https://learn.microsoft.com/dotnet/api/system.[ob](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[ect](https://learn.microsoft.com/dotnet/api/system.object.referenceequals).referenceequals)[(](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[ob](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[ect](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[[,](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[[ ob](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)ect.referenceequals)[j](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[[ect)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)[[](https://learn.microsoft.com/dotnet/api/system.object.referenceequals)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), [[ob](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)](https://learn.microsoft.com/dotnet/api/system.ob[j](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)ect.gethashcode)[j](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)[[ect.GetHashCode](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)[[()](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)[[](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)[[,](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)](https://learn.microsoft.com/dotnet/api/system.[ob](https://learn.microsoft.com/dotnet/api/system.object.gettype)[j](https://learn.microsoft.com/dotnet/api/system.object.gettype)ect.gethashcode) [ob](https://learn.microsoft.com/dotnet/api/system.object.gettype)[j](https://learn.microsoft.com/dotnet/api/system.object.gettype)[[ect.GetType](https://learn.microsoft.com/dotnet/api/system.object.gettype)](https://learn.microsoft.com/dotnet/api/system.object.gettype)[[()](https://learn.microsoft.com/dotnet/api/system.object.gettype)](https://learn.microsoft.com/dotnet/api/system.object.gettype)[[](https://learn.microsoft.com/dotnet/api/system.object.gettype)](https://learn.microsoft.com/dotnet/api/system.object.gettype)

Fields