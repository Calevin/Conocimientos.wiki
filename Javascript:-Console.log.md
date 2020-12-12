# Javascript: Console.log
### Imprimiendo objetos
```javascript
// usar %o tambien se puede usar %O
var personaConsola= { nombre: "sebastian", edad: 33};
console.log("ver persona: %o", personaConsola);
```
### Imprimiendo usando estilos
```javascript
// usar %c
console.log(" %c Usando Estilos", "font-size:20px;color:red");
```
### Imprimiendo tablas
```javascript
//IMPRIMIENDO USANDO ESTILOS
let persona1={nombre:"PersonaA ", apellido:"Apellido1", "edad": 10};
let persona2={nombre:"PersonaB ", apellido:"Apellido2", "edad": 11};
let persona3={nombre:"PersonaC ", apellido:"Apellido3", "edad": 12};
let persona4={nombre:"PersonaD ", apellido:"Apellido4", "edad": 13};

let listaPersona=[persona1, persona2, persona3, persona4];
//mostrar todo
console.table(listaPersona);
//Elegir atributos
console.table(listaPersona,["nombre", "edad"]);
//Util para comparar objetos
console.table([persona1, persona4]);

```

### Usar agrupamiento
```javascript
console.group("primer grupo");
console.log("esto va a estar agrupado");
console.groupEnd();

console.groupCollapsed("segundo grupo");
console.log("esto va a estar agrupado y colapsado");
console.groupEnd();
```

### Usando timers
```javascript
console.time();
funcionIneficiente();
console.timeEnd();

console.time();
funcionEficiente();
console.timeEnd();

```

### Shortcuts
 La consola del navegador tambien permite el ingreso de datos

Dolar cero: permite acceder al ultimo nodo seleccionado con el inspector
```
$0
console.log($0)
console.dir($0)
```
Dolar uno y sucesivos: se selecciona el nodo siguiente (hacia arriba)

El input de la consola tambien permite el uso de keys y values
```html
<script type="text/javascript">
    let persona1={nombre:"PersonaA ", apellido:"Apellido1", "edad": 10};
</script>
```
 En la consola ingresar
```
keys(persona1)
values(persona1)
```
 Uso de copy permite copiar al portapapeles
```
copy(persona1)
```

### Monitor
 teniendo:
```javascript
function imprimirMensaje(msj){
    console.log('la impresion', msj);
}
```
 En la consola puedo hacer
```
monitor(imprimirMensaje)
```
 y cuando sea llamada mostrara
```
function imprimirMensaje called with arguments: en pulsar 1
```
 Se puede hacer lo mismo usando el shortcut de dolar cero y poniendo el evento a monitorear
```
monitorEvents($0, 'click')
```
 El resultado seria
```
click MouseEvent {isTrusted: true, screenX: //RESTO DE INFO...
```
