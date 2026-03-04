# Decisión sobre Certificados SSL y Dominio
- El sistema se despliega públicamente y debe servirse por **HTTPS** para:
  - proteger credenciales/sesiones y datos en tránsito,
  - evitar advertencias de seguridad en navegadores,
  - mantener una experiencia de acceso profesional (sin fricción para el usuario),
  - permitir integraciones modernas (cookies `Secure`, futuras rutas protegidas, etc.).
- El Gateway (reverse proxy) termina TLS y expone la aplicación al exterior.

Se ha decidido utilizar un dominio registrado [yovies4a.duckdns.org](https://yovies4a.duckdns.org/) para la obtención y validación de certificados SSL oficiales.

## Alternativas valoradas
- **Acceso por IP pública ([51.124.190.19](51.124.190.19)) + certificado autofirmado en el Gateway (Nginx)**
  - Pros
    - No requiere dominio ni configuración DNS.
    - Puede cifrar el tráfico técnicamente.
  - Contras
    - Los navegadores mostrarán advertencias (“conexión no privada”), generando desconfianza y fricción.
    - No ofrece confianza “de fábrica” (hay que instalar una CA propia o aceptar riesgo manualmente).
    - Complica el uso real por usuarios finales y pruebas externas (cada dispositivo/navegador avisa).

## Estado
Aceptada

## Justificación
- Un certificado autofirmado no está avalado por una autoridad oficial, lo que provoca que cualquier navegador muestre una pantalla roja de advertencia ("La conexión no es privada"). Obligar al usuario a aceptar un riesgo de seguridad para entrar es inaceptable.
- Las autoridades certificadoras oficiales, como Let's Encrypt, solo emiten certificados válidos para nombres de dominio registrados, nunca para direcciones IP desnudas.
- Al disponer del dominio yovies4a.duckdns.org, nuestro Gateway tiene la capacidad de solicitar y recibir un certificado oficial y gratuito de forma automatizada.

## Consecuencias
- **Positivas**
  - Acceso sin advertencias en navegadores (confianza automática) y experiencia más profesional.
  - Tráfico cifrado extremo a extremo hasta el Gateway, reduciendo riesgo de interceptación/manipulación.
  - Renovación automatizada de certificados (menos mantenimiento manual).

- **Negativas / costes**
  - Dependencia de la resolución DNS (si falla el dominio, afecta a la validación/renovación y al acceso).
  - Requiere configurar correctamente el mecanismo de validación (rutas HTTP de challenge o DNS challenge).
  - Hay que mantener actualizado el registro DNS dinámico.
