# DDD: CQRS

# Bus
 El cambio es que el Controller (capa infra) ya no se comunica directamente con el App Services (capa App), ahora el Controller (capa infra) se comunica con un Bus (también capa infra) que se comunica con un Handler (capa App) y este se comunica con el App Services (capa App)