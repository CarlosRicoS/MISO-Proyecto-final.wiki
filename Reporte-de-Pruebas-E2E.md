# Reporte de Cobertura de Pruebas E2E

## TravelHub (Aplicación del Viajero)

### 🏠 Página de Inicio (`/home`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La sección hero se renderiza con el título principal | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La sección "Hoteles Recomendados" es visible | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Las tarjetas de hoteles cargadas desde la API se muestran | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ✅ Sección hero visible en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ Sección "Hoteles Recomendados" visible en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |

---

### 🔍 Flujo de Búsqueda (Inicio → Resultados de Búsqueda)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Completar ciudad + huéspedes y hacer clic en Buscar navega a `/search-results` | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Los parámetros de consulta (`city`, `capacity`) se reflejan en la URL | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La búsqueda navega a resultados en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ Los parámetros de ciudad y capacidad aparecen en la URL de Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |

---

### 📋 Página de Resultados de Búsqueda (`/search-results`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Muestra el resumen de cantidad de hoteles (plural: "2 hoteles encontrados") | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Muestra la cantidad en singular ("1 hotel encontrado") | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Muestra estado vacío cuando la API retorna 0 resultados | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Muestra mensaje de error cuando la API de hoteles retorna 500 | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Envía city, startDate, endDate, capacity, page, size a la API | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ El scroll infinito carga la siguiente página de hoteles | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La paginación avanza más allá de 3 páginas con ventana deslizante | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Muestra error al hacer clic en "Ver Detalles" de una tarjeta sin ID | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Muestra error cuando la API de detalles del alojamiento retorna 500 | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ✅ La ruta directa muestra el indicador de página en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ El CTA "Ver Detalles" está presente en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ El resumen de cantidad de hoteles es visible en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ☐ El panel de filtros se abre y aplica filtros | — | No implementado |
| ☐ Las opciones de ordenamiento cambian el orden del listado | — | No implementado |

---

### 🏨 Página de Detalle de Alojamiento (`/propertydetail/:id`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ El nombre del alojamiento, amenidades y botón "Reservar" son visibles | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Navega al detalle del alojamiento desde los resultados de búsqueda | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La URL directa renderiza el detalle del alojamiento en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ La navegación hacia atrás regresa a los resultados de búsqueda en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ La página dispara una solicitud de precios que refleja las fechas y huéspedes de la URL | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ El botón "Reservar" redirige al login con `returnUrl` para usuarios no autenticados | `e2e/web/property-detail-booking.spec.ts` | Implementado |
| ✅ La sección de reseñas se renderiza correctamente | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La galería de fotos / mosaico se muestra correctamente | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ☐ El precio se actualiza reactivamente al cambiar las fechas de check-in/check-out | — | No implementado (reactividad fina; sí se verifica que se pidan precios con las fechas de la URL) |
| ☐ El precio se actualiza reactivamente al cambiar la cantidad de huéspedes | — | No implementado (reactividad fina; sí se verifica que se pidan precios con los huéspedes de la URL) |

---

### 📅 Flujo de Creación de Reserva

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La creación exitosa de una reserva redirige a `/booking-list` | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Se muestra el popup de confirmación "Reserva Creada" | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ La reserva falla correctamente cuando el orquestador retorna 409 (alojamiento no disponible) | `e2e/web/property-detail-booking.spec.ts` | Implementado |
| ✅ La reserva falla correctamente cuando el orquestador retorna 5xx | `e2e/web/property-detail-booking.spec.ts` | Implementado |
| ✅ El usuario no autenticado que hace clic en "Reservar" es redirigido al login | `e2e/web/property-detail-booking.spec.ts` | Implementado |

---

### 🔐 Página de Inicio de Sesión (`/login`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La redirección de usuarios no autenticados incluye el parámetro `returnUrl` | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Se muestra alerta de error con credenciales inválidas | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ El usuario permanece en el login después de un intento fallido | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ✅ El inicio de sesión exitoso redirige al `returnUrl` | `e2e/web/booking-auth-flow.spec.ts` | Implementado (cubierto por el flujo de booking-list) |
| ✅ El enlace a la página de registro funciona | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ El enlace de recuperación de contraseña es visible | `e2e/web/booking-auth-flow.spec.ts` | Implementado (sólo presencia del enlace; el flujo de recuperación aún no existe en la UI) |

---

### 📝 Página de Registro (`/register`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ✅ El registro exitoso crea la cuenta y redirige a `/login` | `e2e/web/register-flow.spec.ts` | Implementado |
| ✅ El correo electrónico duplicado (409) muestra el error "Email is already in use." | `e2e/web/register-flow.spec.ts` | Implementado |
| ✅ Los errores de política de contraseña (400) muestran "Password does not meet criteria." | `e2e/web/register-flow.spec.ts` | Implementado (mensaje en popup; la UI no expone validación en línea) |

---

### 📦 Página de Lista de Reservas (`/booking-list`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ El acceso no autenticado redirige a `/login?returnUrl=%2Fbooking-list` | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Tras el inicio de sesión, la lista carga las tarjetas con nombre y ubicación del hotel | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Se realiza exactamente una llamada a la API de detalle por tarjeta de reserva | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ La sesión autenticada permite el acceso directo en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ La sesión anónima en Android redirige al login con returnUrl (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ Las tarjetas muestran la insignia de estado correcta (CONFIRMED / PENDING) | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Estado vacío cuando el usuario no tiene reservas | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Estado de error cuando la API de la lista de reservas falla | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ☐ Flujo de cancelación: el botón de cancelar solicita confirmación y actualiza el estado | — | No implementado (el control de cancelación vive en `/booking-detail`, no en la lista) |

---

### 📋 Página de Detalle de Reserva (`/booking-detail`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La página de detalle carga con los datos correctos de la reserva | `e2e/web/booking-detail.spec.ts` | Implementado |
| ✅ Estado de error cuando la API de reserva falla | `e2e/web/booking-detail.spec.ts` | Implementado |
| ✅ Flujo de cambio de fechas: PATCH `/dates` se envía al orquestador con el nuevo período | `e2e/web/booking-detail.spec.ts` | Implementado |
| ✅ Cambio de fechas: el precio refleja la nueva selección (precio recalculado vía pricing-orchestator) | `e2e/web/booking-detail.spec.ts` | Implementado (cubierto dentro del flujo de cambio de fechas) |

---

### 🔔 Página de Notificaciones (`/notifications`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La lista de notificaciones se renderiza correctamente | `e2e/web/notifications.spec.ts` | Implementado |
| ✅ El estado vacío de notificaciones se muestra correctamente | `e2e/web/notifications.spec.ts` | Implementado |

---
---

## Portal Hoteles (Aplicación del Administrador de Hotel)

### 🔐 Página de Inicio de Sesión (`/login`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ El acceso no autenticado al dashboard redirige a `/login?returnUrl=%2Fdashboard` | `e2e/web-portal-hoteles/portal-auth-flow.spec.ts` | Implementado |
| ✅ El inicio de sesión exitoso navega al dashboard | `e2e/web-portal-hoteles/portal-auth-flow.spec.ts` | Implementado |
| ✅ Las credenciales inválidas muestran alerta de error | `e2e/web-portal-hoteles/portal-auth-flow.spec.ts` | Implementado |
| ✅ El correo electrónico del operador autenticado se muestra en el dashboard | `e2e/web-portal-hoteles/portal-auth-flow.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web-portal-hoteles/a11y.spec.ts` | Implementado |
| ✅ El cierre de sesión limpia la sesión y redirige al login | `e2e/web-portal-hoteles/portal-auth-flow.spec.ts` | Implementado |

---

### 📊 Página de Dashboard (`/dashboard`)

#### Tabla de Reservas

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La tabla muestra los IDs de reserva e insignias de estado | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Paginación: muestra 4 ítems por página con el contador correcto | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Paginación: el botón "Siguiente" carga la segunda página | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Estado vacío cuando no hay reservas | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Estado de error cuando la API de reservas retorna 500 | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Hacer clic en el ID de reserva navega a `/dashboard/:reservationId` | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El botón "Anterior" regresa a la primera página | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El filtro por estado limita las reservas mostradas | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado (nuevo `<ion-select data-testid="status-filter">` añadido al dashboard) |

#### Tarjetas de Métricas KPI

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La tarjeta de Total de Reservas muestra el conteo en tiempo real desde la API | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ La tarjeta de Ingresos Mensuales muestra el valor en tiempo real desde la API | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El conteo de Check-ins de hoy se muestra desde la API de métricas | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El conteo de Check-outs de hoy se muestra desde la API de métricas | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Las tarjetas muestran `—` como placeholder cuando la API de métricas falla | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe, sesión autenticada) | `e2e/web-portal-hoteles/a11y.spec.ts` | Implementado |
| ✅ El gráfico de ingresos renderiza después de obtener `revenue-overview` | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado (verificación del componente del chart y del request a la API; las barras se renderizan en `<canvas>` y no son introspectables directamente) |

---

### 🧾 Página de Detalle de Reserva (`/dashboard/:reservationId`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Se muestran el nombre del hotel y la ubicación | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ La insignia del estado de la reserva es visible | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El resumen de pago muestra tarifa de servicio, impuestos y total | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El botón "Aceptar" confirma una reserva PENDING y redirige al dashboard | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El botón "Rechazar" rechaza una reserva PENDING y redirige al dashboard | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El botón "Aceptar" está deshabilitado para reservas ya CONFIRMED | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Ambos botones están deshabilitados para reservas REJECTED | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Ambos botones están deshabilitados para reservas COMPLETED | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado (se actualizó la regla `isTerminalStatus` en `dashboard-reservation.page.ts` para incluir COMPLETED) |
| ✅ Ambos botones están deshabilitados para reservas CANCELED | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ Se muestra estado de error cuando la API del detalle de reserva falla | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ✅ El motivo de rechazo escrito por el operador se envía en el body de admin-reject | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado (nuevo `<textarea data-testid="rejection-reason">` añadido a la página de detalle) |

---

### 📈 Página de Reportes (`/reports`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Las tarjetas KPI muestran el Ingreso Diario Promedio e Ingreso Mensual | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El porcentaje de tendencia de ingresos se muestra correctamente | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ La tabla de reportes renderiza las columnas: código de reserva, ref. de pago, valor bruto, ingreso neto, estado | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Las filas de la tabla se llenan desde la API de ingresos | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Los estados CONFIRMED y PENDING se muestran en la tabla | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Estado vacío cuando no hay registros de reporte | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Estado de error cuando la API de ingresos falla | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El botón "Excel" dispara la solicitud de descarga CSV al backend | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El gráfico de ingresos renderiza el componente y consume `revenue-overview` | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Cambiar el período del gráfico dispara un nuevo `revenue-overview` con `months=12` | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ☐ El filtro de rango de fechas en la tabla de reportes | — | No implementado (la tabla no expone un selector de rango de fechas todavía) |

---

### 💰 Página de Configuración de Precios (`/pricing`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ El acceso no autenticado redirige a `/login?returnUrl=%2Fpricing` | `e2e/web-portal-hoteles/portal-pricing-flow.spec.ts` | Implementado |
| ✅ La página carga con la configuración de precios actual (consulta a `pricing-engine`) | `e2e/web-portal-hoteles/portal-pricing-flow.spec.ts` | Implementado (se corrigió el bug OnPush añadiendo `cdr.markForCheck()`) |
| ✅ Fallback a `pricing-orchestator` cuando `pricing-engine` retorna 5xx | `e2e/web-portal-hoteles/portal-pricing-flow.spec.ts` | Implementado |
| ☐ La actualización de valores de precios se guarda correctamente | — | No implementado (la página aún no expone inputs editables ni un endpoint de guardado) |

---

## Resumen General

| Aplicación | Páginas | Flujos Principales | Total de Pruebas | ✅ Implementadas | ☐ No Implementadas |
|------------|---------|-------------------|------------------|-----------------|---------------------|
| **TravelHub (web)** | Inicio, Resultados, Detalle de Alojamiento, Login, Registro, Lista de Reservas, Detalle de Reserva, Notificaciones | Búsqueda, Creación de reserva, Guardia de autenticación, Cancelación / Cambio de fechas | ~42 | 39 | 3 |
| **Portal Hoteles (web)** | Login, Dashboard, Detalle de Reserva, Reportes, Configuración de Precios | Autenticación, Aprobar/Rechazar admin (con motivo), Reportes financieros, Configuración de precios | ~33 | 31 | 2 |
| **TravelHub (Android)** | Inicio, Resultados de Búsqueda, Detalle de Alojamiento, Lista de Reservas | Navegación, Guardia de autenticación | 10 | 10 | 0 |
| **Total** | | | **~85** | **80** | **~5** |

---

### Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | La prueba E2E existe y cubre el escenario |
| ☐ | Escenario identificado pero **sin prueba E2E implementada** |

### Brechas Restantes

1. **Reactividad fina de precio** en la página de detalle de alojamiento al cambiar fechas o huéspedes dentro de la misma sesión (la cobertura actual valida que los precios se solicitan con los parámetros de la URL).
2. **Flujo de cancelación** desde la lista de reservas (la cancelación vive hoy en `/booking-detail`).
3. **Panel de filtros y ordenamiento** en `/search-results` (la UI no expone aún controles de filtro/orden integrados a la URL).
4. **Filtro de rango de fechas** en la tabla de reportes del portal.
5. **Guardado de cambios de precios** en `/pricing` (sin inputs editables ni endpoint de guardado en la UI/backend actual).

### Cambios de Componentes Asociados a Esta Cobertura

- `dashboard-reservation.page.ts` — la regla de terminalidad ahora trata `COMPLETED` como estado bloqueante de Aceptar/Rechazar.
- `dashboard-reservation.page.{ts,html}` — nuevo `<textarea data-testid="rejection-reason">` enlazado al payload de `admin-reject`.
- `dashboard.page.{ts,html}` — nuevo `<ion-select data-testid="status-filter">` con lógica de filtrado por estado.
- `pricing-configuration.page.ts` — se inyecta `ChangeDetectorRef` y se llama `markForCheck()` al resolver la carga asincrónica (corrige bug de `OnPush` que impedía reflejar la respuesta del API en la vista).
- i18n EN/ES — nuevas claves `DASHBOARD.FILTER_STATUS_LABEL`, `DASHBOARD.FILTER_STATUS_ALL`, `DASHBOARD_RESERVATION.REJECT_REASON_LABEL`, `DASHBOARD_RESERVATION.REJECT_REASON_PLACEHOLDER`.
