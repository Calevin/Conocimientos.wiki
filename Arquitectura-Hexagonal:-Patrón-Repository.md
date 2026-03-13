### Patrón Repository
Ejemplo de puerto y adaptador en el escenario de la integración con la base de datos.

Esta interface es un **puerto** (dominio)
```java
package com.calevin.domain.repository;

import com.calevin.domain.Account;

public interface AccountRepository {
  void saveAccount(Account account);
  void removeAccount(Account account);
  void updateAccount(Account account);

  List query(AccountCriteria criteria);
}
```
Su implementación seria el **adapter**(Infraestructura), por ejemplo AccountRepositoryMySQL.

Los repositorios son usados en la capa de aplicación (casos de uso), por ejemplo:
```java
package com.calevin.application;

// Solo imports del dominio
import com.calevin.domain.Account;
import com.calevin.domain.repository.AccountRepository;

public class AccountCreator {
  @Inyect
  private Repository repository;

  public void create(Account account) {
    $this->repository.saveAccount(account)
    ...
  }
}
```

Los repositorios sigue las siguientes reglas:
* Métodos Querys: Devuelven entidades ya formadas.
* Métodos Save/Update: Recibe entidades ya formadas y la transforma a lo que espera la base
* No lanza excepciones porque las excepciones deberían ser del dominio, si no encuentro algo devuelvo null, optional, etc... La excepción debería ser no poder conectarse a la base...

### Alternativas
* Active Record: Los modelos (entidades) tienen los métodos para persistirse (Ej: ```User.create(name: "David")```).
* DAO: Capa de abstracción ligada a la base de datos. Ejemplo ```UserDAO.create(user), UserDAO.getUserByStatus()```