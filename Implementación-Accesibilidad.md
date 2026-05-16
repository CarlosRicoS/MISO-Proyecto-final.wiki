Se realiza implementación de Accesibilidad en las aplicaciones de portal web y portal hoteles con la herramienta de Axe así como de pruebas E2E que verifican regresión en este tipo de pruebas, además se toma captura de evidencia de cada una de las pantallas con al herramienta AXE. La evidencia de las capturas se encuentra en el siguiente pull request: https://github.com/CarlosRicoS/MISO-Proyecto-final/pull/130.

Para trabajar en esta implementación de Accesibilidad se introdujo el concepto SPEC Development con la herramienta de IA Generativa Claude en la cual se implemento una SKILL que se encarga de realizar el SPEC, PLAN y TASKS. Adicionalmente se implementaron agentes especializados para la implementación, pruebas unitarias, devops si se requiere, revisión y documentación así como una SKILL especifica de Accesibilidad. Se genera un flujo de trabajo orquestado por los agentes y supervisados por el humano quien puede refinar el plan, las tareas y los verficar los resultados. De esta manera, logramos 0 errores de Accesibilidad por medio de la herramienta Axe en todas las pantallas que se probó e implemento, que básicamente cubren la mayoría de los flujos principales de la aplicación.

En el Pull request anteriomente mencionado se encuentran todos los archivos de Claude utilizados para generar el resultado.

## Avance Semana 6
Se realiza implementación de Accesibilidad para las nuevas páginas implementadas en el Portal Hoteles:

<img width="2546" height="1312" alt="image" src="https://github.com/user-attachments/assets/dd6d94bf-024c-41fb-8690-1a6ef24142c1" />

<img width="2546" height="1312" alt="image" src="https://github.com/user-attachments/assets/affe4c54-c67a-41b2-865d-f09a0ddebadb" />

## Avance Semana 7 

La aplicación Android de TravelHub es una aplicación híbrida construida con **Capacitor**, lo que significa que toda la interfaz se renderiza dentro de un `WebView` del sistema operativo. El componente `WebView` de Android expone automáticamente el árbol de accesibilidad del DOM a **TalkBack**, **Switch Access** y **Voice Access**, traduciendo los atributos ARIA, los `role`, los `aria-label`, los `aria-live` y la jerarquía semántica HTML directamente en nodos accesibles nativos.

Esto significa que **toda la inversión en accesibilidad realizada sobre la SPA web se hereda íntegramente en Android** sin trabajo adicional. Las 46 correcciones WCAG 2.1 AA implementadas en el feature `a11y-wcag-aa-fixes` (abril 2026) están vigentes y validadas también en el empaquetado móvil.

### Estado general

| Indicador | Resultado |
|---|---|
| Cumplimiento WCAG 2.1 AA en pantallas auditadas | **100% (46/46 hallazgos resueltos)** |
| Violaciones de axe-core en regresión continua | **0** |
| Pantallas con escaneo automatizado en CI | 6 (`/home`, `/login`, `/register`, `/search-results`, portal `/login`, portal `/dashboard`) |
| Compatibilidad con TalkBack | Sí (heredada vía WebView) |
| Compatibilidad con escalado de texto del sistema | Sí (viewport sin `user-scalable=no`) |
| Soporte de RTL declarado en el manifiesto | Sí (`android:supportsRtl="true"`) |

---

## 2. Arquitectura de Accesibilidad en Android

```
┌──────────────────────────────────────────────────┐
│ TalkBack / Switch Access / Voice Access (Android)│
└──────────────────────┬───────────────────────────┘
                       │  Accessibility Tree
┌──────────────────────▼───────────────────────────┐
│ Android System WebView                           │
│ (puente AccessibilityNodeProvider ↔ DOM)         │
└──────────────────────┬───────────────────────────┘
                       │  ARIA / Semantic HTML
┌──────────────────────▼───────────────────────────┐
│ Angular 20 + Ionic 8 (SPA TravelHub)             │
│  • Etiquetas asociadas (label[for] / aria-       │
│    labelledby)                                   │
│  • Regiones en vivo (aria-live / role="alert")   │
│  • Landmarks (header, main, nav, section)        │
│  • Jerarquía de encabezados h1 → h2              │
│  • Contraste de color ≥ 4.5:1                    │
│  • Indicadores de foco visibles                  │
└──────────────────────────────────────────────────┘
```

La capa nativa (`MainActivity`, manifiesto, `styles.xml`) es mínima — un único `Activity` que aloja el `WebView`. Por eso, **todas las propiedades de accesibilidad del contenido vienen del Angular/Ionic** y se traducen automáticamente a la API `AccessibilityNodeInfo` del sistema.

---

## 3. Lo Que Estamos Haciendo Bien

### 3.1 Configuración nativa del manifiesto

`user_interface/android/app/src/main/AndroidManifest.xml`

| Atributo | Valor | Beneficio de accesibilidad |
|---|---|---|
| `android:supportsRtl="true"` | activado | El layout se invierte automáticamente para idiomas RTL (árabe, hebreo); ningún texto queda atrapado en la dirección incorrecta. |
| `android:label="@string/app_name"` | "TravelHub" | TalkBack anuncia un nombre de aplicación legible al abrir el lanzador. |
| `android:icon` / `android:roundIcon` | Recursos dedicados | Iconos adaptativos para distintos lanzadores y densidades. |
| Solicitud de `POST_NOTIFICATIONS` | Permiso explícito | Cumple Android 13+ donde las notificaciones requieren consentimiento accesible vía el diálogo del sistema. |
| `notification_icon` monocromo (`ic_notification_airplane`) | Declarado | Las notificaciones FCM se ven correctamente bajo el filtro de alto contraste de la barra de estado. |

### 3.2 Herencia completa de las correcciones WCAG del web

Las 46 correcciones del feature [`a11y-wcag-aa-fixes`](../specs/a11y-wcag-aa-fixes/SPEC.md) se aplican uno a uno dentro del WebView de Android. Resumen de lo que ya funciona con TalkBack:

#### Nombres accesibles de botones e iconos
- El botón flotante del navbar móvil cambia su `aria-label` dinámicamente entre **"More options"** y **"Add to favorites"** según la ruta (`th-navbar.component.html`). TalkBack anuncia la acción correcta en cada pantalla.
- Todos los `<ion-icon>` decorativos (corazón, ubicación, calendario, búsqueda, notificaciones, estrella, chevrons, logos de redes sociales) llevan `aria-hidden="true"` para que TalkBack no los lea como imágenes sin nombre.

#### Asociación programática de etiquetas en formularios
- El componente reutilizable `th-input` genera identificadores únicos (`inputId` / `labelId`) y enlaza `<label for="">` con `<ion-input id="">` y `aria-labelledby`. Esto se aplica a **todos los formularios** de la app: login, registro, detalle de propiedad, filtros de búsqueda y resumen de pago.
- Al enfocar un campo, TalkBack lee primero la etiqueta y luego el placeholder, en lugar de solo el placeholder.

#### Regiones vivas para estados dinámicos
- Los párrafos de **cargando**, **error** y **estado vacío** en `home`, `search-results`, `booking-list`, `propertydetail` y `booking-detail` están marcados con:
  - `aria-live="polite" aria-atomic="true"` para mensajes informativos.
  - `role="alert" aria-live="assertive"` para errores.
- Los `<ion-spinner>` en los botones "Sign In", "Create Account" y en el resumen de pago llevan `aria-label` descriptivo (p. ej. *"Signing in, please wait"*), así TalkBack anuncia el progreso.

#### Estructura semántica y landmarks
- Jerarquía de encabezados consistente `h1 → h2` en cada página (incluyendo `<h1>` accesibles en `booking-list` y `search-results`, presentes con `.sr-only` cuando son redundantes visualmente).
- Las pestañas de la lista de reservas usan `role="tablist"` + `role="tab"` + `role="tabpanel"` con `aria-labelledby` y `tabindex` gestionado, lo que permite navegación por gestos de TalkBack.
- Tablas del portal de hoteles renderizadas con `<table>`, `<thead>`, `<tbody>` y `<th scope="col">` semánticos — TalkBack las anuncia como tablas reales con encabezados de columna.
- Eliminación de landmarks duplicados: los `<ion-header>` secundarios reciben `role="none"`; las cabeceras de las tarjetas de login/registro pasaron de `<header>` a `<div>` para no fragmentar la región principal.

#### Contraste de color
- Los colores `--th-neutral-700` reemplazan a `--th-neutral-600` en el sufijo "From" del precio, en los subtítulos de sección y en las etiquetas de navegación lateral. Ratio mínimo cumplido **≥ 4.5:1**.
- Fondo de tarjetas de login/registro fijado a `--th-white` para que todos los textos secundarios pasen el ratio.

#### Zoom y viewport
- `src/index.html` declara `viewport-fit=cover, width=device-width, initial-scale=1.0` — **sin** `user-scalable=no`, `minimum-scale` ni `maximum-scale`. El usuario puede hacer **pinch-to-zoom** en cualquier pantalla. Esto satisface WCAG 1.4.4 y es especialmente importante en móviles.
- El escalado de fuente del sistema Android (Ajustes → Pantalla → Tamaño de fuente) **se respeta** dentro del WebView.

#### Indicadores de foco
- `.th-input__icon-button:focus-visible` y demás elementos interactivos tienen un anillo de foco visible (`box-shadow: 0 0 0 2px var(--th-primary-500)`), útil para usuarios de teclado físico Bluetooth, Switch Access y navegación por D-Pad en dispositivos plegables / TVs.

#### Internacionalización accesible
- `@ngx-translate/core` permite alternar Español ↔ Inglés en tiempo real vía `LocaleService`. La preferencia se persiste en `localStorage['th_locale']`, lo que garantiza que TalkBack lea siempre en el idioma elegido por el usuario.
- El formateo de moneda (`COP` / `USD`) y de fecha cambia automáticamente con el locale (`es-CO` / `en-US`), evitando lecturas confusas como "30000" sin contexto.

### 3.3 Guard de regresión automatizada

`axe-core` + `@axe-core/playwright` se ejecutan dentro del flujo `npm run e2e:web` y `npm run e2e:portal-hoteles` sobre las mismas pantallas que la app Android carga:

- `/home`
- `/login`
- `/register`
- `/search-results`
- `/login` (portal hoteles)
- `/dashboard` (portal hoteles)

Cualquier PR que rompa una de las reglas WCAG corregidas falla el pipeline antes del merge. Esto **protege a la app Android** indirectamente: como el WebView consume el mismo bundle, la regresión nunca llega a producción móvil.

### 3.4 Compatibilidad nativa con servicios de asistencia

Sin código adicional, el WebView de Android expone correctamente:

| Servicio Android | Soporte | Mecanismo subyacente |
|---|---|---|
| **TalkBack** | ✅ | Mapea ARIA roles, names, states y aria-live a `AccessibilityEvent`s. |
| **Switch Access** | ✅ | Cada botón / link tiene `role` y tamaño táctil heredado de Ionic. |
| **Voice Access** | ✅ | Los nombres accesibles (`aria-label`) permiten que el usuario diga "Tap Sign In". |
| **Select to Speak** | ✅ | El texto seleccionable del WebView es leído correctamente. |
| **Tamaño de fuente del sistema** | ✅ | Sin `user-scalable=no` el escalado funciona. |
| **Tema oscuro del sistema** | Parcial | El manifiesto usa `Theme.AppCompat.DayNight`; la SPA respeta `prefers-color-scheme`. |
| **Reducir movimiento** | Parcial | Ionic respeta `prefers-reduced-motion` para varias transiciones por defecto. |

### 3.5 Notificaciones push accesibles

- El permiso `POST_NOTIFICATIONS` se solicita con el diálogo nativo de Android 13+, que es totalmente accesible vía TalkBack.
- Las notificaciones FCM (`services/notifications`) llevan título y cuerpo localizados, leídos por TalkBack en el centro de notificaciones.
- Icono monocromo `ic_notification_airplane` declarado para que la notificación no degrade en alto contraste.

---

## 4. Cobertura por Componente

| Componente compartido | Mejoras heredadas | Beneficio en Android |
|---|---|---|
| `th-navbar` | aria-label dinámico, iconos decorativos ocultos, landmark único de navegación | TalkBack lee "Site navigation", solo una región `banner`. |
| `th-input` | label↔input asociado, IDs únicos, focus ring | Formularios totalmente operables con TalkBack y teclado Bluetooth. |
| `th-hotel-card` | sr-only para precios, contraste corregido, iconos `aria-hidden` | Cada tarjeta se anuncia como "Hotel X, From COP 230.000 per night". |
| `th-filter` / `th-filter-summary` | inputs etiquetados, section con aria-label, iconos decorativos ocultos | Filtros usables con voz y lector de pantalla. |
| `th-payment-summary` | guests etiquetado, spinners con aria-label | El usuario sabe siempre qué está procesando. |
| `th-badge` | icono estrella oculto | La calificación se lee como texto, no como imagen sin nombre. |
| `booking-detail` / `booking-list` | h1 accesible, tablist semántico, regiones vivas | Navegación fluida entre reservas con gestos de TalkBack. |
| `register` / `login` | aria-label espurio removido, social icons ocultos, sr-only headings | Flujo de autenticación sin elementos parásitos. |

---

## 5. Pantallas Validadas con axe-core

Las siguientes pantallas se cargan idénticamente dentro del WebView Android y tienen **0 violaciones** confirmadas en el último run de CI:

- **Home** (`/home`) — descubrimiento de hoteles
- **Login** (`/login`) — autenticación
- **Register** (`/register`) — registro de usuario
- **Search Results** (`/search-results`) — búsqueda con filtros
- **Portal Hoteles · Login** — admin de hoteles
- **Portal Hoteles · Dashboard** — métricas y reservas



