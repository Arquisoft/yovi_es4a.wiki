# Decisión sobre la Estructura de la Interfaz
- La aplicación web es una SPA (React) con varias pantallas diferenciadas (p.ej., bienvenida, home, partida HvB). Cada pantalla tiene:
  - lógica de navegación (router),
  - llamadas a API,
  - estado propio (ej. tamaño, bot, turno, YEN),
  - y composición de componentes (tablero, paneles, botones).
- Se requiere que el frontend sea fácil de evolucionar (nuevas pantallas, autenticación, HvH, estadísticas), mantenible en equipo y con tests.

## Alternativas valoradas
- Todo en un único fichero (p. ej. App.tsx con toda la lógica y UI)
- Pros
  - Menos archivos, “todo a mano” en un solo sitio.
  - Arranque rápido para prototipo muy pequeño.
- Contras
  - Aumenta la complejidad: un único archivo mezcla navegación, estado, API y UI.
  - Empeora la colaboración: más conflictos de Git al trabajar varios miembros sobre el mismo archivo.
  - Dificulta testear: para testear una parte hay que “arrastrar” dependencias del resto.
  - Escalabilidad limitada: añadir nuevas vistas y flujos (auth, estadísticas) hace que el archivo crezca y sea difícil de entender.

## Estado
Aceptada

## Justificación
- Principio de responsabilidad única (SRP): cada vista representa un flujo/caso de uso y concentra solo lo necesario para ese contexto.
- Evolución del producto: la aplicación tiene roadmap (auth, HvH, estadísticas). Con vistas separadas, añadir rutas o pantallas no degrada la legibilidad del resto.
- Trabajo en equipo: reduce conflictos en Git y permite paralelizar tareas (una persona en Home, otra en GameHvB, otra en Bienvenida).
- Testabilidad y calidad: facilita unit tests por vista/componente y reduce dependencias cruzadas.
- Alineación con arquitectura SPA: una vista por ruta hace el diseño natural y consistente con React Router.

## Consecuencias
- **Positivas**
  - Código más mantenible, más fácil de entender por nuevos miembros.
  - Cambios más locales (menor riesgo de romper otras pantallas).
  - Menos conflictos de merge y mejor paralelización.
  - Tests más simples y rápidos (aislamiento de vistas y componentes).
  - Facilita reutilización (ej. Board.tsx) y separación de capas (api/gamey.ts).

- **Negativas / costes**
  - Mayor número de ficheros y necesidad de navegación entre ellos.
  - Se necesita una convención clara (estructura de carpetas, naming, dónde va la lógica de API, etc.).
  - Puede aparecer duplicación si no se extraen componentes comunes a tiempo (mitigación: refactor hacia componentes o “feature slices” si crece).

***

## Wireframe
Se ha creado un wireframe para utilizar como base del diseño de vistas de la aplicación:
![wireframe](https://github.com/user-attachments/assets/3854f86a-6f67-4fcb-8836-dde9b0fc3828)

