# Reglas
## Evitar nombres incosistentes
```java
// NO
var listing = getProducts();
// SI
var products = getProducts();
```

## Evitar nombre no descriptivos
```java
// NO
var max = 7;
// SI
var maxRetries = 7;
```

## Evitar nombres redundantes
```java
//NO
var listActiveUsersInSystems = searchUsers().filter(_.isActive);
//SI
var activeUsers = searchUsers().filter(_.isActive);
```

## Evitar magic numbers
```java
//NO
if(userAge > 18) {
//SI
if(userAge > LEGAL_AGE) {
```

## Evitar "And" en nombre de métodos
El método debería hacer una sola cosas y entenderse o debería estar separado. 
```java
//NO
createUserAndSendEmail();
//SI
createUser()
AndSendEmail();
```

## Usar prefijos en los booleanos
Usar is, has, can, etc...
```java
//NO
if(list.empty){
//SI
if(list.isEmpty){
```

## Evitar nombres negativos
```java
//NO
if(!list.isNotempty){
//SI
if(list.isEmpty){
```

## Aprovechar el contexto
```java
//NO
class UserCreator {
  contructor(UserRepository userRepository) {
    this.userRepository = userRepository
//SI
class UserCreator {
  contructor(UserRepository repository) {
    this.repository = repository
```

## Evitar pre/su fijos innecesarios
```java
//NO
interface IUserRepository
//SI
interface UserRepository
```

## Métodos de guarda 
Al inicio del metodo agregar los metodos de guarda que lancen una excepción con namig ensureXcase.
Por ejemplo
```java
public Response post(UserRequest userRequest) {
  try {
    // Método de guarda
    ensureRequestIsValid(userRequest):

    // Como un método no se pude negar !
    // en este caso si se niega en el nombre del mismo
    // a diferencia de los métodos booleanos donde no se recomienda 
    ensureUserDoestNotExist(userRequest):
```

## Cuidado con los parámetros booleanos
A veces son señalan de un "embudo"
```java
// NO
public function post(bool isAdmin,...) {
  if(isAdmin) {
    // Flujo opcional
  }
  // Flujo principal tiene ifs para cosas relacionadas a si es un admin
```
```java
// SI
public function postAdmin(
public function postUser(
```

