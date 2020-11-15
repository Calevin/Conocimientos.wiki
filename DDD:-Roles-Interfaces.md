# DDD: Roles Interfaces

Lo importante es que las interfaces vengan establecidas por los clientes, las interfaces cumplen con un rol y deben ser agnósticas a cualquier implementación que haya por debajo. No son Header Interfaces a nivel de generar unas interfaces en base a las cabeceras de las implementaciones

Las interfaces pertenecen a los clientes, para evitar Leaks de infraestructura en nuestra aplicación, lo mejor es no conocer la infraestructura.