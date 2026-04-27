## Retrospectiva Sprint 2

### Logros y Fortalezas (Lo que salió bien)
- Incremento de Velocity y Capacidad de Entrega: A pesar de haber asumido una carga superior de story points en comparación con ciclos anteriores, se logró el cumplimiento del 100% del sprint backlog sin desviaciones en el cronograma.

- Colaboración y Sincronización Técnica: Se destaca la resolución exitosa de funcionalidades críticas que requirieron la intervención coordinada de cuatro integrantes. Este enfoque de "swarming" permitió mitigar cuellos de botella y asegurar la integridad de la implementación.

- Solidez en el Aseguramiento de Calidad (QA): Se alcanzó una cobertura integral mediante la ejecución exitosa de pruebas unitarias, de extremo a extremo (E2E) y validaciones manuales, garantizando que el incremento de velocidad no comprometiera la estabilidad del sistema.

- Eficiencia en el Despliegue: La madurez de los flujos de automatización DevOps continuó facilitando entregas predecibles y consistentes.

### Desafíos y Lecciones Aprendidas (Lo que salió mal / Retos)
- Curva de Aprendizaje en Notificaciones Push: Se identificaron omisiones técnicas en el diseño inicial de las notificaciones. Esto se atribuye a la falta de antecedentes técnicos en el equipo sobre esta tecnología específica, lo que generó un proceso de descubrimiento sobre la marcha.

- Limitaciones en Pruebas de Accesibilidad: Aunque la lógica de negocio y funcional es robusta, se detectó que los estándares de accesibilidad no fueron validados con el mismo rigor que las pruebas funcionales, representando una oportunidad de mejora en la experiencia de usuario inclusiva.

### Plan de Acción (Acciones de mejora)
- Investigación Técnica Previa (Spikes): Para futuras implementaciones de tecnologías desconocidas (como fue el caso de las notificaciones push), se propone realizar un spike técnico previo para definir requerimientos y restricciones antes de la estimación del sprint.

- Integración de Auditorías de Accesibilidad: Incorporar herramientas de validación automática (como Axe o Lighthouse) y manual en la definición de "Done" (DoD) para garantizar el cumplimiento de estándares mínimos de accesibilidad.

- Mantenimiento de Estándares de Pruebas: Sostener la meta de cobertura de código por encima del 80% y continuar expandiendo la suite de pruebas E2E para cubrir casos de borde complejos.

- Optimización de Infraestructura: Continuar con la validación de políticas CORS y la optimización de consultas en base de datos para mantener los tiempos de respuesta dentro de los SLAs definidos.
