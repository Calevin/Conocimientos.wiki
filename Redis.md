## Que es redis?
Redis es una tecnologia OSS creada pra servir como almacén de datos no estructurados **en memoria**

Uso comunes:
* Base de datos
* Cache
* Message broker

## Comandos
para ingresar a la cli: ```redis-cli```

* ```set variable 5```: Crear key y asignarle valor
* ```get variable```: Obtener valor asociado a esa key
* ```del variable```: Obtener valor asociado a esa key
* ```incr variable```: Incrementa en 1 la variable (o crea con dicho valor)
* ```incrby variable 10```: Incrementa en 10 la variable (o crea con dicho valor)
* ```decreby varialbe 50```: Decrementa en 10 la variable (o crea con dicho valor)
* ```decr varialbe ```: Decrementa en 1 la variable (o crea con dicho valor)
* ```lpush lista elemento```: Agrega "elemento" (por izquierda) a la lista
* ```lpush lista elemento1 elemento2```: Agrega "elemento1" y "elemento2"  (por izquierda) a la lista
* ```lpush lista elemento```: Agrega "elemento" (por derecha) a la lista
* ```lrange lista 0 -1```: Ver lista desde primera posición hasta ultima posición
* ```lpop lista```: Sacar (desde la izquierda) el ultimo elemento
* ```rpop lista```: Sacar (desde la derecha) el ultimo elemento
* ```expire variable 20```: Asignar tiempo de expiración (en segundos)
* ```ttl variable```: Devuelve cuanto tiempo de vida le queda

## Hashes
Identificador que no apunta a un valor sino a sino a un conjunto de valores. Se podría interpretar como una combinación entre una key y la lista...

* ```hmset estudiante:48 name "Dr Who"  age 25 averange 4.9```: crear elemento hash (48 seria el id)

* ```hget estudiante:48  name```: Obtener el name del "estudiante" con id 48

* ```hgetall  estudiante:48```: Obtener todos los atributos

* ```hkeys estudiante:48```: Obtener keys

* ```hvals estudiante:48```: Obtener valores

