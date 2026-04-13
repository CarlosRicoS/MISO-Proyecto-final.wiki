## Retrospectiva

### Lo que salió bien

- Excelente comunicación entre todos los miembros del equipo.
- La automatización DevOps ayudó enormemente en el desarrollo de las actividades.
- Se finalizó con todas las funcionalidades esperadas en el sprint 1 sin ningún retraso.
- El code coverage de cada uno de los componentes superó el 60%, que era el esperado para este primer sprint.

### Lo que salió mal

- Muchas veces el despliegue de los servicios backend no funcionaron por validación de CORS.
- Hubo un pequeño retrabajo en el servicio del backend para obtener la información de las propiedades disponibles a reservar.
- No todos los servicios de backend estaban disponibles para ser consumidos por el frontend, por lo que los desarrollos tenían cierto grado de incertidumbre en su correcto funcionamiento al momento de la integración.

### Acciones de mejora

- Validación constante de CORS cuando se agreguen nuevos componentes backend.
- Optimización de índices y queries en base de datos para mejorar tiempos de respuesta en las consultas de las propiedades.
- Mejorar flujos de automatización para que tomen menos tiempo y sean más granulares (Build, Test, Deploy).
- Seguir mejorando el code coverage de cada uno de los proyectos hasta cumplir con la meta mínima del 80%.
- Seguir aumentando la cantidad de pruebas e2e cubriendo todos los posibles flujos.
