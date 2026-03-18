# DDD: Evento de dominio
## Concepto
 Es "algo que paso", una mutación de estado en el sistema. Por otro lado una intención/acción es un command

## Detalle
En DDD (del inglés Domain-Driven Design), los eventos de dominio se usan para describir hechos de negocio que ocurren dentro del dominio. Estos eventos son relevantes dentro del bounded context pero también para otros bounded context, permitiendo integración entre diferentes dominios.

Una importante característica de estos eventos es que deben contener un alto valor semántico expresado en el lenguaje que hablen los expertos de dominio.

## Formato
 Se puede materializar de muchas formas, por ejemplo, un json:
```json
{
   "data": {
      "id": "0001",
      "type": "video.published",
      "attributes": "..."
    },
    "meta" : {
      "host": "101.101.101.33"
    }
}
```

Otro Ejemplo:
```json
{
  "data": {
    "id": "event id",
    "type": "domain_event_name", /* codelytv.video.1.event.video.published */
    "occurred_on": "date event has occurred on", 
    "attributes": {
      "id": "aggregate id",
      "some_parameter": "some value"
    },
    "meta": {
      "some_key": "some value",
      "host": "machine hostname"
    }
  }
}
```
En este caso vemos tres campos que siempre estarán presentes y que pertenecen a la capa de infraestructura (transporte):
* ```id```: identificador UUID del evento
* ```type```: recoge el nombre del evento de dominio (que describe una acción que ya ha pasado y se construye siguiendo un estándar que veremos más adelante)
* ```occurred_on```: registrará la fecha en la que se ha producido el evento, una vez más es importante que sigamos un formato consistente para todos los eventos

## Relación
 Un evento puede publicarse en n subscribers

## Subscribers
 Son como los controller, es decir los controllers reciben request y  los subscribers reciben events y toman los primitivos del "mensaje", los mapean y ejecutan el caso de uso... (el caso de uso seria re-utilizable)

## Disparador
 El aggregate root es el responsable de lanzar los eventos, cada vez que hay una mutación/cambio de estado el mismo aggregate root se guarda el evento, el aggregate root **no publica el evento**, lo genera y lo registra  