# DDD: Evento de dominio
## Concepto
 Es "algo que paso", una mutación de estado en el sistema.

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

## Disparador
 El aggregate root es el responsable de lanzar los eventos, cada vez que hay una mutación/cambio de estado el mismo aggregate root se guarda el evento, el aggregate root **no publica el evento**, lo genera y lo registra  