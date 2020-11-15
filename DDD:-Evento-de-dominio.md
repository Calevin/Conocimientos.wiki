# DDD: Evento de dominio
## Concepto
 Es "algo que paso", una mutación de estado en el sistema.

## Disparador
 El aggregate root es el responsable de lanzar los eventos, cada vez que hay una mutación/cambio de estado el mismo aggregate root se guarda el evento, el aggregate root **no publica el evento**, lo genera y lo registra  