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

4. **Panel de Instructor y Control de Acceso**
   * **Descripción:** Dashboard especializado para usuarios con rol `es_instructor=True`. Permite gestionar productos, ver estadísticas y controlar accesos.
   * **Archivo de implementación:** `[Ruta del archivo]` | **Línea de inicio:** `[Línea X]`