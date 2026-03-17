CQRS (Command Query Responsibility Segregation) es un patrón arquitectónico que separa las operaciones de lectura (queries) de las de escritura (commands) sobre un modelo de datos. En lugar de usar un único modelo para leer y escribir datos (como en un CRUD tradicional), CQRS utiliza dos modelos distintos:

* Command Model (Write model): se encarga de modificar el estado del sistema.
* Query Model (Read model): se encarga de leer y presentar los datos, optimizado para consultas.

### ✅ Ventajas de CQRS

* Separación de responsabilidades: Claridad conceptual al diferenciar entre comandos (acciones que cambian estado) y queries (lecturas sin efectos secundarios).

* Escalabilidad independiente: Puedes escalar la parte de lectura (que suele ser más demandada) por separado de la de escritura.

* Optimización específica: El modelo de lectura puede estar altamente optimizado para rendimiento (denormalizado, diferentes bases de datos, caché, etc.).

* Facilita Event Sourcing: CQRS combina bien con Event Sourcing, permitiendo registrar todos los eventos que cambiaron el estado del sistema.

* Flexibilidad tecnológica: El modelo de lectura y el de escritura pueden usar tecnologías diferentes, según necesidades.

* Mejora el mantenimiento en sistemas complejos: En sistemas con lógica de negocio compleja, ayuda a reducir el acoplamiento entre operaciones.

### ❌ Desventajas de CQRS
* Mayor complejidad inicial: No es un patrón trivial. Agrega capas y conceptos que pueden complicar el diseño innecesariamente si no se justifica.

* Sincronización entre modelos: Mantener consistencia eventual entre el modelo de escritura y el de lectura puede ser desafiante, especialmente con múltiples fuentes de eventos.

* Curva de aprendizaje: Requiere que el equipo comprenda bien conceptos como Eventual Consistency, Event Sourcing y mensajería asincrónica.

* Dificultad en pruebas: Separar comandos y queries implica pruebas por separado y más infraestructura para mocking/stubbing.

---

### 🧠 Escenarios donde CQRS brilla
CQRS no es para todo, pero es extremadamente valioso en ciertos contextos:

### ✅ Escenarios ideales:
* Sistemas con alta complejidad de negocio:
 Ej. sistemas bancarios, de seguros, ERPs, donde las reglas de negocio para modificar el estado son complejas.

* Plataformas de alta concurrencia y lectura intensiva:
 Ej. e-commerce, sistemas de reservas, donde el modelo de lectura necesita estar optimizado.

* Dominios altamente colaborativos o distribuidos:
 Ej. plataformas colaborativas (como GitHub o Google Docs), donde muchos usuarios interactúan simultáneamente.

* Sistemas que adoptan Event Sourcing:
 CQRS se complementa naturalmente con Event Sourcing, permitiendo reconstruir el estado a partir de eventos.

* Requisitos estrictos de auditabilidad o trazabilidad:
 El registro de eventos y separación clara de operaciones mejora la trazabilidad.

NOTA: Es más habitual añadir nuevas consultas que nuevos comandos.

### 🚫 Cuándo evitarlo
* Aplicaciones CRUD simples o con lógica de negocio mínima.
* MVPs o prototipos donde el tiempo de desarrollo y simplicidad son prioritarios.
* Equipos sin experiencia previa con arquitecturas distribuidas o patrones asincrónicos.

## Ejemplo ilustrativo

En un sistema de banca digital:

* Los commands pueden ser: TransferirDinero, AbrirCuenta, CerrarCuenta.

* Los queries pueden ser: ObtenerSaldo, VerHistorialDeTransferencias.

Cada uno con su modelo y estructura de datos optimizada.

## Ejemplo
```
POST /videos/

    Responsabilidad: Servir de protocolo de comunicación con los clientes. Petición a través del protocolo de comunicación HTTP revelando la intención de crear un nuevo recurso bajo la colección de recursos videos.

VideoPostController

    Capa: Infraestructura
    Responsabilidades:
        Recibir la petición HTTP
        Recuperar los datos necesarios para la creación del vídeo y encapsularlos en el Comando correspondiente
        Enviar el comando al bus

CreateVideoCommand

    Capa: Aplicación
    Responsabilidades:
        Encapsular los datos necesarios para la creación de un vídeo
        Permitir su fácil transporte entre capas y serialización
    Consideraciones:
        Para garantizar el propósito de este elemento (fácil transporte y serialización de datos), los datos que contiene deberían ser primitivos o escalares. En resumen, podremos almacenar cualquier tipo de dato que podamos meter en un JSON (string, int, bool, array, etc)
        Aquí vemos una aplicación del patrón de diseño Data Transfer Object (DTO)

CommandBus

    Capa: Dominio (esto representaría el contrato, la interface)
    Responsabilidades:
        Transportar un determinado Command a su CommandHandler correspondiente
        Almacenar por tanto el mapeo 1 a 1 entre commands y command handlers
    Beneficios:
        Al ser un punto de indirección introducido entre la recepción de la petición y la ejecución de la lógica de negocio asociada, permitirá por tanto cortar el flujo de ejecución y por tanto procesar peticiones de forma asíncrona
        Al tratarse de un mapeo entre intención de realizar una acción, y la propia ejecución de esa acción con su lógica de negocio pertinente, permite ser reutilizado por cualquier pieza que necesite ejecutar dicha lógica de negocio. Esto es, podremos tirar comandos desde distintos puntos de nuestro sistema y tendremos un único punto de cambio en caso de necesitar modificar cómo deberían tratarse estos comandos (los handlers).

SyncCommandBus

    Capa: Infraestructura
    Responsabilidades:
        Implementación concreta de la interface de dominio anteriormente descrita.
        En este ejemplo se trata de una implementación síncrona. Bloqueará por tanto el hilo de ejecución desde que recibe el command hasta que obtiene una respuesta que permita liberar el hilo de ejecución.

CreateVideoCommandHandler

    Capa: Aplicación
    Responsabilidades:
        Recibir Command a través del bus
        Transformar datos del Command a tipos del dominio (value objects, nunca instanciará entidades, de eso se encargará el propio caso de uso).
        Invocar al caso de uso pasándole los parámetros recibidos ya mapeados a Value Objects.

VideoCreator

    Capa: Aplicación
    Responsabilidades:
        Encapsular la lógica de negocio asociada a un determinado caso de uso
        Recibir los datos necesarios para ejecutar los casos de uso
        Orquestar las llamadas a los distintos elementos que deberán entrar en acción para la consecución del caso de uso (repositorios, servicios de domino, modificaciones en entidades, etc)
    Consideraciones:
        Este tipo de elementos son denominados “Application Services” en el libro “Implementing Domain-Driven Desing” (DDD). No obstante, Sandro Mancuso también los denomina “Actions” en sus charlas sobre “Interaction Driven Design”

Video

    Capa: Dominio
    Responsabilidad: Representar un determinado concepto de dominio. Se puede entender como Entidad o, en términos de DDD, como Aggregate. Más concretamente, en este caso estaríamos hablando de la Entidad que adopta el rol de Aggregate Root dentro del agregado.

VideoRepository

    Capa: Dominio
    Responsabilidad:
        Expresar el contrato de dominio para la interacción con la capa de persistencia.
        Guardar, actualizar, y eliminar recursos de tipo video
    Consideraciones:
        Implementa el patrón de diseño “Repository”.
        Patrón de diseño que nos interesará evitar: Data Access Objects (DAO). Motivo: Forzar a que nuestra lógica de negocio se encuentre en los casos de uso o servicios de dominio. Evitar la explosión de métodos en nuestras interfaces de interacción con la persistencia.

MySqlVideoRepository

    Capa: Infraestructura
    Responsabilidad: Implementación concreta de la interface antes descrita. Proveer de la lógica necesaria para interaccionar con la base de datos MySQL.
```