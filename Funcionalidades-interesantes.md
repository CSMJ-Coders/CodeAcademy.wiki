# Funcionalidades interesantes

La plataforma implementa medidas de negocio avanzadas que superan un CRUD tradicional:

1. **Descarga protegida de archivos (Seguridad)**
   * **Descripción:** Sistema que intercepta la petición, verifica en la base de datos si el usuario pagó la orden y solo entonces sirve el archivo mediante `FileResponse`.
   * **Archivo de implementación:** `[Ruta del archivo]` | **Línea de inicio:** `[Línea X]`

2. **Sistema Anti-piratería (Límite de descargas)**
   * **Descripción:** Funcionalidad que bloquea las descargas si el usuario supera el límite máximo permitido (ej. 5 veces), evitando que compartan la cuenta.
   * **Archivo de implementación:** `[Ruta del archivo]` | **Línea de inicio:** `[Línea X]`

3. **Acceso a Preview Gratuito (Marketing)**
   * **Descripción:** El sistema permite marcar ciertos contenidos con el flag `es_preview = True`, permitiendo a usuarios no registrados consumirlos como "muestra gratis".
   * **Archivo de implementación:** `[Ruta del archivo]` | **Línea de inicio:** `[Línea X]`

4. **Seguimiento de Progreso y Emisión de Certificados PDF**
   * **Descripción:** El sistema rastrea el porcentaje de consumo del usuario (qué videos ha marcado como vistos o qué capítulos del ebook ha descargado). Al alcanzar el 100% de progreso en un curso, el sistema genera automáticamente un certificado de finalización en PDF con el nombre del estudiante.
   * **Archivo de implementación:** `[Ruta del archivo, ej: consumo/services.py]` | **Línea de inicio:** `[Línea X]`

5. **Funcionalidades con ruta y línea de inicio**

### Enrutamiento principal

* **Admin Django (`/admin/`)** → `urls.py:23`
* **Prefijo API (`/api/`) para módulos principales** → `urls.py:24-26`

### Endpoints de autenticación (bajo `/api/auth/`)

* **Registro (`/api/auth/register/`)** → `urls.py:8`
* **Login (`/api/auth/login/`)** → `urls.py:9`
* **Logout (`/api/auth/logout/`)** → `urls.py:10`
* **Perfil (`/api/auth/profile/`)** → `urls.py:11`
* **Refresh de token (`/api/auth/token/refresh/`)** → `urls.py:12`

### Inicio de la lógica en vistas

* **RegisterView** → `views.py:24`
* **LoginView** → `views.py:48`
* **ProfileView** → `views.py:72`
* **LogoutView** → `views.py:92`

### Base del login por email

* **Campo email único** → `models.py:13`
* **USERNAME_FIELD = 'email'** → `models.py:34`

### Referencias en documentación

* **Crear superusuario (`createsuperuser`)** → `README.md:107`
* **URL del admin local** → `README.md:134`
