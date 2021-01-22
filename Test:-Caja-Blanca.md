# Pruebas de Caja Blanca
 Las técnicas de pruebas de caja blanca analizan:
* Las estructuras internas
* Las estructuras de datos utilizadas
* El diseño interno
* La estructura de código 
* El funcionamiento del software. 

 En este tipo de pruebas el código es accesible por el probador, por lo que tiene que tener conocimientos de codificación para entenderlo y diseñar las pruebas correspondientes.

## ¿QUÉ COMPRUEBAN? 
* problemas de seguridad internos
* mala o inexistente calidad en las estructuras de código
* el flujo para cada input en el código
* resultado esperado
* funcionalidad de los bucles condicionales
* prueba de cada declaración, objeto y función de forma individual 

## ¿CÓMO REALIZARLAS? 
 Paso a paso:
1. Entender el codigo
2. Crear los casos de prueba
3. Ejecutar los casos de prueba

## TÉCNICAS
### COBERTURA DE SENTENCIA 
En esta técnica, el objetivo es atravesar todos los estados al menos una vez. Por lo tanto, cada línea de código es probada.
Puesto que todas las líneas de código están cubiertas, ayuda encontrar el código defectuoso. 

**Tomar todos los caminos necesarios para conseguir todos los estados posibles**
### COBERTURA DE RAMA 
En esta técnica, los casos de prueba se diseñan de manera que cada rama de todos los puntos de decisión se atraviese al menos una vez (todos los rombos de decisión de un diagrama sea atravesado por cada desvío)

