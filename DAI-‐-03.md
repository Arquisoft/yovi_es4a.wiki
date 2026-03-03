# Decisión sobre la Paleta de colores de la Interfaz
- La interfaz necesita una paleta de colores coherente, reconocible y usable para:
  - diferenciar rápidamente elementos (jugador humano vs bot, estados, acciones),
  - mantener consistencia visual en todas las vistas,
  - garantizar accesibilidad (contraste suficiente y legibilidad),
  - evitar problemas para usuarios con daltonismo.
- Además, se buscaba una referencia estética clara relacionada con el concepto “dos entidades/roles”.

# Alternativas valoradas
- Paleta de colores ya definida (Rojo y Azul)

# Estado
Aceptada

***

# Justificación
- Identidad y narrativa: la combinación azul/naranja refuerza el concepto de “dos entidades” (humano vs bot / dos jugadores), alineándose con la inspiración en el juego 'Fireboy & Watergirl'.
- Complementariedad y contraste: azul y naranja son colores complementarios, lo que ayuda a que haya separación clara entre elementos sin depender solo de texto.
- Accesibilidad (contraste): la complementariedad facilita mantener contrastes suficientes entre elementos interactivos y fondo, reduciendo riesgos de legibilidad.
- Daltonismo: se ha verificado que usuarios con formas comunes de daltonismo pueden distinguir ambos colores, por lo que no se basa la información crítica en tonos indistinguibles.

# Consecuencias
- **Positivas**
  - Interfaz más reconocible y coherente.
  - Mejor diferenciación de roles (humano vs bot) en el tablero y estados.
  - Menos riesgo de confusión visual gracias a contraste natural entre ambos.
  - Mejora de accesibilidad al evitar combinaciones problemáticas y al verificar daltonismo.

- **Negativas / costes**
  - Hay que definir reglas de uso (cuándo usar azul vs naranja) para evitar sobrecargar la UI.
  - Es necesario vigilar contraste real en casos concretos (texto sobre fondos coloreados, botones deshabilitados).
