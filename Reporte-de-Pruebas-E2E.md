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
| ☐ El precio se actualiza reactivamente al cambiar las fechas de check-in/check-out | — | No implementado |
| ☐ El precio se actualiza reactivamente al cambiar la cantidad de huéspedes | — | No implementado |
| ☐ El botón "Reservar" muestra aviso de inicio de sesión para usuarios no autenticados | — | No implementado |
| ☐ La sección de reseñas se renderiza correctamente | — | No implementado |
| ☐ La galería de fotos / mosaico se muestra correctamente | — | No implementado |

---

### 📅 Flujo de Creación de Reserva

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La creación exitosa de una reserva redirige a `/booking-list` | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ✅ Se muestra el popup de confirmación "Reserva Creada" | `e2e/web/hotel-flows.spec.ts` | Implementado |
| ☐ La reserva falla correctamente cuando el orquestador retorna 409 (alojamiento no disponible) | — | No implementado |
| ☐ La reserva falla correctamente cuando el orquestador retorna 5xx | — | No implementado |
| ☐ El usuario no autenticado que hace clic en "Reservar" es redirigido al login | — | No implementado |

---

### 🔐 Página de Inicio de Sesión (`/login`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La redirección de usuarios no autenticados incluye el parámetro `returnUrl` | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Se muestra alerta de error con credenciales inválidas | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ El usuario permanece en el login después de un intento fallido | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ☐ El inicio de sesión exitoso redirige al `returnUrl` | — | No implementado (cubierto indirectamente en el flujo de booking-list) |
| ☐ Flujo de recuperación de contraseña | — | No implementado |
| ☐ El enlace a la página de registro funciona | — | No implementado |

---

### 📝 Página de Registro (`/register`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ Sin violaciones de accesibilidad (axe) | `e2e/web/a11y.spec.ts` | Implementado |
| ☐ El registro exitoso crea la cuenta y redirige | — | No implementado |
| ☐ Los errores de política de contraseña se muestran en línea | — | No implementado |
| ☐ El correo electrónico duplicado muestra un error | — | No implementado |

---

### 📦 Página de Lista de Reservas (`/booking-list`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ El acceso no autenticado redirige a `/login?returnUrl=%2Fbooking-list` | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Tras el inicio de sesión, la lista carga las tarjetas con nombre y ubicación del hotel | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ Se realiza exactamente una llamada a la API de detalle por tarjeta de reserva | `e2e/web/booking-auth-flow.spec.ts` | Implementado |
| ✅ La sesión autenticada permite el acceso directo en Android (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ✅ La sesión anónima en Android redirige al login con returnUrl (Espresso) | `e2e/android/.../TravelHubEspressoTest.java` | Implementado |
| ☐ Las tarjetas muestran la insignia de estado correcta (PENDING, CONFIRMED, etc.) | — | No implementado |
| ☐ Flujo de cancelación: el botón de cancelar solicita confirmación y actualiza el estado | — | No implementado |
| ☐ Estado vacío cuando el usuario no tiene reservas | — | No implementado |
| ☐ Estado de error cuando la API de la lista de reservas falla | — | No implementado |

---

### 📋 Página de Detalle de Reserva (`/booking-detail`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ☐ La página de detalle carga con los datos correctos de la reserva | — | No implementado |
| ☐ Flujo de cambio de fechas: las nuevas fechas actualizan la reserva vía orquestador | — | No implementado |
| ☐ Cambio de fechas: el precio refleja la nueva selección de fechas | — | No implementado |

---

### 🔔 Página de Notificaciones (`/notifications`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ☐ La lista de notificaciones se renderiza correctamente | — | No implementado |
| ☐ El estado vacío de notificaciones se muestra correctamente | — | No implementado |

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
| ☐ El cierre de sesión limpia la sesión y redirige al login | — | No implementado |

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
| ☐ El botón "Anterior" regresa a la primera página | — | No implementado |
| ☐ El filtro por estado limita las reservas mostradas | — | No implementado |

#### Tarjetas de Métricas KPI

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ✅ La tarjeta de Total de Reservas muestra el conteo en tiempo real desde la API | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ La tarjeta de Ingresos Mensuales muestra el valor en tiempo real desde la API | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El conteo de Check-ins de hoy se muestra desde la API de métricas | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ El conteo de Check-outs de hoy se muestra desde la API de métricas | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Las tarjetas muestran `—` como placeholder cuando la API de métricas falla | `e2e/web-portal-hoteles/portal-reports-flow.spec.ts` | Implementado |
| ✅ Sin violaciones de accesibilidad (axe, sesión autenticada) | `e2e/web-portal-hoteles/a11y.spec.ts` | Implementado |
| ☐ El gráfico de ingresos renderiza las barras desde la API de revenue-overview | — | No implementado |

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
| ✅ Se muestra estado de error cuando la API del detalle de reserva falla | `e2e/web-portal-hoteles/portal-dashboard-flow.spec.ts` | Implementado |
| ☐ Ambos botones están deshabilitados para reservas COMPLETED | — | No implementado |
| ☐ Ambos botones están deshabilitados para reservas CANCELED | — | No implementado |
| ☐ El rechazo muestra un campo de motivo / confirmación antes de enviar | — | No implementado |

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
| ☐ El gráfico de ingresos renderiza con las etiquetas de mes correctas | — | No implementado |
| ☐ El filtro de rango de fechas en la tabla de reportes | — | No implementado |

---

### 💰 Página de Configuración de Precios (`/pricing`)

| Prueba | Archivo de Spec | Estado |
|--------|-----------------|--------|
| ☐ La página carga con la configuración de precios actual | — | No implementado |
| ☐ La actualización de valores de precios se guarda correctamente | — | No implementado |
| ☐ El acceso no autenticado redirige al login | — | No implementado |

---

## Resumen General

| Aplicación | Páginas | Flujos Principales | Total de Pruebas | ✅ Implementadas | ☐ No Implementadas |
|------------|---------|-------------------|------------------|-----------------|---------------------|
| **TravelHub (web)** | Inicio, Resultados, Detalle de Alojamiento, Login, Registro, Lista de Reservas, Detalle de Reserva, Notificaciones | Búsqueda, Creación de reserva, Guardia de autenticación | ~40 | 27 | 13 |
| **Portal Hoteles (web)** | Login, Dashboard, Detalle de Reserva, Reportes, Configuración de Precios | Autenticación, Aprobar/Rechazar admin, Reportes financieros | ~30 | 23 | 7 |
| **TravelHub (Android)** | Inicio, Resultados de Búsqueda, Detalle de Alojamiento, Lista de Reservas | Navegación, Guardia de autenticación | 10 | 10 | 0 |
| **Total** | | | **~80** | **60** | **~20** |

---

### Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | La prueba E2E existe y cubre el escenario |
| ☐ | Escenario identificado pero **sin prueba E2E implementada** |

### Principales Brechas de Cobertura

1. **Página de Detalle de Reserva (`/booking-detail`)** — Sin pruebas E2E en absoluto
2. **Página de Configuración de Precios (`/pricing`)** — Sin pruebas E2E en absoluto
3. **Página de Registro (`/register`)** — Solo escaneo de accesibilidad, sin flujo funcional
4. **Flujos de cancelación y cambio de fechas** en la lista de reservas
5. **Renderizado del gráfico de ingresos** en dashboard y reportes
6. **Estados terminales adicionales** (COMPLETED, CANCELED) en el detalle de reserva del portal
