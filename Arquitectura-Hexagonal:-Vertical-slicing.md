Consiste en dividir el sistema en funcionalidades verticales completas, que atraviesan todas las capas de la arquitectura hexagonal. Cada vertical slice es un conjunto de características que proporcionan un valor tangible al usuario y que se implementa de forma independiente:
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