* Se trata de objetos que representan conceptos que no tienen ni ciclo de vida ni identidad.

* Estos objetos, una vez creados permanecen inalterables, es decir, inmutables.

* Cuando se quiere comparar dos value objects entre sí, se debe comparar uno a uno los valores de sus propiedades. 

* Ayudan a tener un código mucho más expresivo.

# Ejemplos Data class en Kotlin
```kotlin
data class UserId(val id: UUID)
data class CountryCode(val code: String)
data class Address(val street: String, val number: Int, val city: String)

// Ejemplo con validación incluida

data class Currency(val code: String) {
  init {
    if (code.length != 3) throw IllegalArgumentException("Currency code must have 3 chars")
  }
}

// Uso
Currency(“EUR”) == Currency(“EUR”)
Currency(“USD”) != Currency(“EUR”)
```

### Validaciones
 El propio constructor de VO tiene las validaciones y devolvería una exception del tipo ValueObjectException explicando que paso. Así donde se use un VO la validación del mismo queda separada y re-utilizable, y así donde se use un VO nos aseguramos que es valido y que podemos usarlo...