# Decisión sobre base de datos
Utilizar una base de datos para almacenar datos de los usuarios. Se ha decidido usar MongoDB.

# Alternativas valoradas
MySQL o cualquiera relacional.

# Estado
Aceptada

***

# Justificación
* MongoDB almacena documentos en formato BSON (una variante de JSON), lo que facilita la fluidez de datos con REact y TypeScript.
* Seguridad de tipos de datos, se puede convertir un documento de la DB en una struct de Rust con una sola línea de código, garantizando que los datos sean válidos.
* Facilidad de despliegue, con Docker, levantar una instancia de MongoDB es muy rápido, por lo que es muy fácil añadir requisitos al proyecto. Frente otras bases de datos es más flexible ya que no necesita de migraciones.
* Esta base de datos es útil para estructuras no muy complejas, como la nuestra para un juego web.

# Consecuencias
Esperamos que nos facilite el trabajo al ser tan flexible, para este trabajo no se necesita de una estructura de base de datos muy compleja.