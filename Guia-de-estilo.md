# Guía de estilo de programación

Para garantizar que el código sea profesional y consistente, seguimos estas reglas:

* **Estándar base:** Convenciones PEP 8 para Python.
* **Nomenclatura de Modelos:** Uso de `CamelCase` para clases y `snake_case` para variables y funciones.
* **Definición de Estados y Tipos:** Se debe utilizar siempre la clase `TextChoices` de Django (ej. `class EstadoProducto(models.TextChoices)`) para evitar errores tipográficos en los estados.
* **Autoría:** Cada archivo debe incluir el nombre del autor en la parte superior.
* **Ejecución de pruebas:** Cualquier formateo de código, test o linting debe ejecutarse obligatoriamente dentro del contenedor web usando `docker-compose exec web [comando]`.