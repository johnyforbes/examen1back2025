# Examen1Back2

## Descripción del proyecto
Este proyecto es una API backend desarrollada con Spring Boot y Maven, orientada a la gestión de cursos, docentes y usuarios. Utiliza JPA para la persistencia y MySQL como base de datos principal.

## Cambios y errores corregidos

1. **Migración de Gradle a Maven**
   - Se eliminaron los archivos y carpetas de Gradle (`build.gradle`, `settings.gradle`, `gradlew`, `gradlew.bat`, `gradle/`).
   - Se creó el archivo `pom.xml` con las dependencias necesarias para Spring Boot, JPA, MySQL y pruebas.
   - *Solución:* Ahora el proyecto se compila y ejecuta con Maven.

2. **Configuración de conexión a base de datos**
   - Se documentó y configuró el archivo `application.properties` para conectar con MySQL.
   - *Solución:* Se especificó la URL, usuario, contraseña y dialecto de Hibernate para MySQL.

3. **Estructura y dependencias**
   - Se revisó la estructura del proyecto y los modelos principales (`Curso`, `Docente`, `Usuario`, `TipoUsuario`).
   - *Solución:* Se aseguraron las anotaciones y relaciones JPA.

## Guía paso a paso para conectar la base de datos

1. Instala MySQL y crea una base de datos llamada `develop_db`.
2. En el archivo `src/main/resources/application.properties`, configura:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/develop_db
   spring.datasource.username=TU_USUARIO
   spring.datasource.password=TU_CONTRASEÑA
   spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
   ```
3. Asegúrate de que el usuario y contraseña sean correctos y tengan permisos sobre la base de datos.
4. Compila el proyecto con:
   ```sh
   mvn clean install
   ```
5. Ejecuta la aplicación con:
   ```sh
   mvn spring-boot:run
   ```
6. Verifica en la consola que la conexión se realiza correctamente y que las tablas se crean automáticamente.

## Recomendaciones para evitar errores similares
- Elimina archivos y carpetas de sistemas de construcción que no uses (Gradle/Maven) para evitar conflictos.
- Documenta siempre la configuración de la base de datos en el README y en el archivo de propiedades.
- Usa versiones compatibles de Java y dependencias (en este caso Java 11 y Spring Boot 2.7.5).
- Verifica las relaciones entre entidades JPA y las anotaciones para evitar errores de persistencia.
- Realiza pruebas de compilación y ejecución tras cada cambio importante en la configuración.

---

Si tienes dudas o necesitas agregar nuevas dependencias, edita el archivo `pom.xml`. Para cualquier configuración adicional, utiliza el archivo `application.properties`.
