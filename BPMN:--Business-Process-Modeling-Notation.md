## Notación de Modelado de Procesos de Negocio

En BPMN, los “Procesos de Negocio” involucran la captura de una secuencia ordenada de las actividades e información de apoyo.

### Eventos
Los eventos son estados que nos indican que en el proceso de negocio algo importante ha ocurrido. En BPMN 2.0, los eventos pueden iniciar un proceso, ser provocados durante el proceso o terminar un proceso. Los eventos que han ocurrido son condiciones generadas por una causa externa. Estos pueden ser eventos de inicio o intermedios. Los eventos desencadenados son condiciones generadas por el propio proceso y pueden ser eventos intermedios o finales.

* **Evento de inicio**: El evento de inicio desencadena el flujo de secuencia de un proceso.

* **Evento intermedio**: Un evento intermedio interrumpe temporalmente el flujo de secuencia del proceso. 

* **Evento final**: El evento final finaliza el flujo de secuencia del proceso.

### Actividades
Las actividades se utilizan para representar los pasos individuales del proceso en los diagramas de BPMN 2.0.

* **Actividad**: Una actividad representa un paso de trabajo y se formula en presente.

* **Subproceso**: Si no se quiere mostrar la compleja secuencia de una actividad directamente en un diagrama, se puede evitar utilizando un subproceso. Un subproceso simboliza un diagrama de flujo que contiene una descripción de las actividades complejas en el siguiente nivel.

### Compuertas
Por regla general, los procesos no siempre son lineales, sino que consisten en divisiones y fusiones. Estos se representan en el flujo de secuencia de un modelo por medio de compuertas de enlace o gateways.

* **Compuertas exclusivas**: Las compuertas exclusivas se utilizan cuando puede darse exactamente una condición ("una cosa o la otra"). Al fusionarse de nuevo, sólo puede darse una ruta de proceso entrante.

* **Compuertas paralelas**: En las compuertas paralelas, todas las rutas de proceso de salida deben ser seguidas ("y"). El flujo del proceso sólo puede continuar cuando todas las vías de entrada se hayan cumplido durante la fusión.

* **Compuertas inclusivas**: Las compuertas inclusivas se utilizan cuando se pueden seguir una o más rutas de proceso ("y/o"; combinaciones de rutas). Al fusionarse, debe esperarse a cumplirse todas las rutas previamente activadas.

* **Compuertas basadas en eventos**: En las compuertas basadas en eventos, se sigue el flujo de un proceso cuyo evento ocurre primero.

### Conectores
Todos los elementos de flujo utilizados en un proceso BPMN están conectados a través de los llamados flujos de secuencia.

* **Flujos de secuencia**: Los flujos de secuencia conectan las actividades, eventos y compuertas de un proceso entre sí y así ilustran la secuencia lógica temporal del proceso.

* **Flujos de mensajes**: Los flujos de mensajes representan el intercambio de información con los participantes externos del proceso. Se desencadenan por actividades y pueden unirse a otras actividades, pools o eventos de noticias.

### Piscinas y carriles
Los pasos individuales de un proceso son llevados a cabo por los participantes en el mismo. En BIC Process Design estos están representados como unidades organizativas, roles, sistemas y servicios de TI. En BPMN 2.0, se utilizan piscinas y carriles para representar a los diferentes participantes del proceso.

* **Piscinas**: Las piscinas representan a uno de los participantes en el proceso en un nivel superior al carril y se encarga de coordinar el proceso dentro de dicha piscina. Cubren todo el proceso y asignan y controlan las tareas contenidas en la piscina a los carriles responsables.

* **Carriles**: Los carriles representan a los participantes en el proceso, pueden ser unidades organizativas o funciones. Una vez que la piscina ha sido definida, las tareas individuales de los participantes del proceso se modelan entonces dentro del carril correspondiente.

### Artefactos
Para que el diseño de sus procesos de negocio en BPMN sea aún más claro, se ha incluido en el estándar BIC para modeladores otros artefactos.

* **Objetos de datos**: Muchos procesos incluyen pasos de proceso que contienen el uso o la creación de documentos o datos. Estos están representados por los objetos de datos. 

* **Anotaciones**: Todos los elementos de BPMN pueden ser provistos de una anotación para obtener una mejor comprensión del modelo de proceso. La anotación se coloca directamente en el proceso.

* **Grupos**: El grupo es un elemento visual que combina objetos que están relacionados. Esto ayuda a entender mejor el modelo, sin afectar al flujo del proceso.

* **Roles**: Un rol es una representación de puestos o una combinación de las mismas áreas de operaciones. Los participantes en los procesos, adicionalmente a los ya modelados en los carriles, pueden ser representados como roles.

* **Aplicaciones**: Las aplicaciones representan sistemas informáticos que son relevantes para la ejecución de los pasos del proceso. Muestran explícitamente qué sistemas de TI se utilizan para apoyar el trabajo manual.

* **Normas**: Las normas representan los requisitos para la ejecución del proceso. Pueden ser directrices específicas de la empresa o normas oficiales internacionales.

* **Riesgos**: Los riesgos son peligros que pueden ocurrir en el curso de la ejecución del proceso. Se utilizan en el modelado de BPMN para apoyar la gestión de riesgos orientada a los procesos.

* **Controles**: Los controles son actividades de reglamentación que tienen por objeto reducir al mínimo los riesgos. Se utilizan en el modelado de BPMN para apoyar los sistemas de control interno.

## Links:
https://www.gbtec.com/es/recursos/bpmn/

https://www.analitica.co/website/images/stories/documentosTecnicos_SGP/Manual%20de%20Diagramacion%20de%20Procesos%20Bajo%20Estandar%20BPMN.pdf