# Reglas de programación

Cualquier *commit* que viole estas reglas arquitectónicas y de infraestructura será revertido inmediatamente.

## Reglas de Infraestructura (Docker)
* **Prohibido el desarrollo local fuera de Docker:** Todos los miembros del equipo deben levantar el proyecto usando `docker-compose up --build`. Está prohibido instalar dependencias localmente con `pip` o correr la base de datos fuera de su contenedor.
* **Gestión de Dependencias:** Cualquier nueva librería debe agregarse al `requirements.txt` y se debe reconstruir la imagen de Docker. No se aceptarán commits donde el contenedor falle al levantarse.

## Reglas de Modelos y Tipos de Datos
* **Prohibido usar Float para dinero:** Todo precio, descuento o total debe utilizar obligatoriamente `DecimalField` para evitar errores de precisión.
* **Sistema de Usuarios:** Extender obligatoriamente de `AbstractUser` de Django.
* **Separación de Contenido:** Los archivos digitales (PDF, MP4) deben guardarse en un modelo separado (`ContenidoDigital`) para tener control granular.

## Reglas de Seguridad y Variables de Entorno
* **Archivos `.env`:** Toda credencial, llaves secretas o variables de Docker (como `POSTGRES_PASSWORD`) deben ir en un archivo `.env` (ignorado en git) y NUNCA exponerse en el código fuente.
* **Protección de Archivos:** Los archivos físicos NUNCA deben servirse a través de una URL pública directa. Deben servirse mediante vistas protegidas.

## Reglas de Arquitectura (SOLID)
* **Responsabilidad Única (SRP):** La lógica de negocio pesada debe encapsularse en clases `Service` (ej. en `services.py`).
* **Consultas a BD:** Las consultas complejas deben aislarse usando el patrón *Repository* en archivos `repositories.py`.