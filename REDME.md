# **Liter-Alura**

# **Descripción**

Liter-Alura es una aplicación Java que permite gestionar libros y autores utilizando JPA (Java Persistence API) con Hibernate y una base de datos PostgreSQL. La aplicación ofrece diversas funcionalidades para buscar y listar libros y autores, así como obtener estadísticas y datos curiosos.

# **Funcionalidades**

* Buscar libro por título y/o autor (y agregar a base propia)
* Buscar por nombre Autor en el repositorio
* Listar libros registrados
* Listar autores registrados
* Listar autores vivos en un determinado año
* Listar libros por idioma
* Estadísticas basadas en API
* Estadísticas basadas en repositorio
* Datos curiosos con años


# **Configurar la base de datos:**

Asegúrate de tener PostgreSQL instalado y ejecutándose. Crea una base de datos para la aplicación.

CREATE DATABASE liter_alura;
Configurar las propiedades de la aplicación:
Edita el archivo src/main/resources/application.properties con los detalles de tu base de datos

spring.datasource.url=jdbc:postgresql://localhost:5432/liter_alura
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
Construir y ejecutar la aplicación:
mvn clean install
mvn spring-boot:run

# **Uso**

Al ejecutar la aplicación, se mostrará un menú en la consola con las siguientes opciones:

Bienvenidos a Liter-Alura

1 - Buscar libro por título y/o autor (y agregar a base propia)
2 - Buscar por nombre Autor en Repo
3 - Listar libros registrados
4 - Listar autores registrados
5 - Listar autores vivos en un determinado año
6 - Listar libros por idioma
7 - Estadísticas (API)
8 - Estadísticas (Repo)
9 - Datos curiosos con años

0 - Salir

## **Ejemplos de uso**

Buscar libro por título: Ingresa la opción 1 y proporciona el título o parte del título del libro. Si se encuentran resultados, se agregarán a la base de datos.

Buscar autor por nombre: Ingresa la opción 2 y proporciona el nombre del autor. Se mostrarán los autores que coincidan con la búsqueda.

Listar libros registrados: Ingresa la opción 3 para listar todos los libros en la base de datos.

Listar autores registrados: Ingresa la opción 4 para listar todos los autores en la base de datos.

Listar autores vivos en un determinado año: Ingresa la opción 5 y proporciona el año. Se mostrarán los autores que estaban vivos en ese año.

Listar libros por idioma: Ingresa la opción 6 y selecciona el idioma deseado.

Mostrar estadísticas: Ingresa la opción 7 para mostrar estadísticas basadas en los datos de la API o la opción 8 para estadísticas basadas en el repositorio.

Mostrar datos curiosos: Ingresa la opción 9 para mostrar datos curiosos, como el autor más longevo.
