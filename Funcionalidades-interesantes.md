### Descarga protegida de archivos (Seguridad)

**Descripción:** Sistema que intercepta la petición, verifica en la base de datos si el usuario pagó la orden y solo entonces sirve el archivo mediante FileResponse.  
**Archivo de implementación:** views.py  
**Línea de inicio:** 100

---

### Sistema Anti-piratería (Límite de descargas)

**Descripción:** Funcionalidad que bloquea las descargas si el usuario supera el límite máximo permitido (ej. 5 veces), evitando que compartan la cuenta.  
**Archivo de implementación:** views.py  
**Línea de inicio:** 113

---

### Acceso a Preview Gratuito (Marketing)

**Descripción:** El sistema permite marcar ciertos contenidos con el flag is_preview = True, permitiendo a usuarios no registrados consumirlos como muestra gratis.  
**Archivo de implementación:** models.py  
**Línea de inicio:** 153

---

### Seguimiento de Progreso y Emisión de Certificados PDF

**Descripción:** El sistema rastrea el porcentaje de consumo del usuario (qué videos ha marcado como vistos o qué capítulos del ebook ha descargado). Al alcanzar el 100% de progreso en un curso, el sistema genera automáticamente un certificado de finalización en PDF con el nombre del estudiante.  
**Archivo de implementación:** views.py y services.py  
**Línea de inicio:** 160 (flujo de progreso) y 10 (generación del PDF)