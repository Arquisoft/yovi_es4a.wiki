# Decisión sobre Certificados SSL y Dominio

Utilizar un dominio registrado (yovies4a.duckdns.org) para la obtención y validación de certificados SSL oficiales.

## Alternativas valoradas

Acceder directamente a través de la IP pública (51.124.190.19) cifrando el tráfico (HTTPS) con un certificado autofirmado en nuestro Gateway (Nginx).

## Estado

Aceptada

## Justificación

* Un certificado autofirmado no está avalado por una autoridad oficial, lo que provoca que cualquier navegador muestre una pantalla roja de advertencia ("La conexión no es privada"). Obligar al usuario a aceptar un riesgo de seguridad para entrar es inaceptable.

* Las autoridades certificadoras oficiales, como Let's Encrypt, solo emiten certificados válidos para nombres de dominio registrados, nunca para direcciones IP desnudas.

* Al disponer del dominio yovies4a.duckdns.org, nuestro Gateway tiene la capacidad de solicitar y recibir un certificado oficial y gratuito de forma automatizada.

## Consecuencias

El navegador confiará plenamente en nuestro sitio y mostrará el "candado verde" de forma transparente y profesional, garantizando a los usuarios finales que nadie puede interceptar ni manipular los datos de la aplicación.