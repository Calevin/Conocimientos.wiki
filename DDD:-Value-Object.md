# DDD
## Value Object

### Validaciones
 El propio constructor de VO tiene las validaciones y devolvería una exception del tipo ValueObjectException explicando que paso. Así donde se use un VO la validación del mismo queda separada y re-utilizable, y así donde se use un VO nos aseguramos que es valido y que podemos usarlo...