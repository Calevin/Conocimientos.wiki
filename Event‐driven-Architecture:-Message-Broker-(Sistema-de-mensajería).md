### Componentes:
1. Producer: Desde el cual se publicarán los eventos. Ej. el servicio de VideoCreator.
2. Exchange: Los eventos publicados viene a este enrutador, el cual los dirige a las colas correspondientes
3. Queue: Se encargan de almacenar los eventos hasta que sean consumidos
4. Consumer/Worker: Consumen los eventos de las colas, y emiten el ACK

### Tipos de Exchange
* Fanout: Duplica el evento recibido por cada cola suscrita al exchange (broadcast)
* Direct: Permite definir una binding key a la hora de suscribir una cola al Exchange (Envía un evento a la cola si binding key de la cola == routing key del evento)
* Topic: Igual que Direct, pero permitiendo el uso de wildcards en la binding key (Ej: todos los eventos que lleven el tag ‘video.*’ => …video.created, …video.description.updated, etc)

### Protocolos
* AMQP: Advanced Message Queuing Protocol
* MQTT: Message Queuing Telemetry Transport
* STOMP: Simple (or Streaming) Text Oriented Message Protocol

Ejemplo ActiveMQ y RabbitMQ implementan AMQP

### Links
[TryRabbitMQ](https://tryrabbitmq.com/): Simulador de arquitectura de colas con RabbitMQ

