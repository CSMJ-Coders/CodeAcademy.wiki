# Reglas de programación

Las siguientes reglas son esenciales para el desarrollo del proyecto en Django. Si un commit no sigue estas reglas, el arquitecto podrá revertirlo a versiones anteriores.

## Reglas para Rutas
* Toda ruta debe estar obligatoriamente asociada a un View.

## Reglas para Vistas (Views)
* Toda vista debe extender del template `base.html`.
* Las vistas de la sección de administrador no deben compartirse ni ser las mismas que las vistas del usuario final.

## Reglas para Modelos
* Se debe utilizar el sistema "migrations" de Django para llevar el registro de cambios del SQL.
* Cada asociación (línea) en el diagrama de clases debe convertirse en dos funciones (propiedades dinámicas) en las clases relacionadas.

## Reglas para Templates y Recursos
* Todos los templates desarrollados deben ser HTML.
* Todos los textos del proyecto deben ir en la ruta `resources/lang/*`.