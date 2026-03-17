En CQRS es necesario (y coherente) **NO** delegar la creación de identificadores a la infraestructura, ya que un command no devuelve nada, un comando de creación _no puede_ devolver el identificador, por lo cual lo correcto es que dicho identificador sea parte de los parametros de dicho comando.

Esto permite, ademas, poder hacer un seguimiento desde el inicio de dicha petición.

Una solución extendida es usar [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)s, un algoritmo matemático nos puede proporcionar un identificador único con una probabilidad extremadamente baja de colisión.

### Beneficios:
* Simplicidad
* Idempotencia
* No tener que aplicar lógica defensiva por los posibles errores o estados inconsistentes por haber delegado la creación de los identificadores a la infraestructura.