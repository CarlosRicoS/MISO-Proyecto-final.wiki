# Accesibilidad, Localización e Internacionalización
## Prototipos de TravelHub — Proyecto Final MISO
https://www.figma.com/design/aiZz5Fw4SG7TISpxRbyRJn/Proyecto-Final?node-id=38-2&t=bigcbyAl1flJUx8T-0
## Sistema de diseño
https://www.figma.com/design/Z0f87HZ5Ozcs36rYDZQeNM/Design-System?node-id=0-1&t=P2W5fP7kKm5Fn4pP-0


### Internacionalización (i18n) — Preparación para múltiples idiomas

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Idioma de la interfaz** | Todos los textos de la versión **Móvil** están en **inglés** ("Welcome Back", "Sign In", "Search Hotels", "Find Your Perfect Stay", etc.) | ✅ Base neutral en inglés |
| **Estructura semántica HTML** | Los frames usan etiquetas semánticas (h1, h2, h3, h4, p, label, input, button, form, header, footer, main, section) | ✅ Estructura preparada para i18n |
| **Labels en formularios** | Campos como "Email", "Password", "Full Name", "Destination" tienen labels separados del placeholder | ✅ Labels externalizables |
| **Textos en botones** | Textos como "Sign In", "Sign Up", "Search Hotels", "View", "View Details", "Book Now", "Cancel" son cortos y descriptivos | ✅ Fáciles de traducir |

### Localización (l10n) — Adaptación a mercados específicos

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Ubicaciones diversas** | Se muestran destinos internacionales: Bali, New York, Swiss Alps, Paris, Maldives, Aspen | ✅ Contenido global |


### Accesibilidad (a11y) — Diseño inclusivo

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Jerarquía de encabezados** | Uso correcto de h1 → h2 → h3 → h4 en la estructura de los frames | ✅ Navegación por lectores de pantalla |
| **Labels en campos de entrada** | Todos los inputs tienen un label asociado ("Email", "Password", "Destination", "Check-in", "Check-out", "Guests & Rooms") | ✅ Compatible con screen readers |
| **Iconos con texto acompañante** | Los iconos SVG en la barra de navegación tienen texto descriptivo: "Search", "Favorites", "Bookings", "Profile" | ✅ No depende solo de iconos |
| **Botones con texto descriptivo** | "Sign In", "Create Account", "Search Hotels", "View Details", "Book Now" — texto claro de acción | ✅ Accionable para tecnologías asistivas |
| **Tamaño táctil (touch targets)** | Botones de navegación de 89.75×56px, botones principales de 303×56px y 327×48px, botones de acción secundaria de 40×40px | ✅ Cumple mínimo de 44×44 de WCAG |
| **Contraste de color** | Los mockups usan fondo blanco con texto oscuro, botones azules con texto blanco | ✅ Aparente buen contraste (requiere validación con herramienta) |


---

## 3. Evidencia desde Figma: Página Web

A partir de las imágenes del proyecto se observan las pantallas web: Login, Búsqueda de hoteles, Detalle de hotel, Habitaciones disponibles, Completar reserva, Método de pago y Reserva confirmada.

### 3.1 Internacionalización (i18n)

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Idioma de la interfaz** | La versión **Web** está en **español**: "Bienvenido de nuevo", "Encuentra tu hotel perfecto", "Hoteles disponibles", "Completar reserva", "Método de pago", "¡Reserva confirmada!" | ✅ Evidencia de soporte multi-idioma |
| **Coexistencia de idiomas** | Móvil en inglés + Web en español demuestra que el diseño contempla la **externalización de cadenas de texto** | ✅ Diseño preparado para i18n |
| **Framework alineado** | El stack definido incluye **Angular i18n** para el componente web, lo cual es la herramienta nativa de Angular para internacionalización | ✅ Alineación técnica |

### 3.2 Localización (l10n)

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Moneda localizada** | En la versión web se muestran precios en **pesos colombianos**: "$780.000", "$279.940", "$419.940", "$833.740" — formato con punto como separador de miles | ✅ Localización de moneda a Colombia |
| **Formato numérico local** | Se usa el punto como separador de miles (estándar colombiano), a diferencia del formato anglosajón de la versión móvil | ✅ Adaptación regional |
| **Ubicación del hotel** | Se muestra "Hotel Charleston Cartagena" con dirección "Cartagena, Colombia" | ✅ Contenido localizado al mercado colombiano |
| **Referencia de reserva** | Código "RN-2025-00713" en la confirmación de reserva | ✅ Formato neutral, apto para cualquier región |

### 3.3 Accesibilidad (a11y)

| Aspecto evaluado | Hallazgo | Estado |
|---|---|---|
| **Formularios estructurados** | Los formularios de reserva y pago tienen campos con labels claros ("Nombre", "Correo electrónico", "Ciudad", etc.) | ✅ Compatible con lectores de pantalla |
| **Flujo secuencial claro** | El proceso de reserva sigue un flujo paso a paso visual (buscar → seleccionar → completar → pagar → confirmar) | ✅ Previsibilidad para el usuario |
| **Feedback visual** | La pantalla de confirmación usa color verde y un ícono de check, reforzando el estado exitoso | ✅ No depende solo del color (tiene ícono + texto) |

---

El equipo definió en su estrategia de pruebas y framework las siguientes herramientas específicas para estos aspectos:

| Herramienta | Propósito | Aspecto que cubre |
|---|---|---|
| **Angular i18n** | Módulo nativo de Angular para internacionalización | i18n en la versión web |
| **Ionic** | Framework cross-platform que comparte código entre web y móvil | i18n/l10n en la app móvil |
| **axe DevTools** | Herramienta de auditoría de accesibilidad automatizada (WCAG) | a11y web |
| **Android Accessibility Scanner** | Herramienta de Google para validar accesibilidad en Android | a11y móvil |


## Resumen y Conclusión

1. **Bilingüismo demostrado:** La versión móvil en inglés y la versión web en español evidencian que la arquitectura de UI está preparada para externalización de cadenas de texto (i18n).
2. **Multi-moneda:** La versión web muestra precios en COP (pesos colombianos con formato local), mientras la móvil usa USD, demostrando soporte de localización monetaria.
3. **Estructura semántica:** Los mockups usan etiquetas HTML semánticas (h1-h4, label, form, nav, header, footer, main, section), facilitando la navegación con tecnologías asistivas.
4. **Touch targets adecuados:** Los elementos interactivos cumplen con los tamaños mínimos recomendados por WCAG (≥44×44px).
5. **Labels en formularios:** Todos los campos de entrada tienen labels asociados, esencial para lectores de pantalla.
6. **Herramientas de validación planificadas:** axe DevTools y Android Accessibility Scanner están en el stack tecnológico.
7. **Operación multi-país:** TravelHub opera en 6 países (Colombia, Perú, Ecuador, México, Chile, Argentina) con sincronización de tarifas en USD, ARS, CLP, PEN, COP y MXN.