# Perfiles
 Los perfiles de Spring permiten un mecanismo para para separar determinadas partes en la configuración de un proyecto.

 Podemos hacer que cada una de esas partes esté disponible en un determinado entorno:
* Desarrollo (dev)
* Testing (test)
* Producción (prod) 

## @Profile
 Anotación que puede acompañar a:
* @Component (y sus derivados)
* @Configuration
* @ConfigurationProperties

 A través de ella indicamos el perfil o perfiles en los cuales tendremos a nuestra disposición dicho componente 