# Manual de Usuario — TravelHub Portal de Hoteles

**Panel de Administración para Hoteles y Hospedajes Asociados**

---

| Dato | Detalle |
|------|---------|
| **Aplicación** | TravelHub — Portal de Hoteles (Backoffice) |
| **Versión** | 2.0.0 |
| **Proyecto** | MISW-4501 / MISW-4502 — Proyecto Final |
| **Universidad** | Universidad de los Andes — Maestría en Ingeniería de Software |
| **Fecha** | 2026 |

---

## Tabla de Contenidos

1. Introducción
2. Requisitos Previos
3. Cómo Iniciar Sesión en el Portal de Hoteles
4. Cómo Navegar por el Dashboard Principal
5. Cómo Cambiar entre Propiedades (Multi-Hotel)
6. Cómo Gestionar las Reservas de tu Hotel
7. Cómo Filtrar y Buscar Reservas
8. Cómo Ver el Detalle de una Reserva
9. Cómo Aceptar o Rechazar una Reserva
10. Cómo Consultar Reportes de Ingresos
11. Cómo Gestionar Tarifas y Precios (Pricing Management)
12. Cómo Configurar Reglas de Precios por Temporada
13. Preguntas Frecuentes (FAQ)
14. Glosario
15. Soporte y Contacto

---

## 1. Introducción

### 1.1. ¿Qué es el Portal de Hoteles de TravelHub?

El Portal de Hoteles es la interfaz administrativa de TravelHub diseñada exclusivamente para los propietarios, gerentes y personal administrativo de los hoteles y hospedajes asociados a la plataforma. Piensa en él como el "centro de control" de tu operación dentro de TravelHub: así como un piloto tiene su cabina con todos los instrumentos para monitorear el vuelo, tú tienes este portal para monitorear y gestionar todo lo que sucede con tu hotel en la plataforma.

### 1.2. ¿Para quién es este manual?

Este manual está dirigido a:

- Propietarios de hoteles y hospedajes asociados a TravelHub.
- Gerentes y administradores hoteleros (como el rol de "Hotel Manager" visible en el portal).
- Personal de recepción autorizado para gestionar reservas.
- Cualquier usuario con rol administrativo dentro del hotel en la plataforma TravelHub.

### 1.3. ¿Qué puedes hacer con el Portal de Hoteles?

El portal se organiza en **tres módulos principales** accesibles desde el menú lateral:

- **Dashboard**: Visión ejecutiva de reservas, métricas del día, estadísticas rápidas y gestión completa de reservas (consultar, filtrar, aceptar, rechazar).
- **Pricing**: Gestión de tarifas por tipo de habitación, aplicación de descuentos y configuración de reglas de precios por temporada (alta, baja).
- **Reports**: Consulta de reportes de ingresos con gráficos de tendencia y tablas detalladas de revenue diario, con opción de exportar a PDF o Excel.

---

## 2. Requisitos Previos

### 2.1. Requisitos del sistema

| Requisito | Detalle |
|-----------|---------|
| **Navegador** | Google Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| **Conexión** | Internet estable (se recomienda al menos 5 Mbps) |
| **Resolución** | 1280 x 720 píxeles o superior |

### 2.2. Requisitos de acceso

- **Cuenta de hotel registrada:** Tu hotel debe estar formalmente asociado a TravelHub. La cuenta de acceso es proporcionada por el equipo de Partners de TravelHub durante el proceso de onboarding.
- **Credenciales de administrador:** Email y contraseña asignados durante la incorporación.
- **Autenticación multifactor (MFA):** Por razones de seguridad, el portal de hoteles requiere autenticación multifactor para usuarios administrativos. Deberás configurar un segundo factor de verificación (app autenticadora o SMS).

---

## 3. Cómo Iniciar Sesión en el Portal de Hoteles

### 3.1. Pantalla de inicio de sesión ("Welcome Back")

Al acceder a la URL del portal, verás una pantalla con fondo azul y un formulario centrado con el título **"Welcome Back"** y el subtítulo *"Sign in to your TravelHub Hotels account"*.

### 3.2. Ingresar credenciales

1. En el campo **"Email"** (con placeholder *"Enter your email"*), ingresa el correo electrónico administrativo asignado a tu hotel.
2. En el campo **"Password"** (con placeholder *"Enter your password"*), ingresa tu contraseña.
3. Haz clic en el botón azul **"Sign In"**.

### 3.3. Recuperar contraseña

Si olvidaste tu contraseña, haz clic en el enlace **"Forgot Password?"** ubicado debajo del botón de inicio de sesión. Recibirás un correo con instrucciones para restablecerla.

### 3.4. Después de iniciar sesión

Una vez autenticado, serás redirigido al **Dashboard Overview**. En la esquina superior derecha verás tu perfil de usuario con tu nombre y rol (ejemplo: "John Smith — Hotel Manager") junto al nombre de tu propiedad (ejemplo: "Grand Plaza Hotel — Downtown Location") visible en la esquina superior izquierda.

---

## 4. Cómo Navegar por el Dashboard Principal

### 4.1. Estructura general de la interfaz

El portal tiene un diseño de **tres columnas** cuando estás en el Dashboard:

**Columna izquierda — Menú de navegación lateral:**

En la parte superior del menú se muestra el logo de **TravelHub** con el ícono azul. Debajo, bajo la etiqueta "Main Menu", encontrarás tres opciones de navegación:

| Opción | Ícono | Función |
|--------|-------|---------|
| **Dashboard** | Cuadrícula | Pantalla principal con resumen de reservas, métricas y estadísticas. |
| **Pricing** | Etiqueta de precio | Gestión de tarifas de habitaciones y reglas de precios por temporada. |
| **Reports** | Gráfico de barras | Reportes de ingresos diarios y mensuales con opción de exportación. |

La sección activa se resalta con fondo azul en el menú.

**Columna central — Contenido principal:**

Varía según la sección seleccionada. En el Dashboard, muestra las tarjetas de métricas y la tabla de reservas.

**Columna derecha — Panel de Quick Stats y Highlights:**

Visible en el Dashboard, muestra estadísticas rápidas y los eventos destacados del día.

### 4.2. Tarjetas de métricas principales

En la parte superior del Dashboard, bajo el título **"Dashboard Overview"** y el mensaje de bienvenida *"Welcome back! Here's what's happening at your hotel today."*, verás **cuatro tarjetas de métricas** alineadas horizontalmente:

| Tarjeta | Ejemplo de valor | Indicador | Significado |
|---------|-----------------|-----------|-------------|
| **Total Reservations** | 247 | ↑ +12% from last month | Total de reservas acumuladas. El porcentaje indica la variación respecto al mes anterior. |
| **Monthly Revenue** | $89,240 | ↑ +18% from last month | Ingresos totales del mes en curso. |
| **Today's Check-ins** | 28 | 6 pending confirmation | Huéspedes que llegan hoy. El número adicional indica cuántos aún requieren tu confirmación. |
| **Today's Check-outs** | 22 | 4 late check-outs | Huéspedes que se van hoy. Indica cuántos tienen salida tardía. |

Cada tarjeta tiene un **ícono de color** a la izquierda del número (azul para reservas, amarillo para revenue, verde para check-ins, rojo para check-outs) que facilita la identificación visual rápida.

### 4.3. Panel de Quick Stats (columna derecha)

En el lado derecho del Dashboard encontrarás el panel **"Quick Stats"** con cuatro indicadores:

| Indicador | Valor de ejemplo | Descripción |
|-----------|-----------------|-------------|
| **Occupancy Rate** | 87% | Porcentaje de ocupación del mes actual. Muestra una barra de progreso visual. |
| **Avg. Rating** | 4.8 | Calificación promedio basada en reseñas de huéspedes. Incluye la leyenda "Guest reviews". |
| **Avg. Stay Duration** | 2.4 days | Duración promedio de las estadías en tu hotel. |
| **Return Rate** | 34% | Porcentaje de huéspedes que regresan (repeat guests). |

### 4.4. Today's Highlights

Debajo de las Quick Stats, encontrarás la sección **"Today's Highlights"**: una lista de eventos relevantes del día presentados con viñetas. Ejemplos:

- "VIP guest arriving at 3 PM"
- "Maintenance in Room 204"
- "Conference booking for 50 guests"

Esta sección te ayuda a tener presente las situaciones que requieren atención especial durante la jornada.

---

## 5. Cómo Cambiar entre Propiedades (Multi-Hotel)

### 5.1. ¿Para quién es esta funcionalidad?

Si gestionas más de un hotel dentro de TravelHub, el portal te permite cambiar entre propiedades sin cerrar sesión. Es como tener un control remoto con varios canales: puedes saltar entre tus hoteles para ver el estado de cada uno.

### 5.2. Cómo cambiar de propiedad

1. En la **esquina superior izquierda** del portal, verás el nombre de tu hotel actual (ejemplo: "Grand Plaza Hotel").
2. Haz clic sobre el nombre del hotel. Se desplegará un **dropdown** con la lista de todas tus propiedades asociadas.
3. El listado muestra cada hotel con su nombre y ubicación. Ejemplo:
   - **Grand Plaza Hotel** — Manhattan, New York
   - **Maison Montmartre** — Montmartre, Paris
   - **Le Grand Hotel Paris** — Champs-Élysées, Paris
4. Haz clic en la propiedad que deseas gestionar.
5. El dashboard se actualizará automáticamente mostrando las métricas, reservas y estadísticas del hotel seleccionado.

### 5.3. Consideraciones

Toda la información que veas (métricas, reservas, reportes, tarifas) corresponde a la propiedad activa seleccionada. Antes de realizar cualquier acción, verifica que estés en el hotel correcto revisando el nombre en la esquina superior izquierda.

---

## 6. Cómo Gestionar las Reservas de tu Hotel

### 6.1. Sección de reservas en el Dashboard

La sección principal del Dashboard, titulada **"Reservations"** con el subtítulo *"Manage and track all your hotel bookings"*, muestra una tabla con todas las reservas de tu hotel.

### 6.2. Estructura de la tabla de reservas

La tabla presenta las siguientes columnas:

| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| **Booking ID** | Código único de la reserva. Debajo se muestra el tipo de habitación. | #BK-2047 — Superior Double |
| **Guest Name** | Nombre completo del huésped. Debajo se muestra el email de contacto. | Sarah Johnson — sarah.j@email.com |
| **Check In** | Fecha programada de llegada. | Mar 15, 2026 |
| **Check Out** | Fecha programada de salida. | Mar 18, 2026 |
| **Status** | Estado actual de la reserva, mostrado como una etiqueta (badge) de color. | Confirmed (verde) |

### 6.3. Indicadores de estado por color

Cada estado se representa con una etiqueta (badge) de color diferente para identificación visual rápida:

| Estado | Color | Significado |
|--------|-------|-------------|
| **Confirmed** | Verde | La reserva fue aceptada y confirmada. El huésped fue notificado. |
| **Pending** | Amarillo/Naranja | La reserva fue recibida pero requiere tu confirmación o rechazo. |
| **Cancelled** | Rojo | La reserva fue cancelada por el huésped o el hotel. |
| **Rejected** | Gris oscuro/Rojo | La reserva fue rechazada por el hotel. |

### 6.4. Paginación

En la parte inferior de la tabla verás el indicador de paginación (ejemplo: *"Showing 1-4 of 247 reservations"*) junto con botones de navegación entre páginas (◀ 1 ▶) para recorrer el listado completo.

---

## 7. Cómo Filtrar y Buscar Reservas

El portal ofrece varias herramientas para encontrar reservas específicas rápidamente.

### 7.1. Búsqueda por texto

En la parte superior de la tabla de reservas, encontrarás un campo de búsqueda con el placeholder *"Search by guest name or booking ID..."*. Puedes buscar directamente por:

- Nombre del huésped (ejemplo: "Sarah Johnson").
- Código de reserva (ejemplo: "#BK-2047").

Escribe el término de búsqueda y los resultados se filtrarán en tiempo real.

### 7.2. Filtrar por fecha

1. Haz clic en el botón **"Filter by date"** ubicado junto al campo de búsqueda.
2. Se desplegará un **calendario interactivo** donde puedes seleccionar un rango de fechas.
3. El calendario muestra los días del mes en formato de cuadrícula (D, L, M, M, J, V, S). Navega entre meses usando las flechas.
4. Selecciona la fecha de inicio y la fecha de fin del rango que deseas consultar.
5. Las reservas se filtrarán automáticamente mostrando solo aquellas cuyas fechas de check-in o check-out caigan dentro del rango seleccionado.

### 7.3. Filtrar por estado

1. Haz clic en el botón **"Filter by status"** ubicado junto al filtro de fecha.
2. Se desplegará un **dropdown** con las opciones de estado:
   - **Confirmed** (verde)
   - **Pending** (amarillo)
   - **Cancelled** (rojo)
   - **Rejected** (gris)
3. Selecciona uno o más estados para filtrar las reservas.
4. La tabla se actualizará mostrando solo las reservas que coincidan con los estados seleccionados.

### 7.4. Exportar reservas

Junto a los filtros encontrarás un botón **"Export"** que te permite descargar el listado de reservas (según los filtros activos) en formato de archivo para análisis o archivo externo.

---

## 8. Cómo Ver el Detalle de una Reserva

### 8.1. Acceder al detalle

Haz clic en cualquier fila de la tabla de reservas para abrir la **vista de detalle** de esa reserva.

### 8.2. Estructura de la pantalla de detalle

La pantalla de detalle se divide en dos secciones principales (lado izquierdo y lado derecho):

**Lado izquierdo — Información del hotel y galería:**

- **Nombre del hotel** en encabezado (ejemplo: "The Grand Plaza Hotel").
- **Dirección completa** debajo del nombre (ejemplo: "123 Fifth Avenue, Manhattan, New York, NY 10001").
- **Estado de la reserva** mostrado como badge de color (ejemplo: "Pending" en amarillo).
- **Duración de la estadía** (ejemplo: "Dec 20-25 — 5 nights").
- **Nombre del huésped** (ejemplo: "Guest — Sarah Johnson").
- **Galería de fotos** del hotel con una imagen principal grande y miniaturas debajo. Incluye un enlace *"View all X photos"* (ejemplo: "View all 24 photos") para acceder a la galería completa.

**Lado derecho — Datos de la reserva y costos:**

| Campo | Valor de ejemplo |
|-------|-----------------|
| **Check in** | 2024-12-20 |
| **Check out** | 2024-12-23 |
| **Guests** | 1 Adult |
| **Room Type** | Standard Room |

**Desglose de costos:**

| Concepto | Monto |
|----------|-------|
| Tarifa (ej: $299 × 3 nights) | $897 |
| Service fee | $45 |
| Taxes | $67 |
| **Total** | **$1,009** |

### 8.3. Botones de acción

En la parte inferior derecha de la pantalla de detalle se encuentran los **dos botones de acción principales**:

- **"Reject"** — Botón con estilo delineado (outline) o en color claro, ubicado a la izquierda.
- **"Accept"** — Botón azul sólido, ubicado a la derecha.

Estos botones solo aparecen cuando la reserva tiene estado **"Pending"**. Para reservas ya confirmadas, canceladas o rechazadas, los botones no estarán disponibles.

---

## 9. Cómo Aceptar o Rechazar una Reserva

### 9.1. Identificar reservas pendientes

Las reservas con estado **"Pending"** (badge amarillo) requieren tu atención. Puedes identificarlas de tres maneras:

- En la tarjeta de **"Today's Check-ins"** del dashboard, que indica cuántas están "pending confirmation" (ejemplo: "6 pending confirmation").
- En la tabla de reservas, filtrando por estado "Pending".
- En el detalle de cada reserva, donde el badge "Pending" se muestra en amarillo.

### 9.2. Aceptar una reserva

1. Accede al detalle de la reserva pendiente (ver sección 8).
2. Revisa cuidadosamente: datos del huésped, fechas de check-in y check-out, tipo de habitación, número de huéspedes y el monto total.
3. Verifica que la habitación esté disponible para las fechas indicadas.
4. Haz clic en el botón azul **"Accept"** ubicado en la esquina inferior derecha.
5. El sistema actualizará el estado a **"Confirmed"** (badge verde) y enviará automáticamente una notificación al huésped por email y push notification (si tiene la app móvil).

### 9.3. Rechazar una reserva

1. Accede al detalle de la reserva pendiente.
2. Haz clic en el botón **"Reject"** ubicado a la izquierda del botón Accept.
3. Se te solicitará ingresar un **motivo de rechazo** (campo obligatorio). Motivos comunes: habitación no disponible por mantenimiento, error en la tarifa publicada, overbooking.
4. Confirma el rechazo.
5. El estado cambiará a **"Rejected"** y el sistema procesará automáticamente el reembolso al huésped (si ya se había cobrado). El huésped será notificado con el motivo proporcionado.

### 9.4. Consideraciones importantes

- **Tiempo de respuesta:** Se recomienda confirmar o rechazar dentro de las primeras 2 horas para garantizar una buena experiencia al huésped.
- **Auditoría:** Cada acción queda registrada en el historial de la reserva con tu nombre de usuario, fecha, hora e IP.
- **Impacto en métricas:** Un alto porcentaje de rechazos puede afectar negativamente la visibilidad de tu hotel en los resultados de búsqueda de TravelHub y tu indicador de Avg. Rating en Quick Stats.

---

## 10. Cómo Consultar Reportes de Ingresos

### 10.1. Acceder a los reportes

1. En el menú lateral izquierdo, haz clic en **"Reports"** (ícono de gráfico de barras). La opción se resaltará con fondo azul indicando que es la sección activa.
2. Se abrirá la pantalla **"Incoming Report"** con el mensaje *"Welcome back! Here's what's happening at your hotel today."*

### 10.2. Tarjetas de métricas de ingresos

En la parte superior del reporte verás **dos tarjetas de métricas**:

| Tarjeta | Valor de ejemplo | Indicador |
|---------|-----------------|-----------|
| **Avg. Daily Revenue** | $2,975 | ↑ +8.3% from last month |
| **Monthly Revenue** | $89,240 | ↑ +18% from last month |

Cada tarjeta incluye una flecha de tendencia (verde hacia arriba cuando el valor creció, roja hacia abajo si disminuyó) con el porcentaje de variación respecto al mes anterior.

### 10.3. Gráfico de Revenue Overview

Debajo de las métricas encontrarás la sección **"Revenue Overview"** con el subtítulo *"Monthly revenue for the last 6 months"*.

El gráfico se presenta como un **diagrama de barras verticales** de color azul donde:

- El **eje horizontal** muestra los meses (Jan, Feb, Mar, Apr, May, Jun).
- El **eje vertical** muestra los montos en USD ($0, $20,000, $40,000, $60,000, $80,000).
- Cada barra representa los ingresos del mes correspondiente.
- Puedes pasar el cursor sobre cada barra para ver el valor exacto.

En la esquina superior derecha del gráfico encontrarás controles de:

- **Período:** Selector "Last 6 months" (desplegable para cambiar el rango).
- **Moneda:** Selector "USD" para cambiar la moneda de visualización.

### 10.4. Tabla de Daily Revenue Report

Debajo del gráfico, la sección **"Daily Revenue Report"** con el subtítulo *"Track your daily income and booking performance"* presenta una tabla detallada:

| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| **Date** | Fecha del día con el día de la semana. | Feb 28, 2026 — Friday |
| **Bookings** | Número de reservas recibidas ese día. | 18 |
| **Rooms Sold** | Cantidad de habitaciones vendidas. | 24 |
| **Revenue** | Ingresos totales del día. | $5,760 |
| **Avg. Rate** | Tarifa promedio por habitación vendida. | $240 |
| **Status** | Estado del ingreso (Paid o Pending). | Paid (verde) / Pending (amarillo) |

En la parte superior de la tabla, los filtros permiten configurar: período ("Last 30 days"), moneda ("USD").

### 10.5. Exportar reportes

En la esquina superior derecha de la tabla de Daily Revenue encontrarás **dos botones de exportación**:

| Botón | Formato | Uso recomendado |
|-------|---------|----------------|
| **PDF** | Documento PDF | Para impresión, reportes gerenciales y archivado. |
| **Excel** | Archivo .xlsx | Para análisis detallado, tablas dinámicas y cálculos personalizados. |

Haz clic en el botón correspondiente y el archivo se descargará automáticamente con los datos del reporte según los filtros activos.

---

## 11. Cómo Gestionar Tarifas y Precios (Pricing Management)

### 11.1. Acceder a la gestión de precios

1. En el menú lateral izquierdo, haz clic en **"Pricing"** (ícono de etiqueta de precio). La opción se resaltará con fondo azul.
2. Se abrirá la pantalla **"Pricing Management"** con el subtítulo *"Create, edit, and manage room rates and discounts"*.

### 11.2. Controles superiores

En la parte superior de la pantalla encontrarás:

- **Campo de búsqueda:** Con placeholder *"Search by room type..."* para buscar rápidamente un tipo de habitación.
- **Selector de moneda:** Dropdown "USD" para elegir la moneda de visualización.
- **Selector de temporada:** Dropdown "All Seasons" para filtrar tarifas por temporada.
- **Botón "+ New Rate":** Botón azul para crear una nueva tarifa.
- **Botón "Bulk Edit":** Para editar múltiples tarifas simultáneamente.

### 11.3. Tabla de tipos de habitación y tarifas

La tabla principal muestra todos los tipos de habitación con sus tarifas:

| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| **Room Type** | Nombre de la categoría y código del tipo de habitación. | Superior Double — Room Type 101 |
| **Capacity** | Número máximo de huéspedes. | 2 guests |
| **Base Rate** | Tarifa base por noche (precio original sin descuentos). | $240/night |
| **Discount** | Descuento aplicado, mostrado como badge de color. | 15% OFF (badge verde) o "No discount" (badge gris) |
| **Final Rate** | Tarifa final después de aplicar el descuento. | $204 |
| **Status** | Estado de la tarifa: Active (verde) o Inactive (gris). | Active |
| **Actions** | Botones para editar o gestionar la tarifa. | Íconos de edición |

**Ejemplo de tipos de habitación del diseño:**

| Tipo | Código | Capacidad | Tarifa Base | Descuento | Tarifa Final | Estado |
|------|--------|-----------|-------------|-----------|-------------|--------|
| Superior Double | Room Type 101 | 2 guests | $240/night | 15% OFF | $204 | Active |
| Deluxe Suite | Room Type 201 | 4 guests | $420/night | No discount | $420 | Active |
| Standard Room | Room Type 001 | 2 guests | $180/night | 10% OFF | $162 | Active |
| Junior Suite | Room Type 301 | 3 guests | $320/night | 20% OFF | $256 | Active |
| Executive Suite | Room Type 401 | 4 guests | $580/night | No discount | $580 | Inactive |

La tabla incluye paginación en la parte inferior (ejemplo: "Showing 1-5 of 12 room types") con controles de navegación.

### 11.4. Crear una nueva tarifa

1. Haz clic en el botón azul **"+ New Rate"** en la esquina superior derecha.
2. Completa el formulario con:

| Campo | Descripción |
|-------|-------------|
| **Room Type** | Selecciona o crea un tipo de habitación (nombre y código). |
| **Capacity** | Número de huéspedes que soporta la habitación. |
| **Base Rate** | Precio base por noche. |
| **Currency** | Moneda en la que se publica la tarifa. |

3. Haz clic en **"Save"** para guardar la nueva tarifa.

### 11.5. Editar una tarifa existente

1. En la columna **"Actions"** de la tabla, haz clic en el ícono de edición junto a la tarifa que deseas modificar.
2. Modifica los campos necesarios (precio, capacidad, etc.).
3. Haz clic en **"Save changes"**.
4. La nueva tarifa se reflejará inmediatamente en el portal web y la app móvil para los viajeros.

### 11.6. Aplicar o remover descuentos

Los descuentos aparecen como **badges de color** en la columna "Discount". Para aplicar un descuento:

1. Haz clic en el ícono de edición de la tarifa deseada.
2. En el campo de descuento, ingresa el **porcentaje** (ejemplo: 15%).
3. La columna **"Final Rate"** se calculará automáticamente (Base Rate × (1 - Descuento%)).
4. Guarda los cambios.

Para remover un descuento, edita la tarifa y establece el descuento en 0% o selecciona "No discount".

### 11.7. Activar o desactivar una tarifa

La columna **"Status"** muestra si una tarifa está **Active** (verde) o **Inactive** (gris). Para cambiar el estado:

1. Haz clic en el ícono de acciones de la tarifa.
2. Selecciona "Activate" o "Deactivate".
3. Las tarifas inactivas no serán visibles para los viajeros en el portal web ni la app móvil.

Esto es útil para bloquear temporalmente un tipo de habitación (por ejemplo, durante mantenimiento o renovaciones) sin eliminar la configuración de tarifa.

---

## 12. Cómo Configurar Reglas de Precios por Temporada

### 12.1. ¿Qué son las reglas de precios por temporada?

Debajo de la tabla de tarifas, encontrarás la sección **"Seasonal Pricing Rules"**, que te permite configurar modificadores automáticos de precio según la temporada del año. Esto es como tener un termostato inteligente para tus precios: sube automáticamente cuando llega el calor (temporada alta) y baja cuando llega el frío (temporada baja), sin que tengas que ajustar manualmente cada tarifa.

### 12.2. Controles de la sección

En la parte superior de las reglas estacionales encontrarás:

- **Selector "All Room Types":** Para aplicar las reglas a todos los tipos de habitación o filtrar por tipo específico.
- **Selector de moneda:** "USD" para referencia de los valores.
- **Botón "+ New Rate":** Para crear una nueva regla de temporada.

### 12.3. Estructura de la tabla de reglas

| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| **Season** | Nombre de la temporada con descripción. | High Season — Summer & Holidays |
| **Date Range** | Período de aplicación de la regla. | Dec 15 – Jan 15 |
| **Modifier** | Porcentaje de ajuste sobre la tarifa base. Positivo (+) para incremento, negativo (–) para reducción. | +35% |
| **Status** | Si la regla está activa o inactiva. | Active (badge verde) |
| **Actions** | Botones para editar o eliminar la regla. | Íconos de edición |

**Reglas de ejemplo del diseño:**

| Temporada | Descripción | Rango de Fechas | Modificador | Estado |
|-----------|-------------|-----------------|-------------|--------|
| **High Season** | Summer & Holidays | Dec 15 – Jan 15 | +35% | Active |
| **High Season** | Summer & Holidays | Jun 15 – Aug 31 | +35% | Active |
| **Low Season** | Off-peak periods | Feb 1 – May 31 | -20% | Active |
| **Low Season** | Off-peak periods | Sep 15 – Nov 30 | -20% | Active |

### 12.4. Cómo funciona el cálculo

Cuando una regla de temporada está activa:

- **High Season (+35%):** Si tu tarifa base de una Standard Room es $180/night, durante la temporada alta el precio final será $180 × 1.35 = **$243/night**.
- **Low Season (-20%):** Con la misma tarifa base, durante temporada baja sería $180 × 0.80 = **$144/night**.

Los descuentos por tipo de habitación (sección 11) se aplican **sobre la tarifa estacional**, es decir, se combinan. Si tienes un 10% OFF en la Standard Room durante temporada alta: $243 × 0.90 = **$218.70/night**.

### 12.5. Crear una nueva regla de temporada

1. Haz clic en **"+ New Rate"** en la sección de Seasonal Pricing Rules.
2. Completa:

| Campo | Descripción |
|-------|-------------|
| **Season Name** | Nombre descriptivo (ejemplo: "Semana Santa 2026"). |
| **Description** | Breve descripción del motivo de la regla. |
| **Date Range** | Fecha de inicio y fecha de fin de la temporada. |
| **Modifier (%)** | Porcentaje de ajuste. Usa + para incremento y – para reducción. |
| **Room Types** | Selecciona a qué tipos de habitación aplica (o "All Room Types"). |

3. Haz clic en **"Save"**.
4. La regla entrará en vigencia automáticamente cuando llegue la fecha de inicio configurada.

---

## 13. Preguntas Frecuentes (FAQ)

**¿Puedo gestionar varios hoteles desde una misma cuenta?**
Sí. Si administras múltiples propiedades, puedes cambiar entre ellas usando el dropdown en la esquina superior izquierda del portal (ver sección 5). Cada propiedad tiene sus propias métricas, reservas y tarifas independientes.

**¿Cómo se calcula la comisión de TravelHub?**
La comisión se pacta durante el proceso de asociación y se aplica sobre cada reserva completada. El porcentaje exacto depende del acuerdo comercial. Puedes ver el impacto en la sección de Reports.

**¿Qué pasa si necesito bloquear habitaciones por mantenimiento?**
Puedes cambiar el estado de una tarifa a "Inactive" en la sección de Pricing (ver sección 11.7). Esto evitará que los viajeros reserven ese tipo de habitación sin necesidad de eliminar la configuración.

**¿Cada cuánto se actualiza la sincronización con mi PMS?**
La integración con PMS se realiza en tiempo real a través de webhooks. Cuando marcas una habitación como ocupada en tu sistema, TravelHub lo refleja en segundos.

**¿En qué formatos puedo exportar los reportes?**
Los reportes están disponibles en **PDF** y **Excel**, accesibles desde los botones de exportación en la sección Reports (ver sección 10.5).

**¿Cómo afecta el rechazo de reservas a mi hotel?**
Un alto índice de rechazos puede impactar negativamente la visibilidad de tu hotel en los resultados de búsqueda y afectar indicadores como tu Avg. Rating y Return Rate visibles en las Quick Stats del Dashboard.

**¿Las reglas de temporada se aplican automáticamente?**
Sí. Una vez configurada una regla estacional con estado "Active", el modificador de precio se aplica automáticamente a todas las tarifas de los tipos de habitación seleccionados dentro del rango de fechas definido.

**¿Qué significa "Bulk Edit" en Pricing?**
El botón "Bulk Edit" permite modificar múltiples tarifas simultáneamente. Es útil cuando necesitas actualizar precios de todas las habitaciones (por ejemplo, un incremento general del 5% por inflación).

---

## 14. Glosario

| Término | Definición |
|---------|------------|
| **Dashboard** | Panel de control principal que muestra un resumen visual de las métricas e indicadores clave de tu hotel en la plataforma. |
| **Booking ID** | Código único de identificación de cada reserva (formato: #BK-XXXX). |
| **PMS (Property Management System)** | Sistema de gestión hotelera que utilizas internamente para administrar habitaciones, huéspedes y operaciones. TravelHub se integra con tu PMS para sincronizar disponibilidad en tiempo real. |
| **Webhook** | Mecanismo de comunicación en tiempo real entre sistemas. Cuando ocurre un evento en tu PMS, el webhook notifica automáticamente a TravelHub. |
| **MFA (Multi-Factor Authentication)** | Método de seguridad que requiere dos formas de verificación de identidad para acceder al portal (contraseña + código temporal). |
| **Base Rate** | Tarifa base por noche de una habitación antes de aplicar descuentos o modificadores de temporada. |
| **Final Rate** | Precio final que verá el viajero, después de aplicar descuentos y reglas de temporada sobre la tarifa base. |
| **Seasonal Modifier** | Porcentaje de ajuste (+/-) que se aplica automáticamente a las tarifas durante períodos específicos del año (temporada alta, baja). |
| **Occupancy Rate** | Porcentaje de habitaciones vendidas respecto al total disponible en un período determinado. |
| **Avg. Stay Duration** | Duración promedio de las estadías de los huéspedes en tu hotel, medida en días. |
| **Return Rate** | Porcentaje de huéspedes que reservan más de una vez en tu hotel (repeat guests). |
| **Bulk Edit** | Funcionalidad que permite modificar múltiples tarifas o configuraciones simultáneamente. |
| **Overbooking** | Situación en la que se venden más habitaciones de las disponibles. El sistema de TravelHub incluye mecanismos para prevenir esto. |
| **Onboarding** | Proceso de incorporación de un nuevo hotel a la plataforma TravelHub. |

---

## 15. Soporte y Contacto

Para soporte técnico y operativo del Portal de Hoteles:

- **Equipo de Partners:** Contacto principal para hoteles asociados. Disponible para consultas sobre onboarding, comisiones y acuerdos comerciales.
- **Soporte técnico:** Para problemas de acceso, integraciones PMS y errores del sistema.
- **Correo electrónico:** partners@travelhub.com
- **Horario de atención:** Lunes a viernes de 8:00 a.m. a 6:00 p.m. (hora local de cada país).
- **Soporte de emergencia:** Para situaciones críticas (caída del sistema, problemas de pago en tiempo real), disponible 24/7 a través de la línea de emergencia proporcionada durante el onboarding.

---

*Manual de Usuario — TravelHub Portal de Hoteles v2.0.0*
*Universidad de los Andes — MISW-4501 Proyecto Final — 2026*