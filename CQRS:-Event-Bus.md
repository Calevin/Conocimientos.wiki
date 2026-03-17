Es un sistema de mensajería que nos facilita la intercomunicación entre componentes usando el patrón publisher/subscriber.

Una de las responsabilidades del subsistema de lectura es recibir las notificaciones de cambios por parte del subsistema de escritura, esto se hace mediante el Event Bus. Esto desacopla el componente que publica y los componentes que están suscritos.

## Consistencia eventual
Cuando aplicamos un cambio a nuestro subsistema de escritura, este no estará reflejado en el subsistema de lectura inmediatamente. Siendo así, si aplicamos un cambio y hacemos una petición para traer información relacionada con el cambio, puede que obtengamos el antiguo estado.
La consistencia se dará de manera *eventual*, hay que tenerlo en cuenta, esto es así porque se prioriza el rendimiento y la escalabilidad sobre la inmediatez.