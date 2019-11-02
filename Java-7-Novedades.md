### Novedades

#### Mejoras en Genéricos:
Un ejemplo del uso de Genéricos hasta Java 7 sería:
```Java
Map<String, List<Trade>>  trades = new TreeMap<String, List<Trade>>();
```
Había que declarar los tipos a ambos lados. Ejemplo en Java 7:
```Java
Map<String, List<Trade>> trades = new TreeMap<>();
```
   Ya no hay que declarar los tipos a la derecha, porque el compilador infiere de qué tipos se trata viendo los que hay a la izquierda. Incluso sería legal omitir el operador de Genéricos (diamond operator), así:
```Java
Map<String, List<Trade>> trades = new TreeMap();
```
 aunque en este caso el compilador lanzaría advertencias de seguridad.

#### Strings en sentencias Switch
 Hasta ahora, las sentencias Switch usaban o bien tipos primitivos o bien tipos enumerados. Con Java 7 se pueden usar también strings:
```Java
String status = t.getStatus( );
switch (status){
    case NEW : newTrade(t);
        break;
    case EXECUTE : executeTrade(t);
        break;
    case PENDING : pendingTrade(t);
        break; 
    default : break;
}
```

#### Manejo automático de recursos
 Manejo automático de recursos tales como Files, Input/OutputStreams, etc., que había que cerrar manualmente, con Java 7 se puede realizar de forma automática.
```Java
try(FileOutputStream fos = new FileOutputStream("movies.txt");
      DataOutputStream dos = new DataOuputStream(fos)) {
    
    dos.writeUTF("Java 7 Block Buster");
}catch (IOException e){
    //maneja la excepción
}
```
[java-try-with-resources](https://www.baeldung.com/java-try-with-resources)

#### Barra baja para separar números literales
   Otra de las novedades introducidas en Java 7 es el uso de la barra baja para separar números literales y que sea más fácil leerlos. 

Por ejemplo, si hasta ahora un millón se escribía así:
```Java
   1000000
```
ahora lo escribiremos de esta forma:
```Java
   1_000_000
```
   También se introducen los literales binarios, con lo que ya no hay que convertirlos a hexadecimales y nos ahorramos un trabajo.

#### Manejo de excepciones múltiples
 Manejo de excepciones múltiples, ahora se pueden atrapar usando un único bloque.
```Java
public void newMultiMultiCatch(){
    try{
        methodThatThrowsThreeExceptions();
    }catch (ExceptionOne e){
        //maneja ExceptionOne
    }catch (ExceptionTwo | ExceptionThree e){
        //maneja ExceptionTwo y ExceptionThree
    }
}
```
#### Nueva API NIO2.0
Java 7 tiene también una nueva API, NIO 2.0, que proporciona mejoras a la hora de trabajar con Java IO. El nuevo paquete java.nio.file viene con nuevas clases e interfaces como Path, Paths, FileSystem, FileSystems y otras. Path, por ejemplo, es el equivalente mejorado de java.io.File.

| Nombre | Tipo      | Responsabilidad  |
|:-------|:---------:|-----------------:|
| Path   | Interface | Gestiona ruta    |
| Paths  | Clase     | Obtiene ruta     |
| Files   | Clase     | Uso de rutas     |

##### Path: 
* getFileName()
* toAbsolutePath()
##### Paths:
* Path get("archivo.txt);
##### Files:
* copy(Path ruta, Path rutaDestino);
* Stream <Path> Files.list(Path);

#### Identificadores exóticos
 Los identificadores exóticos están aquí por la proposición JSR292, que trata principalmente de hacer la JVM accesible a lenguajes dinámicos. 
 Un identificador exótico nos permitiría llamar a una variable "nombre variable con espacios". Lo siguiente sería correcto:
```Java
int #"nombre variable con espacios" = 22;
System.out.println(#"nombre variable con espacios"); 
//muestra 22
```

#### Soporte en el lenguaje para Collections
Se agrega el soporte al lenguaje para tratar a las Collection como si fueran Arrays.

Por ejemplo, se podrá escribir lo siguiente para declarar un List inmutable: 
```Java
final List<integer> piDigits = [3, 1, 4, 1, 5, 9, 2, 6, 5, 9];
```
También será posible acceder a las listas y maps usando una sintaxis de arrays:
```Java
public class Main {
  public static void main(String[] arguments) {
    List<string> lista = Arrays.asList(new String[] 
                                          {"a", "b", "c"});
    String primerElemento = lista[0]
 
    Map<Integer, String> m1 = new HashMap<Integer, String>(4);
    m1[Integer.valueOf(1)] = "One";
}
```

#### Java 7: Resumen otras novedades:
* Project coin
* Strings en switchs
* Gestión automática de recursos en sentencias try-catch
* Multicatch
* Rethrow de excepciones más precisos
* Operador diamante <>
* Literales binarios
* Guiones bajos en literales numéricos
* Fork/Join y utilidades de concurrencia
* Mejoras en trabajo con archivos y carpetas
*
*

#### Fuentes:
https://docs.oracle.com/javase/8/docs/technotes/guides/language/catch-multiple.html

http://javaparanulos.blogspot.com/2011/12/novedades-en-java-7.html

http://www.carballude.es/blog/2010/07/15/java-7-hacia-donde-va-y-por-que-no-me-gusta/

https://dosideas.com/noticias/java/706-lo-nuevo-en-el-compilador-del-jdk-7
