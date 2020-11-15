# DDD: CQRS
## Cambio
 El cambio es que el Controller (capa infra) ya no se comunica directamente con el App Services (capa App), ahora el Controller (capa infra) se comunica con un Bus (también capa infra) que se comunica con un Handler (capa App) y este se comunica con el App Services (capa App).

# Flujo
## Controlller (capa infra)
 Instancia un Command/Query se lo manda al Bus
# Bus (capa infra)
 El Bus tiene el Handler Location

# Handler (capa App)
 Se encarga de hacer las instancias de los VO que necesitan los Casos de uso/App Services (capa App)
