### Patrón Repository
Ejemplo de puerto y adaptador en el escenario de la integración con la base de datos.

```java
package com.calevin.repository;

import com.calevin.domain.Account;

public interface AccountRepository {
  void addAccount(Account account);
  void removeAccount(Account account);
  void updateAccount(Account account);

  List query(AccountCriteria criteria);
}
```

* Querys: Devuelve entidad ya formadas
* Save/Update: Recibe entidades ya formadas y la transforma a lo que espera la base
* No lanza excepciones porque las excepciones deberían ser del dominio, si no encuentro algo devuelvo null, optional, etc... La excepción debería ser no poder conectarse a la base...

### Alternativas
* Active Record: Los modelos (entidades) tienen los métodos para persistirse (Ej: ```User.create(name: "David")```).
* DAO: Capa de abstracción ligada a la base de datos. Ejemplo ```UserDAO.create(user), UserDAO.getUserByStatus()```