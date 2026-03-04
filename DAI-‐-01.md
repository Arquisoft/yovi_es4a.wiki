# Decisión sobre framework para IU
- El módulo web es una SPA en React y necesita un framework de UI para:
  - Acelerar el desarrollo (componentes reutilizables y consistentes)
  - Mantener coherencia visual en todas las vistas
  - Facilitar accesibilidad y patrones de interacción comunes
  - Reducir esfuerzo de mantenimiento y estilos ad-hoc
  - Permitir que varios miembros del equipo trabajen en paralelo con menos fricción
- Además, buscamos una estética moderna y “limpia” alineada con el estilo visual del proyecto.
- Por tanto, se ha decidido implementar el framework _Ant Design_.

## Alternativas valoradas
- **Material UI**
  - Pros
    - Componentes muy maduros y ecosistema amplio.
    - Buen soporte de accesibilidad y theming.
  - Contras
    - Estética/material no se ajusta tan bien a la identidad visual buscada.
    - Puede implicar más esfuerzo de personalización para acercarlo al estilo deseado.

- **Tailwind CSS**
  - Pros
    - Alto control visual y personalización completa.
    - Permite un diseño muy “a medida”.
  - Contras
    - No es una librería de componentes: requiere construir y mantener componentes (botones, modales, formularios, etc.).
    - Aumenta el coste de consistencia y accesibilidad (más trabajo manual).
    - Mayor riesgo de duplicación de estilos y decisiones dispersas.

- **Bootstrap**
  - Pros
    - Curva de aprendizaje baja y componentes básicos disponibles.
    - Rápido para prototipado.
  - Contras
    - Menor alineación con la estética deseada.
    - Componentes e integración en React menos “naturales” que alternativas centradas en React.

## Estado
Aceptada

## Justificación
- La elección prioriza productividad y consistencia visual: Ant Design ofrece un conjunto amplio de componentes listos para usar en React, reduciendo tiempo de desarrollo y evitando estilos ad-hoc.
- El estilo visual de Ant Design encaja con la identidad buscada por el equipo y se adapta bien a una aplicación con múltiples vistas y elementos interactivos.
- La documentación y el soporte para React facilitan la adopción por el equipo y la evolución del frontend.
- El soporte de i18n en componentes reduce fricción si en el futuro se amplía la internacionalización.
- [Documentación de la página](https://ant.design/docs/react/introduce/).

## Consecuencias
- **Positivas**
  - Mayor velocidad de desarrollo gracias a componentes reutilizables y consistentes.
  - UI más uniforme entre vistas y menor riesgo de “divergencias” visuales.
  - Menor carga de mantenimiento: menos CSS propio y menos patrones reinventados.
  - Base preparada para i18n si se requiere.

- **Negativas / costes**
  - Dependencia del framework y su forma de hacer UI (lock-in parcial).
  - Necesidad de definir reglas de uso (qué componentes usar y cómo) para evitar inconsistencias.
  - Personalización avanzada requiere acordar y documentar tokens/tema para no “pelearse” con estilos.
