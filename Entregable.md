# Entregable # 1 – Arquitectura MVC

## 1. Identidad del Equipo
* **Nombre del equipo:** CSMJ
* **Logo:** 
<img width="1000" height="300" alt="CSMJ Logo" src="https://github.com/user-attachments/assets/6f1d6f0a-7294-41f9-a7de-13082a4f5895" />


## 2. Modelo Verbal Definitivo

**Proyecto:**
Desarrollo de "Code Academy", una plataforma web transaccional y segura para la comercialización y consumo de contenido educativo digital, específicamente cursos en video y libros electrónicos (eBooks).

**Modelo de Negocio:**
El sistema opera bajo un modelo B2C centralizado. A diferencia de un *marketplace* abierto (como Udemy), nuestra plataforma actúa como el único proveedor y curador del catálogo. Los administradores del sistema son los únicos autorizados para crear, publicar y gestionar el contenido digital, garantizando un estándar de calidad premium en todos los productos.

**Público Objetivo:**
Dirigido a estudiantes universitarios y profesionales de tecnología en Latinoamérica que buscan formación continua, especializada y en español, a través de formatos cortos (eBooks técnicos y cursos directos al grano) sin tener que pagar costosas suscripciones mensuales.

**Diferenciador (Propuesta de Valor):**
Nuestro diferenciador radica en la **curaduría estricta del contenido y la experiencia unificada**. Al ser dueños de todo el catálogo, ofrecemos un ecosistema cerrado y libre de "contenido basura". Además, la plataforma no solo vende el archivo, sino que incluye un visor/reproductor integrado que rastrea el progreso exacto del estudiante y emite certificados automáticos de finalización.

**Alcance del Sistema:**
El sistema permitirá el registro y autenticación de usuarios, navegación por un catálogo categorizado, simulación de un carrito de compras, y una pasarela de pago simulada. Una vez adquirido el producto, el sistema habilitará el consumo del contenido mediante un panel de estudiante protegido con límites de descarga (sistema anti-piratería) y seguimiento de progreso.

**Tipos de Contenido Comercializado:**
* **eBooks:** Archivos protegidos en formato PDF/ePub, con límite de descargas.
* **Cursos Digitales:** Contenido en video (MP4) visualizable únicamente dentro de la plataforma (no descargable por URL directa).

**Actores Involucrados:**
1. **Estudiante (Cliente):** Usuario final que explora el catálogo, realiza compras, consume el contenido, deja reseñas y descarga sus certificados.
2. **Administrador:** Personal interno de la plataforma encargado de gestionar el catálogo, subir los archivos físicos, crear cupones de descuento y revisar las métricas de ventas.
3. **Sistema:** Encargado de aplicar las reglas de negocio, validar la seguridad de las descargas, calcular precios/descuentos, trackear el progreso y proteger las rutas.

**Beneficio de la Propuesta:**
Proveer un entorno educativo digital seguro, de alta calidad y sin fricciones, que protege la propiedad intelectual de los creadores mediante la limitación de descargas y urls protegidas, a la vez que ofrece al cliente final una experiencia de aprendizaje fluida y gamificada con certificados.

## 3. Diagramas
### Diagrama de clases
*Nota: Este diagrama incluye la separación entre `DigitalProduct` (la vitrina), `DigitalContent` (los archivos físicos) y `ProductAccess` (control de descargas)*.
<img width="1021" height="1105" alt="class cursos drawio" src="https://github.com/user-attachments/assets/cc6ab52f-d534-46d6-a624-3c55ced3622e" />


### Diagrama de flujo
<img width="205" height="680" alt="flujo cursos drawio" src="https://github.com/user-attachments/assets/4dd59b03-007b-4d30-b6c5-412d1b16acaf" />


## 4. Diagrama de arquitectura
Diagrama de la arquitectura MVT del proyecto.
<img width="1157" height="375" alt="mvt cursos drawio" src="https://github.com/user-attachments/assets/4737d85f-2e1e-444a-bcb9-518a62b644e5" />

---

# Entregable # 2

## Modificación Diagramas 
### Diagrama de clases
<img width="2200" height="800" alt="clases actualizado" src="https://github.com/user-attachments/assets/a138fd85-2176-485f-82a9-ecd741cb0ace" />


### Diagrama de Arquitectura
<img width="2200" height="500" alt="arquitectura actualizado" src="https://github.com/user-attachments/assets/c8d86089-3127-481d-992f-24d1c01659bf" />

## Despliegue
### Frontend
https://code-academy-frontend-338552219192.us-east1.run.app

### Backend
https://code-academy-338552219192.us-east1.run.app

Ahí aparecerá NOT FOUND, directamente en el siguiente link se podrá ver en formato JSON los productos disponibles:

https://code-academy-338552219192.us-east1.run.app/api/products/

Nota: No fue posible usar el dominio gratuito .tk que recomendaste, ya que esa página está bajo demanda y aparentemente no funciona más.

### Base de Datos

Usamos Neon.Tech como base de datos PostgreSQL en nube.

<img width="1500" height="600" alt="image" src="https://github.com/user-attachments/assets/49be2e14-cf6a-438a-af5b-b3c2a718572e" />
