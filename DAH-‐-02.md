# Decisión sobre herramientas para diagramas
- El proyecto requiere diagramas (arquitectura, componentes, despliegue, flujos) como parte de la documentación.
- El equipo necesita una herramienta que permita:
  - Crear y modificar diagramas rápidamente
  - Colaborar sin una curva de aprendizaje elevada
  - Mantener los diagramas legibles y consistentes
  - Exportar/compartir los resultados fácilmente en el repositorio (p. ej., PNG/SVG/PDF).
- Se busca minimizar fricción en el equipo: no todos los miembros tienen la misma experiencia con herramientas “as-code”.

Se ha decidido cambiar la herramienta de diagramas a draw.io

## Alternativas valoradas
- **PlantUML**
  - Pros
    - Diagramas como código: cambios más fáciles de revisar en PR (diff textual).
    - Repetibilidad y consistencia si se define una convención.
    - Bueno para automatizar generación de diagramas (CI, documentación).
  - Contras
    - Curva de aprendizaje mayor: requiere manejar sintaxis y herramientas.
    - Menor flexibilidad visual inmediata; el layout depende del renderizador.
    - Puede aumentar fricción si el equipo no está acostumbrado.

## Estado
Aceptada

## Justificación
- draw.io reduce la barrera de entrada y facilita que cualquier miembro del equipo pueda crear/editar diagramas sin formación previa.
- La libertad de posicionamiento y el enfoque visual permiten representar componentes y relaciones de forma más clara y “esquemática”, alineándose con el objetivo principal de la documentación: comunicar la arquitectura de manera rápida y comprensible.
- El coste de edición manual se considera aceptable dado el beneficio en claridad visual y adopción por el equipo.

## Consecuencias
- **Positivas**
  - Menor curva de aprendizaje y mayor participación del equipo en documentación.
  - Diagramas más visuales y fáciles de “leer de un vistazo”.
  - Edición rápida para cambios estructurales o de layout.

- **Negativas / costes**
  - Los ficheros fuente de draw.io pueden ser menos amigables para revisiones en Git (diffs poco legibles).
  - Es necesario definir una convención mínima (estilos, tamaños, nombres) para mantener coherencia entre diagramas.
