# Decisión sobre base de datos
- El sistema necesita persistencia para datos de usuario (p. ej., cuentas, progreso, configuración, estadísticas o historial de partidas).
- Se requiere una base de datos que:
  - Sea fácil de desplegar en el entorno del proyecto (Docker)
  - Se integre bien con el stack (frontend en React/TypeScript y backend en Rust)
  - Soporte evolución del modelo de datos sin alta fricción
  - Cubra las necesidades actuales sin sobrediseñar (estructura de datos relativamente simple)

Se ha decidido usar MongoDB como base de datos para almacenar la información persistente de usuarios (y datos asociados al usuario que requiera el sistema).

## Alternativas valoradas
- **MySQL / bases relacionales**
  - Pros
    - Esquema fuerte e integridad referencial (útil si crecen relaciones y reglas de consistencia).
    - Consultas complejas y agregaciones típicamente más directas.
    - Herramientas maduras para migraciones y gestión de esquema.
  - Contras
    - Mayor fricción inicial si el modelo cambia con frecuencia (diseño de tablas + migraciones).
    - Mapeo objeto-relacional y DTOs puede requerir más capa de adaptación.
    - Puede ser “más de lo necesario” para estructuras simples de usuario y evolución rápida.


## Estado
Aceptada

## Justificación
- El modelo documental de MongoDB se adapta bien a datos de usuario con estructura natural en documentos (perfil, preferencias, progreso, etc.), evitando sobrediseñar un esquema relacional para necesidades actuales.
- La compatibilidad con flujos JSON-like simplifica el intercambio de datos y reduce fricción entre capas (frontend/backends/DTOs).
- En el backend, mapear documentos a estructuras tipadas (Rust) permite mantener control y validación de los datos desde el código, minimizando errores por entradas inválidas.
- El despliegue mediante Docker es directo y reduce coste de configuración, facilitando entornos reproducibles para todo el equipo.

## Consecuencias
- **Positivas**
  - Mayor rapidez para iterar en el modelo de datos durante el desarrollo.
  - Despliegue local y en entornos de prueba más simple con Docker.
  - Menos fricción al persistir estructuras tipo “perfil de usuario” y configuraciones.

- **Negativas / costes**
  - Riesgo de inconsistencias de esquema si no se imponen validaciones (a nivel de aplicación o con validación de colecciones).
  - Si en el futuro aparecen relaciones complejas (p. ej., analítica avanzada o joins intensivos), podría ser menos conveniente que una relacional.
  - Cambios de modelo pueden requerir gestionar compatibilidad con documentos antiguos (migraciones “soft” o transformaciones).
