# Gestión de Estudiantes — Spring Boot + JPA/Hibernate + MySQL

CRUD completo de la entidad Estudiante usando Spring Boot 3.2.x, Spring Data JPA, Hibernate como ORM y MySQL como base de datos. Incluye validaciones con Bean Validation y vistas con Thymeleaf.

**Estudiante:** Mauricio Calderón  
**Universidad de Santander (UDES)**  
**Programación Web — Unidad 8 / Post-Contenido 1**


## Configuración de MySQL

### 1. Crear base de datos y usuario

```sql
CREATE DATABASE estudiantesdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'apppass';
GRANT ALL PRIVILEGES ON estudiantesdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

### 2. Verificar application.properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/estudiantesdb?useSSL=false&serverTimezone=UTC
spring.datasource.username=appuser
spring.datasource.password=apppass
spring.jpa.hibernate.ddl-auto=update
```

> Hibernate crea la tabla `estudiantes` automáticamente al arrancar.



# Ejecutar (MySQL debe estar corriendo)
mvn spring-boot:run

# Abrir en el navegador
# http://localhost:8080/estudiantes
```

---

## Funcionalidades CRUD

| Acción | Método | Ruta |
|--------|--------|------|
| Listar estudiantes | GET | `/estudiantes` |
| Formulario nuevo | GET | `/estudiantes/nuevo` |
| Guardar (crear/editar) | POST | `/estudiantes/guardar` |
| Formulario editar | GET | `/estudiantes/editar/{id}` |
| Confirmar eliminar | GET | `/estudiantes/eliminar/{id}` |
| Ejecutar eliminación | POST | `/estudiantes/eliminar/{id}` |

### Validaciones activas
- Nombre: obligatorio, 2–100 caracteres
- Apellido: obligatorio
- Correo: obligatorio, formato email válido, único en BD
- Carrera: obligatoria

---

## Verificar en MySQL

```sql
USE estudiantesdb;
SHOW TABLES;              -- debe mostrar 'estudiantes'
SELECT * FROM estudiantes; -- muestra todos los registros
```

---

## Capturas de Pantalla
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

## Tecnologías Usadas

- **Spring Boot 3.2.5**
- **Spring Data JPA + Hibernate** (ORM)
- **MySQL 8.x** (base de datos)
- **Thymeleaf** (motor de plantillas)
- **Bean Validation** (@NotBlank, @Email, @Size)
- **Java 21 / Maven**
