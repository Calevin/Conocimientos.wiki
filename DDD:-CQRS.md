# DDD: CQRS
## Diferencia con DDD sin CQRS
 El cambio es que el Controller (capa infra) ya no se comunica directamente con el App Services (capa App), ahora el Controller (capa infra) se comunica con un Bus (también capa infra) que se comunica con un Handler (capa App) y este se comunica con el App Services (capa App).

**NOTA:** sin CQRS lo que se deberia hacer es aplicar el patrón DTO, con lo que el Application Service recibiría un DTO de request de entrada y pasaría a devolver un DTO de response

# Flujo
## Controlller (capa infra)
 Instancia un Command o una Query se lo manda al Bus (para crear el command o query toma los primitivos). Ahora el Controller tiene una sola responsabilidad y no dos como antes, ahora su única responsabilidad es establecer únicamente el protocolo de comunicación con clientes.

## Bus (capa infra)
 El Bus tiene el Handler Location, el sabe el mapeo 1 query - 1 handler.

_Puede ser asíncrono, puede representar una barrera de ecosistema entre el controller y el app service_

## Handler (capa App)
 Se encarga de hacer las instancias de los VO que necesitan los Casos de uso/App Services (capa App), ahora la responsabilidad de crear los VO esta en este momento y no en el Controller, por eso el Handler es parte de la capa App.