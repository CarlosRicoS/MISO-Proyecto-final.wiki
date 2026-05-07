# Internacionalización (i18n) — Cambio de idioma en tiempo de ejecución

<img width="1459" height="1123" alt="image" src="https://github.com/user-attachments/assets/30860240-a5c8-4453-a70a-dd0438ead5d0" />
<img width="1459" height="1123" alt="image" src="https://github.com/user-attachments/assets/466ac8f4-0b81-4216-ae7b-f6feea36ef37" />


## 1. Resumen

Se incorporó internacionalización en tiempo de ejecución a las dos aplicaciones Angular del monorepo `user_interface/`:

- **TravelHub** (app del viajero, `src/`)
- **Portal Hoteles** (app del administrador hotelero, `projects/portal-hoteles/`)

Los idiomas soportados son **Español Colombia (`es-CO`)** —idioma por defecto— e **Inglés Estados Unidos (`en-US`)**. El usuario alterna entre ambos mediante un chip `ES | EN` ubicado en la barra de navegación, sin recargar la página. La preferencia se persiste en `localStorage` bajo la clave `th_locale`.

---

## 2. Motivación

- El mercado primario de TravelHub es Colombia y Latinoamérica, por lo que el español (`es-CO`) debe ser el idioma por defecto.
- Antes de esta implementación, todos los textos visibles estaban codificados en inglés.
- El formato de moneda era manual (`${currency}${price}`) y no se adaptaba al locale activo.
- El selector `ion-datetime` tenía `locale="es-ES"` codificado.
- No existía mecanismo para cambiar el idioma dentro de la aplicación.

**Resultado esperado:** un viajero (o administrador hotelero) toca el chip ES/EN en la navbar y cada etiqueta, botón, placeholder y monto en moneda cambia de idioma de forma instantánea.

---

## 3. Stack técnico

| Componente | Tecnología |
|---|---|
| Librería i18n | `@ngx-translate/core` v17 |
| Cargador de archivos | `@ngx-translate/http-loader` |
| Formato de moneda | `Intl.NumberFormat` (vía `LocaleService.formatCurrency`) |
| Persistencia | `localStorage['th_locale']` |
| Locale es-CO | `@angular/common/locales/es-CO` registrado vía `registerLocaleData` |
| Pruebas E2E | Playwright (`user_interface/e2e/web/i18n-toggle.spec.ts`) |

> **Nota sobre la elección de librería:** se prefirió `@ngx-translate` sobre el `@angular/localize` nativo porque permite cambiar de idioma sin recargar la página, con un único bundle de salida.

---

## 4. Arquitectura

### 4.1 LocaleService — fuente única de verdad

`src/app/core/services/locale.service.ts` (y un equivalente en `portal-hoteles`) es el único lugar donde se gestiona el estado del locale activo. Envuelve a `TranslateService` y expone:

| Miembro | Tipo | Descripción |
|---|---|---|
| `init()` | `Promise<void>` | Lee `localStorage`, registra los idiomas y aplica el inicial. Llamado desde `APP_INITIALIZER`. |
| `toggle()` | `void` | Alterna entre `es` y `en`, persiste y notifica. |
| `formatCurrency(amount)` | `string` | Formatea un monto numérico según el locale/moneda activos. |
| `currentLang$` | `Observable<string>` | Emite `'es'` o `'en'` ante cada cambio. |
| `currentLang` | `'es' \| 'en'` | Getter síncrono. |
| `localeCode` | `'es-CO' \| 'en-US'` | Locale para `Intl` y `ion-datetime`. |
| `currencyCode` | `'COP' \| 'USD'` | ISO 4217 según el locale activo. |

### 4.2 Flujo de cambio de idioma

```
Usuario hace clic en el chip ES/EN
  → LocaleService.toggle()
  → TranslateService.use('es' | 'en')
  → HttpLoader carga /assets/i18n/<lang>.json (cacheado tras la primera carga)
  → Todos los bindings {{ 'KEY' | translate }} se re-emiten
  → localStorage['th_locale'] se actualiza
```

### 4.3 Inicialización (APP_INITIALIZER)

Cada `AppModule` registra dos providers:

1. `TranslateModule.forRoot({ defaultLanguage: 'es' })` con el provider `provideTranslateHttpLoader({ prefix: './assets/i18n/', suffix: '.json' })`.
2. Un segundo `APP_INITIALIZER` que invoca `LocaleService.init()` después de `registerLocaleData(localeEsCO)`. Este initializer bloquea el bootstrap hasta que el JSON del idioma activo termine de cargar, evitando un parpadeo de claves sin traducir en el primer render.

---

## 5. Ubicación de los artefactos

### 5.1 Archivos de traducción

| Aplicación | Inglés | Español |
|---|---|---|
| TravelHub (viajero) | `user_interface/src/assets/i18n/en.json` | `user_interface/src/assets/i18n/es.json` |
| Portal Hoteles | `user_interface/projects/portal-hoteles/src/assets/i18n/en.json` | `user_interface/projects/portal-hoteles/src/assets/i18n/es.json` |

> Ambos archivos están declarados en el array `assets` de `angular.json` para incluirse en el build de producción.

### 5.2 Cobertura de páginas

**TravelHub:** `login`, `register`, `home`, `search-results`, `propertydetail`, `booking-list`, `booking-detail`, `notifications`.

**Portal Hoteles:** `login`, `dashboard`, `dashboard-reservation`, `pricing-configuration`, `reports`.

---

## 6. Estructura de las claves

Los archivos JSON usan un esquema de claves planas con namespaces en mayúsculas. Ejemplo (extracto de `es.json`):

```json
{
  "NAV": {
    "SEARCH": "Buscar",
    "BOOKINGS": "Reservas",
    "SIGN_IN": "Iniciar sesión",
    "SIGN_UP": "Registrarse",
    "LANGUAGE_TOGGLE": "EN"
  },
  "LOGIN": {
    "TITLE": "Bienvenido de nuevo",
    "SUBTITLE": "Inicia sesión en tu cuenta de TravelHub",
    "EMAIL_LABEL": "Correo electrónico",
    "EMAIL_PLACEHOLDER": "Ingresa tu correo electrónico",
    "PASSWORD_LABEL": "Contraseña",
    "SUBMIT": "Iniciar sesión",
    "NO_ACCOUNT": "¿No tienes cuenta?",
    "REGISTER_LINK": "Regístrate"
  },
  "HOME": {
    "HERO_TITLE": "Encuentra tu estadía perfecta",
    "HERO_SUBTITLE_WEB": "Descubre hoteles increíbles en todo el mundo con los mejores precios y reserva instantánea",
    "SEARCH_ACTION": "Buscar hoteles",
    "DESTINATION_LABEL": "Destino",
    "CHECKIN_LABEL": "Entrada",
    "CHECKOUT_LABEL": "Salida",
    "GUESTS_LABEL": "Huéspedes"
  },
  "SEARCH": {
    "HOTELS_FOUND": "hoteles encontrados",
    "VIEW_DETAILS": "Ver detalles",
    "LOADING": "Cargando hoteles...",
    "PRICE_SUFFIX": "/noche"
  },
  "PROPERTY": {
    "ABOUT": "Acerca de este hotel",
    "AMENITIES": "Ver todas las amenidades",
    "REVIEWS": "Opiniones de huéspedes",
    "BOOK_NOW": "Reservar ahora"
  },
  "BOOKING_LIST": {
    "TITLE": "Mis reservas",
    "SEE_DETAILS": "Ver detalles",
    "TOTAL_PREFIX": "Total"
  },
  "COMMON": {
    "ACCEPT": "Aceptar",
    "CANCEL": "Cancelar",
    "LOADING": "Cargando...",
    "ERROR": "Ocurrió un error. Por favor inténtalo de nuevo."
  }
}
```

**Convenciones:**
- Namespaces en `MAYÚSCULAS` por página o componente (`NAV`, `LOGIN`, `HOME`, …).
- Claves en `SNAKE_CASE_MAYÚSCULAS` (`HERO_TITLE`, `EMAIL_PLACEHOLDER`).
- `COMMON.*` para textos compartidos entre páginas.
- Interpolación con la sintaxis de ngx-translate: `"VIEW_ALL_PHOTOS": "Ver las {{count}} fotos"`.

---

## 7. Uso en plantillas y componentes

### 7.1 En plantillas HTML

```html
<!-- Texto simple -->
<h1>{{ 'HOME.HERO_TITLE' | translate }}</h1>

<!-- Atributos -->
<input [placeholder]="'LOGIN.EMAIL_PLACEHOLDER' | translate" />

<!-- Con interpolación de variables -->
<p>{{ 'PROPERTY.VIEW_ALL_PHOTOS' | translate:{ count: photos.length } }}</p>
```

### 7.2 En componentes TypeScript

Para textos generados dinámicamente (alertas, títulos calculados, etc.) se usa `TranslateService.instant()`:

```typescript
import { TranslateService } from '@ngx-translate/core';

constructor(private translate: TranslateService) {}

showAlert() {
  const title = this.translate.instant('COMMON.ERROR');
  // ...
}
```

### 7.3 Coexistencia con `PlatformTextDirective`

La directiva `appPlatformText*` sigue recibiendo strings crudos. Cuando esos textos requieren traducción, el componente llama a `translateService.instant('CLAVE')` y le pasa el resultado al input. En las plantillas donde la directiva no interviene, se usa directamente `'CLAVE' | translate`.

---

## 8. Cambio de idioma — UI

### 8.1 Chip de toggle

- **TravelHub:** componente `ThNavbarComponent` (`src/app/shared/components/th-navbar/`). Visible solo en layout de escritorio.
- **Portal Hoteles:** componente `PortalHotelesHeaderBarComponent`. Mismo patrón que `ThNavbarComponent`, también solo en escritorio.

Ambos llaman a `LocaleService.toggle()`. El texto del chip mismo proviene de la clave `NAV.LANGUAGE_TOGGLE`, que muestra el código del idioma *contrario* al activo (en `es.json` vale `"EN"`, en `en.json` vale `"ES"`), de modo que el botón siempre indica a qué idioma se cambiará.

### 8.2 Por qué solo en escritorio

Decisión registrada en las preguntas abiertas del SPEC: en mobile el espacio del header es limitado y la mayoría de usuarios móviles colombianos no necesitan el toggle. Permanece como mejora futura.

---

## 9. Formato de moneda y fechas

### 9.1 Moneda

Se reemplazó el formato manual `\`${currency}${price}\`` por `Intl.NumberFormat` envuelto en `LocaleService.formatCurrency()`:

| Locale | Moneda | Ejemplo |
|---|---|---|
| `es-CO` | `COP` | `$ 780.000` (sin decimales) |
| `en-US` | `USD` | `$780.00` (dos decimales) |

Las páginas afectadas son `search-results`, `booking-list`, `booking-detail` y `propertydetail`.

### 9.2 Fechas (ion-datetime)

El binding `locale` del componente `th-datetime-modal` ahora se alimenta de `LocaleService.localeCode`, por lo que el calendario muestra los nombres de meses y días en el idioma activo.

---

## 10. Pruebas

### 10.1 Pruebas unitarias

- `src/app/core/services/locale.service.spec.ts` cubre `init`, `toggle`, persistencia en `localStorage`, `formatCurrency` y los getters.
- Cada `*.page.spec.ts` actualizado importa el módulo de testing `src/app/testing/translate-testing.module.ts` (y su gemelo en `portal-hoteles`), que provee un loader falso para que la pipe `translate` no falle en pruebas.

### 10.2 Pruebas E2E

- `user_interface/e2e/web/i18n-toggle.spec.ts` (Playwright) hace clic en el toggle de la home de TravelHub y verifica que el título del hero cambie de español a inglés y de regreso.
- Los specs existentes de Playwright (booking, hotel-flows, portal-auth-flow, portal-dashboard-flow, portal-reports-flow) se ajustaron a los nuevos textos en español por defecto.
- `TravelHubEspressoTest.java` (Android) recibió ajustes para la app empaquetada con Capacitor.

---

## 11. Cómo agregar un nuevo texto traducible

1. **Elegir el namespace** apropiado (o crear uno nuevo si la página/componente no existe en el JSON).
2. **Agregar la clave en ambos archivos** (`en.json` y `es.json`) en las dos apps si aplica. La clave debe existir en los dos idiomas para evitar fallbacks visibles.
3. **Usar la clave** en la plantilla con `{{ 'NAMESPACE.CLAVE' | translate }}` o en el componente con `translate.instant('NAMESPACE.CLAVE')`.
4. **Actualizar las pruebas** que dependan del texto antiguo (Playwright y unitarias).

> **Tip:** mantener los archivos `en.json` y `es.json` ordenados por la misma estructura de namespaces facilita los diffs en revisión.

---

## 12. Cómo agregar un nuevo idioma

1. Agregar el código (`'pt'`, por ejemplo) al array `SUPPORTED_LANGS` en `LocaleService`.
2. Crear `assets/i18n/pt.json` en cada app con la traducción completa.
3. Mapear el código a un `localeCode` y `currencyCode` en los getters del servicio.
4. Registrar el locale de Angular: `import localePt from '@angular/common/locales/pt'; registerLocaleData(localePt);`.
5. Si se agregan más de dos idiomas, reemplazar el `toggle()` binario por un selector (dropdown).

---

## 13. Fuera del alcance

Estos puntos quedaron deliberadamente fuera de esta iteración:

- SSR o pre-rendering por locale para SEO.
- Más de dos idiomas (portugués, francés, etc.).
- Traducción de contenido dinámico devuelto por la API (nombres de hoteles, descripciones, ubicaciones).
- Traducción de mensajes de error del backend (FastAPI/Spring Boot).
- i18n nativo en Android vía `strings.xml` de Capacitor.
- Soporte de layouts RTL.
- Pluralización avanzada más allá del patrón `hotel found / hotels found`.

---

## 14. Referencias

- **Pull Request:** [feature/i18n #152](https://github.com/CarlosRicoS/MISO-Proyecto-final/pull/152)
- **SPEC:** `specs/add-i18n-language-toggle/SPEC.md`
- **PLAN:** `specs/add-i18n-language-toggle/PLAN.md`
- **TASKS:** `specs/add-i18n-language-toggle/TASKS.md`
- **README de la app:** `user_interface/README.md` (sección *Internationalization*)
- **CLAUDE.md** (sección *Internationalization (i18n)*)
- **Servicio principal:** `user_interface/src/app/core/services/locale.service.ts`
- **Componente del toggle:** `user_interface/src/app/shared/components/th-navbar/th-navbar.component.ts`
- **Documentación de ngx-translate:** https://github.com/ngx-translate/core
