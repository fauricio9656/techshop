# TechShop

Tienda en línea desarrollada con **Spring Boot**, **Thymeleaf** y **MySQL** para el curso
SC-403 (Desarrollo de Aplicaciones Web y Patrones) — Universidad Fidélitas.

## Funcionalidades

- Catálogo de productos por categoría, con búsqueda por rango de precio (consultas
  derivadas, JPQL y SQL nativo).
- CRUD completo de Categorías y Productos, con carga de imágenes a Firebase Storage.
- Internacionalización: español, inglés, francés y portugués.
- Autenticación y autorización con Spring Security (roles `ADMIN`, `VENDEDOR`, `USUARIO`).

## Stack

Java 21 · Spring Boot 4 · Spring Data JPA · Spring Security · Thymeleaf · MySQL · Firebase
Storage · Bootstrap 5 · Maven

## Cómo correr el proyecto

1. Cree la base de datos ejecutando `src/main/resources/creaTablas.sql` en su servidor MySQL.
2. Coloque el JSON de credenciales de la cuenta de servicio de Firebase en
   `src/main/resources/firebase/` (no se versiona por seguridad — ver `.gitignore`).
3. Ajuste `src/main/resources/application.properties` si su base de datos no corre en
   `localhost:3306`.
4. Arranque la aplicación:

   ```bash
   ./mvnw spring-boot:run       # Linux / Mac
   .\mvnw.cmd spring-boot:run   # Windows
   ```

5. Abra `http://localhost` en el navegador.

### Usuarios de prueba

| Usuario | Contraseña | Rol |
|---|---|---|
| juan | 123 | ADMIN |
| rebeca | 456 | VENDEDOR |
| pedro | 789 | USUARIO |

## Estructura del proyecto

```
src/main/java/com/tienda/
├── controller/   # Controladores MVC
├── domain/       # Entidades JPA (Categoria, Producto)
├── repository/   # Repositorios Spring Data JPA
└── service/      # Lógica de negocio y acceso a Firebase Storage

src/main/resources/
├── templates/    # Vistas Thymeleaf, organizadas por módulo
├── static/       # JavaScript
└── creaTablas.sql
```

## Pendiente

- Carrito de compras y facturación.
- Gestión de usuarios y roles persistida en base de datos (actualmente en memoria).
- Registro de usuario.
