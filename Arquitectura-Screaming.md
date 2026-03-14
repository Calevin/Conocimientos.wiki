La premisa que sigue esta arquitectura es:
>Al observar la estructura de tu proyecto, debería ser evidente qué hace, sin necesidad de leer código. by Robert C. Martin (Uncle Bob)

### Ejemplo estructura tradicional
```
src/
 ├─ controllers/
 ├─ services/
 ├─ repositories/
 ├─ utils/
 └─ models/
```

### Ejemplo Screaming
```
src/
 ├─ products/
 ├─ orders/
 ├─ payments/
 ├─ customers/
 └─ shared/
```