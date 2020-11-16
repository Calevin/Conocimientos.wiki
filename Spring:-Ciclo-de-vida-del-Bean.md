# Spring: Ciclo de vida del Bean

1) Se inicia el Contenedor Spring (cargar el context)
2) Instanciación de Bean
3) Inyección de dependencias
4) Procesado del Bean
5) Método init: Cargar dependencias, Activación de servicios (abrir sockets, conexión), etc
6) Bean lista para uso
7) Se apaga el Contenedor Spring
8) Método destroy: Liberación de recursos, Cerrar conexiones, etc