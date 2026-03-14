La arquitectura hexagonal, también conocida como “Puertos y Adaptadores”, se compone de tres capas principales:
1. Capa de Dominio: Esta capa contiene la lógica de negocio central de la aplicación y define las reglas de negocio. No depende de ninguna otra capa y puede contener cosas como tipos, interfaces o funciones de validación.
2. Capa de Aplicación: Esta capa se encarga de la comunicación entre la capa de dominio y el mundo exterior, lo que denominamos casos de uso.
3. Capa de Infraestructura: Esta capa contiene los detalles de implementación concretos, como las llamadas a una API, bases de datos, etc.

* [Articulo Principal](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal)
* [Arquitectura Hexagonal: Servicios de infraestructura
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Servicios-de-infraestructura)
* [Arquitectura Hexagonal: Patrón Repository
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Patro%CC%81n-Repository) (Los repositorios son un tipo de Servicio de Infraestructura, ver punto anterior
* [Arquitectura Hexagonal: Servicios de Aplicación
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Servicios-de-Aplicaci%C3%B3n)
* [Arquitectura Hexagonal: Servicios de dominio
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Servicios-de-dominio)
* [Arquitectura Hexagonal: Servicios de Aplicación vs. Servicios de Dominio
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Servicios-de-Aplicacio%CC%81n-vs.-Servicios-de-Dominio)
* [Arquitectura Hexagonal: Value Objects
](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Value-Objects)
* [Arquitectura Hexagonal: Vertical slicing](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Vertical-slicing)

## Ejemplo (SIN vertical Slicing)
```
 .
├── 📁 application
│  ├── 📄 AuthCommand
│  ├── 📄 AuthCommandHandler
│  ├── 📄 Authenticator
│  ├── 📄 CourseCreator
│  └── 📄 CourseRenamer
├── 📁 domain
│  ├── 📄 Auth
│  ├── 📄 AuthRepository
│  ├── 📄 AuthToken
│  ├── 📄 Course
│  ├── 📄 CourseRepository
│  ├── 📄 Product
│  ├── 📄 ProductRepository
│  ├── 📄 Student
│  ├── 📄 StudentRepository
│  ├── 📄 Teacher
│  ├── 📄 TeacherId
│  ├── 📄 TeacherName
│  └── 📄 TeacherRepository
└── 📁 infrastructure
   ├── 📄 MySqlCourseRepository
   └── 📄 RedisAuthRepository
```
## Ejemplo (CON Vertical Slicing)
```
.
├── 📁 auth
│  ├── 📁 application
│  │  ├── 📄 AuthCommand
│  │  ├── 📄 AuthCommandHandler
│  │  └── 📄 Authenticator
│  ├── 📁 domain
│  │  ├── 📄 Auth
│  │  ├── 📄 AuthRepository
│  │  └── 📄 AuthToken
│  └── 📁 infrastructure
│     └── 📄 RedisAuthRepository
├── 📁 courses
│  ├── 📁 application
│  │  ├── 📄 CourseCreator
│  │  └── 📄 CourseRenamer
│  ├── 📁 domain
│  │  ├── 📄 Course
│  │  └── 📄 CourseRepository
│  └── 📁 infrastructure
│     └── 📄 MySqlCourseRepository
├── 📁 products
│  ├── 📁 application
│  ├── 📁 domain
│  │  ├── 📄 Product
│  │  └── 📄 ProductRepository
│  └── 📁 infrastructure
├── 📁 students
│  ├── 📁 application
│  ├── 📁 domain
│  │  ├── 📄 Student
│  │  └── 📄 StudentRepository
│  └── 📁 infrastructure
└── 📁 teachers
   ├── 📁 application
   ├── 📁 domain
   │  ├── 📄 Teacher
   │  ├── 📄 TeacherId
   │  ├── 📄 TeacherName
   │  └── 📄 TeacherRepository
   └── 📁 infrastructure
```