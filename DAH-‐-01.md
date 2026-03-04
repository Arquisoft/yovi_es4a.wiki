# Decisión sobre herramientas para diagramas
- El proyecto requiere diagramas (arquitectura, componentes, despliegue, flujos) como parte de la documentación.
- El equipo necesita una herramienta que permita:
  - Crear y modificar diagramas rápidamente
  - Colaborar sin una curva de aprendizaje elevada
  - Mantener los diagramas legibles y consistentes
  - Exportar/compartir los resultados fácilmente en el repositorio (p. ej., PNG/SVG/PDF)
- Se busca minimizar fricción en el equipo: no todos los miembros tienen la misma experiencia con herramientas “as-code”.

Se ha decidido usar la herramienta PlantUML para crear los diagramas de la documentación.

## Alternativas valoradas
- **draw.io (diagrams.net)**
  - Pros
    - Muy intuitiva: permite empezar sin conocimiento previo.
    - Edición visual rápida (drag & drop) y control total del layout.
    - Facilita diagramas “esquemáticos” y presentables sin pelearse con sintaxis.
    - Exportación sencilla (PNG/SVG/PDF) para incrustar en documentación.
  - Contras
    - Los cambios no siempre son “diff-friendly” en Git si se versiona el `.drawio` (XML).
    - Puede llevar más tiempo ajustar alineación/estilo manualmente si no hay convenciones.

## Estado
Reemplazada por [DAH - 02](https://github.com/Arquisoft/yovi_es4a/wiki/DAH-%E2%80%90-02)

## Justificación
- Se eligió PlantUML principalmente por su enfoque textual (“diagramas como código”):
  - facilita cambios incrementales y revisables en PR,
  - reduce el esfuerzo de mantenimiento cuando la arquitectura evoluciona,
  - y permite que el diagrama se genere a partir de una descripción estructurada.
- Además, era la herramienta mencionada en clase, lo que reducía incertidumbre sobre la adecuación académica.

## Consecuencias
- **Positivas**
  - Cambios de diagramas más fáciles de revisar y auditar (diff textual).
  - Posibilidad de aplicar convenciones y mantener consistencia global.
  - Menor dependencia de edición manual: el diagrama se deriva del “pseudo-código”.

- **Negativas / costes**
  - Mayor curva de aprendizaje para parte del equipo.
  - Más fricción para ajustes puramente visuales (layout), especialmente en diagramas complejos.
