# Manual de Usuario — TravelHub Aplicación Móvil

**Plataforma de Reservas de Hospedaje — iOS / Android**

---

| Dato | Detalle |
|------|---------|
| **Aplicación** | TravelHub — App Móvil (iOS / Android) |
| **Versión** | 2.0.0 |
| **Proyecto** | MISW-4501 / MISW-4502 — Proyecto Final |
| **Universidad** | Universidad de los Andes — Maestría en Ingeniería de Software |
| **Tecnología** | Cross-platform (Ionic + Angular) |
| **Fecha** | 2026 |

---

## Tabla de Contenidos

1. Introducción
2. Requisitos Previos e Instalación
3. Cómo Navegar por la App
4. Cómo Iniciar Sesión o Registrarte
5. Cómo Buscar un Hotel
6. Cómo Explorar los Resultados de Búsqueda
7. Cómo Explorar el Detalle de un Hotel
8. Cómo Reservar una Habitación
9. Cómo Consultar y Gestionar tus Reservas
10. Cómo Cancelar una Reserva
11. Cómo Usar el Check-in con Código QR
12. Cómo Usar las Notificaciones
13. Cómo Guardar Hoteles Favoritos
14. Uso Offline (Sin Conexión)
15. Preguntas Frecuentes (FAQ)
16. Glosario
17. Soporte y Contacto

---

## 1. Introducción

### 1.1. ¿Qué es TravelHub Móvil?

TravelHub Móvil es la aplicación para dispositivos iOS y Android que te permite buscar hospedaje, reservar habitaciones y gestionar tus viajes desde cualquier lugar. La app ofrece la misma funcionalidad que el portal web, con funcionalidades adicionales pensadas para la movilidad: notificaciones push en tiempo real, check-in mediante código QR, sección de favoritos y capacidad de búsqueda offline.

### 1.2. ¿Para quién es este manual?

Este manual está dirigido a **viajeros y usuarios finales** que utilizan la aplicación móvil de TravelHub en sus dispositivos iOS o Android.

### 1.3. ¿Qué puedes hacer con la app?

- Buscar hoteles por destino, fechas y categorías (Popular, Budget, Luxury, Beach).
- Explorar detalles, galerías de fotos, amenidades y reseñas de cada hotel.
- Reservar habitaciones con desglose de costos y política de cancelación flexible.
- Guardar hoteles como favoritos para acceso rápido.
- Consultar y gestionar tus reservas con filtros por estado.
- Recibir notificaciones push sobre confirmaciones, ofertas, recordatorios y pagos.
- Realizar check-in con código QR al llegar al hotel.
- Buscar hoteles incluso sin conexión a internet (modo offline).

---

## 2. Requisitos Previos e Instalación

### 2.1. Requisitos del dispositivo

| Plataforma | Requisito Mínimo |
|-----------|-----------------|
| **iOS** | iPhone con iOS 14 o superior |
| **Android** | Dispositivo con Android 10 (API 29) o superior |
| **Almacenamiento** | Mínimo 100 MB de espacio disponible |
| **Conectividad** | Conexión Wi-Fi o datos móviles |

### 2.2. Instalación

1. Abre la tienda de aplicaciones: **App Store** (iOS) o **Google Play Store** (Android).
2. Busca **"TravelHub"**.
3. Localiza la app con el logo oficial (ícono azul con símbolo ✦).
4. Toca **"Instalar"** (Android) o **"Obtener"** (iOS).
5. Una vez instalada, toca **"Abrir"** o busca el ícono de TravelHub en tu pantalla de inicio.

### 2.3. Permisos requeridos

| Permiso | Para qué se usa |
|---------|-----------------|
| **Notificaciones** | Recibir alertas sobre reservas, ofertas y recordatorios. |
| **Cámara** | Escanear el código QR para el check-in en el hotel. |
| **Ubicación** (opcional) | Mostrar hoteles cercanos a tu ubicación actual. |

---

## 3. Cómo Navegar por la App

### 3.1. Pantalla de carga (Splash Screen)

Al abrir la app, verás brevemente la pantalla de carga con el logo de **TravelHub** sobre fondo azul y el lema *"Your journey starts here"*, junto con un indicador de carga animado.

### 3.2. Barra de navegación inferior

La barra de navegación inferior es el menú principal de la app y está presente en todas las pantallas. Contiene **cuatro íconos**:

| Ícono | Nombre | Función |
|-------|--------|---------|
| 🔍 | **Search** | Pantalla principal de búsqueda de hoteles. Es la vista por defecto al iniciar la app. |
| ♡ | **Favorites** | Listado de hoteles que has guardado como favoritos. |
| 📅 | **Bookings** | Listado de tus reservas con filtros por estado. |
| 👤 | **Profile** | Tu perfil de usuario, configuración y opciones de cuenta. |

El ícono de la sección activa se resalta en azul.

### 3.3. Barra superior

En la pantalla principal, la barra superior muestra:

- Logo **✦ TravelHub** a la izquierda.
- Ícono de **campana** (🔔) para acceder a las notificaciones.
- Ícono de **perfil** (avatar circular) a la derecha.

### 3.4. Navegación hacia atrás

En las pantallas de detalle, resultados de búsqueda y submenús, encontrarás una **flecha de retroceso (←)** en la esquina superior izquierda para regresar a la pantalla anterior.

---

## 4. Cómo Iniciar Sesión o Registrarte

### 4.1. Pantalla de inicio de sesión ("Welcome Back")

Al abrir la app sin sesión activa, verás la pantalla con el título **"Welcome Back"** y el subtítulo *"Sign in to your TravelHub account"*.

**Formulario de inicio de sesión:**

| Campo | Placeholder | Ícono |
|-------|-------------|-------|
| **Email** | "Enter your email" | ✉ |
| **Password** | "Enter your password" | 🔒 |

1. Ingresa tu email y contraseña.
2. Toca el botón azul **"Sign In"**.

Si olvidaste tu contraseña, toca **"Forgot Password?"** ubicado debajo del botón.

En la parte inferior: *"Don't have an account? **Sign Up**"*.

### 4.2. Pantalla de registro ("Create Account")

Al tocar **"Sign Up"**, verás la pantalla con el título **"Create Account"** y el subtítulo *"Welcome to TravelHub — Create your account to start booking amazing hotels worldwide"*.

En la parte superior se muestra un **ícono azul circular con "+"**.

**Formulario de registro:**

| Campo | Placeholder | Ícono |
|-------|-------------|-------|
| **Full Name** | "Enter your full name" | 👤 |
| **Email Address** | "Enter your email" | ✉ |
| **Password** | "Create a password" | 🔒 (con ojo 👁 para mostrar/ocultar) |
| **Confirm Password** | "Confirm your password" | 🔒 (con ojo 👁) |

1. Completa todos los campos.
2. Marca la casilla **"I agree to the Terms of Service and Privacy Policy"** (ambos textos son enlaces que puedes consultar).
3. Toca el botón azul **"Create Account"**.

**Registro con redes sociales:** Debajo del botón, la sección *"Or continue with"* muestra botones de **Google** y **Facebook**.

En la parte inferior: *"Already have an account? **Sign In**"*.

---

## 5. Cómo Buscar un Hotel

### 5.1. La pantalla de búsqueda (Home)

La pantalla principal muestra un banner azul con:

- Título: **"Find Your Perfect Stay"**
- Subtítulo: *"Discover amazing hotels worldwide"*

### 5.2. Campos de búsqueda

Debajo del banner, los filtros se organizan de forma vertical adaptada al dispositivo:

| Campo | Ícono | Placeholder | Interacción |
|-------|-------|-------------|-------------|
| **Destination** | 📍 | "Where are you going?" | Toca para escribir o seleccionar ciudad. Incluye ícono de lupa (🔍). |
| **Check-in** | 📅 | "Select date" | Toca para abrir calendario desplegable. |
| **Check-out** | 📅 | "Select date" | Igual que Check-in. |
| **Guests & Rooms** | 👥 | "2 Adults • 1 Room" | Toca para ajustar cantidad de huéspedes y habitaciones con dropdown. |

**Calendario desplegable:** Al tocar Check-in o Check-out, se despliega un calendario con encabezado del mes (ejemplo: "June 2022") y flechas ◀ ▶ para navegar. Los días se muestran en cuadrícula S-M-T-W-T-F-S. El día seleccionado se resalta con un **círculo azul sólido** y el día actual con un **círculo con borde azul**.

### 5.3. Ejecutar la búsqueda

Toca el botón azul **"🔍 Search Hotels"** para ejecutar la búsqueda.

### 5.4. Categorías de filtrado rápido

Debajo del botón de búsqueda encontrarás **etiquetas horizontales desplazables** para filtrar por categoría:

| Categoría | Estilo |
|-----------|--------|
| **Popular** | Badge azul sólido (con ícono ★) — seleccionada por defecto. |
| **Budget** | Badge con ícono $ — hoteles económicos. |
| **Luxury** | Badge con ícono ♛ — hoteles de lujo. |
| **Beach** | Badge — hoteles de playa. |

Toca una categoría para filtrar los resultados. La categoría activa se muestra con fondo azul.

### 5.5. Sección "Recommended for You"

Debajo de las categorías, la sección **"Recommended for You"** con un enlace **"See All"** a la derecha muestra tarjetas horizontales desplazables de hoteles recomendados.

Cada tarjeta incluye: imagen del hotel con badge de rating (ejemplo: "4.8"), badge de oferta si aplica (ejemplo: "20% Off"), nombre, ubicación, precio ("Starting from $189 /night") y botón **"View"**.

---

## 6. Cómo Explorar los Resultados de Búsqueda

### 6.1. Pantalla de resultados

Al ejecutar la búsqueda, verás la pantalla **"Search Results"** con:

**Encabezado:** Fondo morado/azul con:

- Flecha de retroceso (←) e ícono de corazón (♡) para guardar la búsqueda.
- Título **"Search Results"**.
- Barra de resumen con los parámetros: *"📍 Paris • 2 guests • Dec 20-25"*.

**Controles de filtrado:** Cuatro botones horizontales:

| Botón | Función |
|-------|---------|
| **Filters** (azul, activo) | Abre opciones de filtrado avanzado. |
| **Sort** | Ordena resultados por relevancia, precio, etc. |
| **Price** | Filtra por rango de precio. |
| **Rating** | Filtra por calificación mínima. |

**Contador de resultados:** Texto indicando la cantidad (ejemplo: *"124 hotels found"*).

### 6.2. Tarjetas de resultado

Los resultados se muestran como **tarjetas verticales de ancho completo** (una debajo de otra, optimizadas para scroll en el dispositivo):

- **Imagen del hotel** ocupando la parte superior, con badge de calificación (ejemplo: ★ 4.8) en la esquina y ícono de favorito (♡).
- **Nombre del hotel** (ejemplo: "Le Grand Hotel Paris").
- **Ubicación** con ícono (ejemplo: "📍 Champs-Élysées, Paris").
- **Etiquetas de amenidades** (ejemplo: "Free WiFi", "Breakfast").
- **Precio** "Per night" a la izquierda (ejemplo: **$289**).
- **Botón azul "View Details"** a la derecha.

La barra de navegación inferior (Search, Favorites, Bookings, Profile) permanece visible.

---

## 7. Cómo Explorar el Detalle de un Hotel

### 7.1. Acceder al detalle

Toca **"View Details"** o **"View"** en cualquier tarjeta de hotel.

### 7.2. Galería de imágenes

La parte superior de la pantalla muestra una **galería de fotos a pantalla completa**. En la esquina inferior derecha, un indicador muestra tu posición en la galería (ejemplo: "📷 1/24"). Desliza horizontalmente para ver más fotos. Debajo de la imagen principal, se muestran **miniaturas** de las fotos adicionales.

**Botones de la galería (esquina superior derecha):**

- **←** Flecha de retroceso para volver.
- **♡** Guardar como favorito.
- **↗** Compartir.

### 7.3. Información del hotel

- **Nombre del hotel** (ejemplo: "Grand Luxury Resort & Spa").
- **Ubicación** (ejemplo: "📍 Bali, Indonesia").
- **Calificación** con badge dorado y etiqueta (ejemplo: ★ **4.8** Exceptional — 2,847 reviews).

### 7.4. Amenidades populares (Popular Amenities)

La sección **"Popular Amenities"** muestra las amenidades con íconos grandes y texto debajo:

| Amenidad | Ícono |
|----------|-------|
| Free WiFi | 📶 |
| Pool | 🏊 |
| Restaurant | 🍽️ |
| Gym | 🏋️ |
| Parking | 🅿️ |
| Spa | 💆 |

### 7.5. Precio y botón de reserva

En la parte inferior de la pantalla, de forma fija (sticky):

- **Precio por noche** a la izquierda (ejemplo: **$299** /night) con texto "Taxes and fees included".
- **Botón azul "Book Now"** a la derecha para iniciar la reserva.

---

## 8. Cómo Reservar una Habitación

### 8.1. Desde el detalle del hotel

1. En la pantalla de detalle, toca el botón azul **"Book Now"** en la barra inferior.
2. Se mostrará el panel de reserva con los siguientes campos (que puedes editar):

| Campo | Valor de ejemplo |
|-------|-----------------|
| **Check-in** | 2024-12-20 |
| **Check-out** | 2024-12-23 |
| **Guests** | 1 Adult |
| **Room Type** | Standard Room |

3. Revisa el **desglose de costos**:

| Concepto | Monto |
|----------|-------|
| Tarifa ($299 × 3 nights) | $897 |
| Service fee | $45 |
| Taxes | $67 |
| **Total** | **$1,009** |

4. Lee la sección **"Flexible Cancellation"**: *"Free cancellation until 24 hours before check-in. After that, cancel before check-in and get a 50% refund."*

5. Los mensajes **"Secure booking"** y **"Free cancellation"** confirman la seguridad del proceso.

6. Toca el botón azul **"Book Now"** para confirmar.

### 8.2. Confirmación

Tras el procesamiento exitoso, recibirás:

- Una pantalla de confirmación con tu número de reserva (formato: #TH-XXXXX).
- Un email de confirmación.
- Una notificación push en la app.

---

## 9. Cómo Consultar y Gestionar tus Reservas

### 9.1. Acceder a tus reservas

Toca el ícono **"Bookings"** (📅) en la barra de navegación inferior.

### 9.2. Filtrar por estado con pestañas

En la parte superior de la pantalla **"My Reservations"** encontrarás **cuatro pestañas**:

| Pestaña | Significado |
|---------|-------------|
| **All (4)** | Todas las reservas. Pestaña activa con fondo azul. |
| **Upcoming (2)** | Reservas futuras. |
| **Completed (1)** | Estadías finalizadas. |
| **Cancelled (1)** | Reservas canceladas. |

### 9.3. Tarjetas de reserva

Cada reserva se muestra como una tarjeta con:

- **Imagen del hotel** en la parte superior.
- **Nombre del hotel** y **ubicación** con ícono de pin.
- **Badge de estado** en color:
  - **Confirmed** (verde)
  - **Upcoming** (azul)
  - **Completed** (gris)
  - **Cancelled** (rojo)
- **Fechas** con ícono de calendario (ejemplo: "📅 Dec 20 – 25") y **duración** con ícono de luna (ejemplo: "🌙 5 nights").
- **Total Price** (ejemplo: "$1,250").
- **Botón "View Details"** azul.

### 9.4. Ver detalle de una reserva

Toca **"View Details"** para ver la información completa: galería de fotos, amenidades del hotel, estado de la reserva (badge "Upcoming"), desglose de costos, política de cancelación y opciones disponibles.

---

## 10. Cómo Cancelar una Reserva

### 10.1. Acceder a la cancelación

1. Dirígete a **"Bookings"** en la barra inferior.
2. Selecciona la pestaña **"Upcoming"**.
3. Toca **"View Details"** en la reserva que deseas cancelar.

### 10.2. Pantalla de detalle con botón de cancelación

En la vista de detalle de la reserva, verás:

- La galería de fotos del hotel con indicador "1/24".
- El nombre del hotel con badge **"Upcoming"** (azul).
- Las fechas de la estadía (ejemplo: "Dec 20 – 25 — 5 nights").
- Un botón **"Check in"** con ícono QR (si aplica).
- La sección de amenidades populares.
- El desglose de costos con Total.
- La sección **"Flexible Cancellation"**.
- Un botón rojo **"Cancel"** en la parte inferior.

### 10.3. Confirmar la cancelación

1. Toca el botón rojo **"Cancel"**.
2. Aparecerá un **modal emergente (popup)** superpuesto con:
   - Título: **"Cancel booking"**
   - Mensaje: *"No refund after cancellation. Would you continue?"* (varía según la política).
   - Dos botones:
     - **"ACCEPT"** (botón con borde): Confirma la cancelación.
     - **"CANCEL"** (botón azul sólido): Cierra el popup y mantiene la reserva.

3. Si tocas **"ACCEPT"**, la reserva se cancelará y su estado cambiará a "Cancelled" en tu listado.
4. Recibirás un email y una notificación push confirmando la cancelación.

---

## 11. Cómo Usar el Check-in con Código QR

El check-in con código QR es una funcionalidad exclusiva de la aplicación móvil. Es como tener tu tarjeta de embarque digital pero para tu hotel: presentas tu código al llegar y listo.

### 11.1. ¿Cuándo está disponible?

El botón de check-in QR aparece en el detalle de la reserva cuando:

- La reserva tiene estado **"Upcoming"** o **"Confirmed"**.
- Estás dentro del rango de fecha del check-in (generalmente 24 horas antes).
- El hotel tiene habilitada la funcionalidad de check-in digital.

### 11.2. Cómo hacer check-in

1. Dirígete a **"Bookings"** y toca **"View Details"** en tu reserva.
2. En la pantalla de detalle, localiza el botón **"Check in"** con ícono de código QR (visible debajo de las fechas de la estadía, a la derecha).
3. Toca el botón. Se generará un código QR único en tu pantalla.
4. Al llegar al hotel, presenta el código en el escáner del lobby.
5. Recibirás una notificación confirmando tu check-in exitoso.

### 11.3. Consideraciones

- Aumenta el brillo de la pantalla para facilitar la lectura del escáner.
- Si el escáner no lee el código, muestra el número de reserva al personal de recepción.
- El código QR funciona offline si fue generado previamente con conexión.

---

## 12. Cómo Usar las Notificaciones

### 12.1. Acceder a las notificaciones

Toca el **ícono de campana** (🔔) en la barra superior de la pantalla principal. Se abrirá la pantalla **"Notifications"** con un ícono de menú (⋮) en la esquina superior derecha.

### 12.2. Tipos de notificaciones

Las notificaciones se agrupan cronológicamente en tres secciones:

**Today:**

| Tipo | Ícono | Ejemplo |
|------|-------|---------|
| **Flight Booking Confirmed** | ✈️ (azul) | "Your flight to Paris has been confirmed. Check-in opens 24 hours before." — 2 hours ago |
| **Special Offer: 20% Off** | 🏷️ (verde) | "Book your next hotel stay and get 20% off. Limited time offer!" — 5 hours ago |

**Yesterday:**

| Tipo | Ícono | Ejemplo |
|------|-------|---------|
| **Reminder: Check-in Available** | 🔔 (azul) | "Your hotel check-in is now available. Reservation #TH-12345" — Yesterday at 3:45 PM |
| **Rate Your Recent Stay** | ⭐ (rojo) | "How was your stay at Grand Hotel? Share your experience." — Yesterday at 10:20 AM |

**This Week:**

| Tipo | Ícono | Ejemplo |
|------|-------|---------|
| **Payment Reminder** | ⚠️ (rojo) | "Your payment for booking #TH-12340 is due in 2 days." — 3 days ago |
| **Boarding Pass Ready** | 🎫 (naranja) | "Your boarding pass for flight TH-789 is ready to download." — 5 days ago |

Cada notificación se muestra como una tarjeta con ícono de color a la izquierda, título en negrita, mensaje descriptivo y tiempo transcurrido.

---

## 13. Cómo Guardar Hoteles Favoritos

### 13.1. Guardar un hotel como favorito

Puedes guardar hoteles como favoritos de dos formas:

- **Desde los resultados de búsqueda:** Toca el **ícono de corazón** (♡) en la esquina de la tarjeta del hotel.
- **Desde el detalle del hotel:** Toca el **ícono de corazón** (♡) en la barra superior de la galería de fotos.

Cuando un hotel está guardado como favorito, el corazón se rellena de color.

### 13.2. Consultar tus favoritos

Toca el ícono **"Favorites"** (♡) en la barra de navegación inferior. Verás un listado de todos los hoteles que has guardado, con su imagen, nombre, ubicación y precio.

### 13.3. Remover un favorito

Toca nuevamente el ícono de corazón en cualquier hotel guardado para removerlo de tu lista de favoritos.

---

## 14. Uso Offline (Sin Conexión)

### 14.1. ¿Qué funciona sin internet?

| Funcionalidad | Disponible Offline |
|---------------|-------------------|
| Ver tus reservas guardadas | ✓ Sí |
| Ver detalles de hoteles previamente visitados | ✓ Sí |
| Mostrar código QR de check-in (generado previamente) | ✓ Sí |
| Buscar nuevos hoteles | ✗ No |
| Hacer nuevas reservas | ✗ No |
| Ver notificaciones nuevas | ✗ No |

### 14.2. Sincronización automática

Cuando el dispositivo recupera la conexión, la app se sincroniza automáticamente: actualiza estados de reservas, descarga notificaciones nuevas y envía acciones pendientes.

---

## 15. Preguntas Frecuentes (FAQ)

**¿La app es gratuita?**
Sí. TravelHub Móvil se descarga gratuitamente. Solo pagas por las reservas que realices.

**¿Necesito crear una cuenta nueva si ya uso el portal web?**
No. Tu cuenta de TravelHub es la misma para web y móvil. Usa las mismas credenciales o inicia sesión con Google/Facebook.

**¿Qué significan las categorías Popular, Budget, Luxury y Beach?**
Son filtros rápidos que te permiten ver hoteles agrupados por tipo: populares entre viajeros, económicos, de lujo o ubicados en playa. Toca una categoría para aplicar el filtro.

**¿Puedo tener la app en dos dispositivos?**
Sí, puedes iniciar sesión en múltiples dispositivos con la misma cuenta. Tus reservas y favoritos se sincronizan automáticamente.

**¿Qué es "Flexible Cancellation"?**
Es la política de cancelación estándar: cancela gratis hasta 24 horas antes del check-in; después, obtén un reembolso del 50%.

**¿Qué significan los botones "ACCEPT" y "CANCEL" en el modal de cancelación?**
Puede parecer contraintuitivo: **"ACCEPT"** confirma que SÍ deseas cancelar la reserva, mientras que **"CANCEL"** cierra el popup y NO cancela tu reserva (la mantiene activa).

**¿Por qué no puedo hacer check-in con QR en ciertos hoteles?**
No todos los hoteles tienen habilitado el check-in digital. Depende de la integración del hotel con TravelHub. En esos casos, usa el check-in tradicional con tu número de reserva.

---

## 16. Glosario

| Término | Definición |
|---------|------------|
| **Push Notification** | Mensaje que la app envía directamente a tu dispositivo, incluso cuando está cerrada, para informarte de eventos relevantes. |
| **Código QR** | Código de barras bidimensional que almacena los datos de tu reserva. Se escanea con la cámara del dispositivo o un lector. |
| **Splash Screen** | Pantalla de carga que aparece brevemente al abrir la app, mostrando el logo y lema de TravelHub. |
| **Badge** | Etiqueta visual con color que indica el estado de una reserva, la calificación de un hotel o una categoría. |
| **Sticky Bar** | Barra fija en la parte inferior de la pantalla de detalle que muestra el precio y el botón "Book Now", visible sin importar cuánto hagas scroll. |
| **Flexible Cancellation** | Política que permite cancelar gratis hasta 24 horas antes del check-in, con reembolso parcial del 50% después de ese plazo. |
| **Cross-platform** | Tecnología que permite que la app funcione en iOS y Android con código compartido (Ionic + Angular). |
| **Modo Offline** | Capacidad de acceder a información previamente cargada sin conexión a internet. |

---

## 17. Soporte y Contacto

Si experimentas problemas con la aplicación móvil:

- **Dentro de la app:** Accede a **Profile → Ayuda y soporte**.
- **Correo electrónico:** soporte@travelhub.com
- **Horario de atención:** Lunes a viernes de 8:00 a.m. a 6:00 p.m. (hora local).
- **Para problemas técnicos:** Incluye en tu reporte el modelo de tu dispositivo, versión del sistema operativo y descripción del error.

---

*Manual de Usuario — TravelHub Aplicación Móvil v2.0.0*
*Universidad de los Andes — MISW-4501 Proyecto Final — 2026*