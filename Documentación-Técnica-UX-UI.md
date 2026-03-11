# Documentación Técnica UX/UI — TravelHub v2.0

**Proyecto:** Transformación Digital de la Plataforma de Reservas Hoteleras  
**Versión del documento:** 2.0  
**Fecha:** Marzo 2026  
**Fuente de diseño:** [Figma – Proyecto Final](https://www.figma.com/design/aiZz5Fw4SG7TISpxRbyRJn/Proyecto-Final)  
**Audiencia:** Equipo completo (Diseño + Desarrollo + Stakeholders)  
**Restricción tecnológica:** Angular (Web) + Ionic (Móvil) — desarrollo cross-platform

---

## 1. Guía de Estilos (Design Tokens)

Los design tokens son las unidades atómicas del sistema visual — piensa en ellos como el "ADN" de la interfaz. Si todos los componentes heredan estos valores, la consistencia visual se mantiene automáticamente entre Web y Móvil.

### 1.1 Paleta de Colores

| Token | Hex | Uso principal |
|-------|-----|---------------|
| `--color-primary` | `#2563EB` | Botones principales, enlaces, hero backgrounds, tab activo (Iniciar sesión, Buscar hoteles, Reservar ahora, Confirmar y pagar) |
| `--color-primary-dark` | `#1D4ED8` | Estados hover/pressed de botones primarios |
| `--color-primary-light` | `#DBEAFE` | Background de campos seleccionados, highlights suaves |
| `--color-secondary` | `#F59E0B` | Rating con estrellas, badges destacados |
| `--color-success` | `#10B981` | Confirmación de reserva ("¡Reserva confirmada!"), estados confirmados, badge QR |
| `--color-warning` | `#F59E0B` | Estados pendientes (Upcoming badge) |
| `--color-error` | `#EF4444` | Acciones destructivas (Cancel), estados cancelados, validación de formularios |
| `--color-neutral-900` | `#111827` | Texto principal (títulos h1-h3, nombres de hotel) |
| `--color-neutral-700` | `#374151` | Texto secundario (subtítulos, descripciones, labels de formulario) |
| `--color-neutral-500` | `#6B7280` | Texto terciario (placeholders, metadata, timestamps) |
| `--color-neutral-200` | `#E5E7EB` | Bordes de inputs, separadores, divisores de secciones |
| `--color-neutral-100` | `#F3F4F6` | Fondos de cards, backgrounds de filtros, sidebar de checkout |
| `--color-neutral-50` | `#F9FAFB` | Fondo general de la aplicación |
| `--color-white` | `#FFFFFF` | Fondo de cards, modales, superficies elevadas, navbar |

### 1.2 Tipografía

| Token | Valor | Uso |
|-------|-------|-----|
| `--font-family` | `Inter, system-ui, sans-serif` | Fuente base para toda la aplicación |
| `--font-h1` | 32px / Bold (700) | Título principal ("Encuentra tu hotel perfecto", nombre hotel en detalle) |
| `--font-h2` | 28px / Semibold (600) | Secciones ("Hoteles disponibles", "Habitaciones disponibles") |
| `--font-h3` | 24px / Semibold (600) | Nombres de hoteles en cards, títulos de formulario ("Completar reserva") |
| `--font-h4` | 20px / Medium (500) | Subtítulos, precios destacados, nombres de habitación |
| `--font-body` | 17px / Regular (400) | Texto corrido, labels de formularios, descripciones |
| `--font-body-sm` | 16px / Regular (400) | Texto secundario en cards, amenities tags, info de contacto |
| `--font-caption` | 14px / Regular (400) | Metadata, badges, info complementaria ("por noche desde", "Impuestos incluidos") |
| `--font-overline` | 12px / Medium (500) | Labels pequeños, tab bar labels, chips de filtro |

### 1.3 Espaciado (Spacing Scale — 4px grid)

| Token | Valor | Uso |
|-------|-------|-----|
| `--space-xs` | 4px | Espaciado mínimo entre ícono y texto |
| `--space-sm` | 8px | Padding interno de badges, gap entre elementos inline |
| `--space-md` | 12px | Gap entre items en listas, padding de tags |
| `--space-lg` | 16px | Padding lateral de pantalla (móvil), gap entre secciones menores |
| `--space-xl` | 20px | Padding de cards, margen entre secciones |
| `--space-2xl` | 24px | Separación entre secciones principales, padding de contenedor web |
| `--space-3xl` | 32px | Margen superior de contenido, separación de bloques grandes |
| `--space-4xl` | 48px | Padding horizontal del contenedor principal web (desktop) |

### 1.4 Bordes y Sombras

| Token | Valor | Uso |
|-------|-------|-----|
| `--radius-sm` | 8px | Badges, tags de amenities, chips de filtro, thumbnails |
| `--radius-md` | 12px | Inputs, botones, cards de hotel, cards de habitación |
| `--radius-lg` | 16px | Cards principales, modales, contenedores de formulario |
| `--radius-xl` | 24px | Hero section de búsqueda (web), contenedor SearchForm |
| `--radius-full` | 9999px | Avatares, botones circulares, indicadores de tab |
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Cards de hotel en lista, inputs |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.1)` | Navbar flotante, bottom navigation, SearchForm |
| `--shadow-lg` | `0 10px 25px rgba(0,0,0,0.15)` | Modales, date picker, dropdowns |
| `--shadow-xl` | `0 20px 40px rgba(0,0,0,0.2)` | Hero overlay en web |

### 1.5 Breakpoints Responsive

| Token | Valor | Plataforma |
|-------|-------|-----------|
| `--bp-mobile` | 375px | App móvil (Ionic) base width |
| `--bp-tablet` | 768px | Tablet / móvil landscape |
| `--bp-desktop` | 1024px | Desktop — layout de dos columnas |
| `--bp-wide` | 1280px | Desktop ancho — contenedor máximo web |

### 1.6 Iconografía

Iconos estilo **outline** con trazo de 1.5-2px. Librería recomendada: **Ionicons** (nativo de Ionic) o **Lucide Icons** como alternativa.

Iconos identificados: Search, Heart, Calendar, MapPin, Star, Users, ChevronDown/Up, ArrowLeft, Bell, QrCode, Filter, Sort, Wifi, Car (parking), Utensils (restaurant), Dumbbell (gym), Waves (pool/spa), CreditCard, Shield (PayPal), Building (transferencia), Eye/EyeOff (toggle password), Mail, Phone, User, Lock, Check, X.

---

## 2. Catálogo de Componentes UI Reutilizables

Los componentes reutilizables son los bloques LEGO del sistema: piezas estandarizadas que se ensamblan para construir cada pantalla. Al usar Angular + Ionic, estos componentes se comparten entre web y móvil.

### 2.1 Botones (Button)

| Variante | Apariencia | Uso | Dimensiones |
|----------|-----------|-----|-------------|
| **Primary** | Fondo `--color-primary`, texto blanco, bold | "Buscar hoteles", "Reservar ahora", "Iniciar sesión", "Confirmar y pagar", "Continuar al pago" | h: 48-56px, radius: 12px, full-width o auto |
| **Secondary / Outline** | Borde `--color-primary`, fondo transparente | "Ver detalles", filtros activos, "Ver todas las amenidades" | h: 40-44px, radius: 12px |
| **Text / Link** | Sin borde ni fondo, texto primary | "Ver todos", "Olvidaste tu contraseña?", "Leer más" | h: auto |
| **Destructive** | Fondo `--color-error`, texto blanco | "Cancelar reserva" | h: 56px, radius: 12px |
| **Icon Button** | Circular, fondo blanco con sombra | Favoritos (heart), back (arrow), share, QR | 36-40px, radius: full |
| **Chip / Filter** | Borde neutro, fondo blanco, ícono + texto | "Filtros", ordenamiento, categorías | h: 36-44px, radius: 20px |
| **Social Auth** | Borde neutro, ícono del proveedor + texto | "Google", "Facebook" (login social) | h: 48px, radius: 12px |
| **Tab Button** | Activo: fondo primary, texto blanco. Inactivo: borde, texto neutro | "Iniciar sesión" / "Registrarse" en auth | h: 44px, radius: 8px |

### 2.2 Card de Hotel (HotelCard)

Componente central, utilizado en Home, Search Results y Bookings en ambas plataformas.

**Variante Web — Resultado de búsqueda:**
- Layout horizontal: imagen a la izquierda (aprox. 280×200px) + contenido a la derecha
- Nombre del hotel (h3), ubicación con ícono MapPin, rating (Star + número + "opiniones")
- Tags de amenidades (Wifi gratis, Estacionamiento, Piscina)
- Footer: precio en moneda local (ej: "$780,000") + label "por noche desde" + botón link a detalle

**Variante Móvil — Recomendación (Home):**
- Layout vertical: imagen arriba (343×192px), contenido abajo
- Badge opcional ("Featured", "20% Off"), botón favorito superpuesto
- Nombre, ubicación, rating, precio + botón "View"

**Variante — Reserva (My Reservations):**
- Imagen + estado (Confirmed/Upcoming/Completed/Cancelled) como StatusBadge
- Fechas + duración + precio total + botón "View Details"

**Props del componente:**
```typescript
interface HotelCard {
  imageUrl: string;
  name: string;
  location: string;
  rating?: number;
  reviewsCount?: number;
  pricePerNight?: number;
  totalPrice?: number;
  currency?: 'COP' | 'USD' | 'MXN' | 'ARS' | 'CLP' | 'PEN';
  badge?: { text: string; type: 'featured' | 'discount' | 'status' };
  amenities?: string[];
  dates?: { checkIn: string; checkOut: string };
  nights?: number;
  status?: 'confirmed' | 'upcoming' | 'completed' | 'cancelled';
  variant: 'recommendation' | 'search-result' | 'booking';
  isFavorite?: boolean;
  onFavoriteToggle?: () => void;
  onViewDetails?: () => void;
}
```

### 2.3 Card de Habitación (RoomCard) — Nuevo componente (Web + Móvil)

Presente en la pantalla de detalle del hotel y en "Habitaciones disponibles".

- Layout horizontal en web: imagen izquierda + info derecha
- Nombre de habitación (ej: "Habitación Standard", "Habitación Deluxe")
- Especificaciones: capacidad ("2-3 huéspedes"), tamaño ("30 m²"), cama
- Amenidades específicas de la habitación (Wifi gratis, Vista al mar, Aire acondicionado)
- Rating de la habitación
- Precio por noche (ej: "$279,960 COP/noche")
- Botón "Reservar ahora" (Primary)

```typescript
interface RoomCard {
  imageUrl: string;
  name: string;
  capacity: string;
  size: string;
  amenities: string[];
  rating?: number;
  pricePerNight: number;
  currency: string;
  onReserve: () => void;
}
```

### 2.4 Formulario de Búsqueda (SearchForm)

**Variante Web (Hero):**
- Contenedor con fondo primary gradient/overlay sobre imagen hero
- Título centrado: "Encuentra tu hotel perfecto" + subtítulo "Miles de opciones en un solo lugar"
- Campos en fila horizontal: Destino | Check-in | Check-out | Huéspedes | N° habitaciones
- Botón "Buscar hoteles" (Primary, full-width debajo de los campos)

**Variante Móvil (Home):**
- Contenedor con fondo blanco, sombra, border radius
- Campos apilados verticalmente
- Botón "Search Hotels" (Primary, full-width)

### 2.5 Formulario de Checkout (CheckoutForm) — Nuevo componente (Web)

Layout de dos columnas en desktop:

**Columna izquierda — Datos de la reserva:**
- Sección "Fechas de tu estadía": Check-in, Check-out (readonly, pre-filled)
- Sección "Huéspedes": Adultos, Niños (selectores)
- Sección "Información del huésped": Nombre, Apellidos, Email, Teléfono
- Sección "Solicitudes especiales (opcional)": textarea

**Columna derecha — Resumen:**
- Imagen del hotel + nombre + ubicación + rating
- Desglose de precios: precio por noche × cantidad de noches, impuestos
- Línea "Total" destacada
- Botón "Continuar al pago" (Primary)

### 2.6 Selector de Método de Pago (PaymentSelector) — Nuevo componente (Web + Móvil)

- Radio buttons con íconos para cada método: Tarjeta de crédito/débito (CreditCard), PayPal (Shield), Transferencia bancaria (Building)
- Al seleccionar tarjeta: campos de número, nombre en tarjeta, fecha expiración, CVV
- Al seleccionar PayPal: botón "Continuar con PayPal" (color PayPal)
- Resumen de costos: Subtotal, Impuestos, Total a pagar
- Checkbox "Acepto términos de política de cancelación"
- Botón "Confirmar y pagar" (Primary)

### 2.7 Pantalla de Confirmación (BookingConfirmation) — Nuevo componente

- Banner de éxito: "¡Reserva confirmada!" con subtítulo "Tu reserva ha sido procesada exitosamente"
- Código de reserva con badge de acción (ej: "TH-2024-00123" + botón QR/copiar)
- Card con imagen del hotel + nombre + dirección + rating
- Detalles de la estadía: Check-in (fecha, hora), Check-out (fecha, hora), Huéspedes, N° habitaciones
- Plan de estadía: tipo de habitación, desayuno, precio desglosado, total
- Alerta de confirmación por email: "Hemos enviado los detalles de tu reserva al correo..."
- Estado de pago: "Completado"

### 2.8 Barra de Navegación (Navbar)

**Web (Desktop):**
- Logo TravelHub a la izquierda
- Links de navegación central (si aplica)
- Botones derecha: idioma/moneda selector, avatar/usuario, "Crear cuenta" (outline) o "Mi perfil" + "Cerrar sesión"

**Móvil (BottomTabBar):**
- 4 tabs fijos: Search, Favorites, Bookings, Profile
- Altura: 72px, íconos 20×20px, labels 12px
- Activo: `--color-primary`, Inactivo: `--color-neutral-500`

### 2.9 Componentes Secundarios Compartidos

| Componente | Descripción | Uso |
|------------|-------------|-----|
| **RatingBadge** | Star icon + número + "(X opiniones)" | Cards de hotel, detalle |
| **AmenityTag** | Chip: ícono + texto (ej: "Wifi gratis", "Estacionamiento", "Piscina") | Cards, detalle de hotel |
| **AmenityIcon** | Ícono en círculo + label debajo | Grid de amenities en Property Detail |
| **StatusBadge** | Texto + color (Confirmed=verde, Upcoming=ámbar, Completed=gris, Cancelled=rojo) | Reservas |
| **ReviewCard** | Avatar + nombre + rating + fecha + texto | Reseñas en detalle |
| **NotificationItem** | Ícono en círculo + título + mensaje + timestamp + dot unread | Notificaciones (Móvil) |
| **DatePicker** | Calendario mensual con navegación prev/next | Selección check-in/check-out |
| **AlertDialog** | Modal: headline + mensaje + botones Negative/Positive | Cancelación de reserva |
| **ImageGallery** | Imagen principal grande + thumbnails (5) + contador "1/24" | Detalle propiedad |
| **InputField** | Label + input con ícono leading + ícono trailing | Formularios (Login, Register, Checkout) |
| **PriceDisplay** | Precio grande + moneda + label "por noche" o "/noche" | Cards, detalle, checkout |
| **BookingCodeBadge** | Código de reserva (ej: "TH-2024-00123") + botón copiar/QR | Confirmación |
| **AuthTabs** | Tabs "Iniciar sesión" / "Registrarse" con indicador activo | Pantalla de autenticación web |

---

## 3. Inventario de Pantallas por Plataforma

### 3.1 Portal Web — Viajero (Desktop, Angular)

| # | ID | Nombre | Descripción funcional (basada en capturas del diseño) |
|---|-----|--------|------------------------------------------------------|
| W01 | Login/Register | Autenticación | Navbar con logo TravelHub + botón "Crear cuenta". Modal/pantalla centrada con AuthTabs ("Iniciar sesión" / "Registrarse"). Formulario de login: Email (con ícono), Contraseña (con toggle visibilidad), checkbox "Recordarme", link "¿Olvidaste tu contraseña?", botón "Iniciar sesión" (Primary). Login social: Google + Facebook. Link a Registrarse. Formulario de registro: campos similares con confirmación de password. |
| W02 | Home / Search | Página principal | Navbar con logo + usuario. Hero section con fondo primary/imagen: título "Encuentra tu hotel perfecto", subtítulo "Miles de opciones en un solo lugar". SearchForm horizontal: Destino, Check-in, Check-out, Huéspedes, N° habitaciones. Botón "Buscar hoteles". Debajo: sección "Hoteles disponibles" con contador de resultados + botón "Filtros". Grid/lista de HotelCards con precio en moneda local (COP). |
| W03 | Property Detail | Detalle de hotel | Navbar con breadcrumb. Nombre del hotel ("Hotel Charleston Cartagena") + rating + ubicación. Galería de imágenes (imagen principal + 4 thumbnails). Tags de amenidades (Wifi gratis, Estacionamiento, Piscina). Sección "Habitaciones disponibles" con lista de RoomCards (Standard, Deluxe) mostrando capacidad, tamaño, amenidades, precio y botón "Reservar ahora". |
| W04 | Room Detail | Habitaciones disponibles (expandido) | Vista más detallada de las habitaciones con imágenes individuales, descripción completa, rating por habitación, lista detallada de amenidades, política de cancelación. Botón "Reservar ahora" por habitación. Desglose de precio total al fondo. |
| W05 | Checkout | Completar reserva | Título "Completar reserva" + subtítulo. Layout 2 columnas. Izquierda: Fechas (pre-filled), Huéspedes (selectores), Info del huésped (Nombre, Apellidos, Email, Teléfono), Solicitudes especiales. Derecha: card de resumen con imagen hotel, desglose de precios (tarifa base × noches, impuestos, total), datos del hotel. Botón "Continuar al pago". |
| W06 | Payment | Método de pago | Título "Método de pago" + subtítulo. Izquierda: PaymentSelector con opciones (Tarjeta crédito/débito seleccionada por default, PayPal, Transferencia). Campos de tarjeta: Número, Nombre, Expiración, CVV. Derecha: resumen actualizado (Subtotal, Impuestos, Fecha check-in, Total a pagar). Checkbox T&C + Botón "Confirmar y pagar". |
| W07 | Confirmation | Reserva confirmada | Banner "¡Reserva confirmada!" con ícono de éxito. BookingCodeBadge (ej: "TH-2024-00123") + botón QR/descargar. Card con imagen del hotel + nombre + dirección. Detalles de estadía (check-in/out con fecha y hora). Plan de estadía (habitación, desayuno, precios). Total pagado. Estado "Completado". Alerta de email de confirmación. |

### 3.2 Aplicación Móvil — Viajero (375px, Ionic/Angular)

| # | ID | Nombre | Descripción funcional |
|---|-----|--------|-----------------------|
| M01 | Start | Splash Screen | Logo TravelHub, ícono central, tagline "Your journey starts here". Transición automática. |
| M02 | Login | Iniciar sesión | Título "Iniciar sesión". AuthTabs (Iniciar sesión / Registrarse). Formulario: Email, Contraseña (con toggle), checkbox "Recordarme", link "¿Olvidaste tu contraseña?", botón "Iniciar sesión". Login social: Google + Facebook. |
| M03 | Register | Crear cuenta | Campos: Full Name, Email, Password, Confirm Password. Checkbox T&C. Botón "Create Account". Login social. |
| M04 | Home | Pantalla principal | Header con logo + avatar. Título "Encuentra tu hotel" + subtítulo "Miles de opciones en Colombia". SearchForm vertical (destino, fechas, huéspedes). Botón "Buscar hoteles". Sección "Hoteles disponibles" con contador + filtros. HotelCards verticales. BottomTabBar. |
| M05 | Property Detail | Detalle hotel | Nombre del hotel + rating + ubicación. ImageGallery. Amenidades. Sección "Habitaciones disponibles" con RoomCards (nombre, capacidad, tamaño, amenidades, precio, botón "Reservar ahora"). |
| M06 | Room Detail | Detalle habitación | Vista detallada de habitación seleccionada con imagen, specs, precio desglosado. |
| M07 | Checkout | Completar reserva | Formulario scrollable: Fechas (pre-filled), Check-in/Check-out, Huéspedes, Info del huésped (Nombre, Apellidos, Email, Teléfono). Botón "Continuar al pago". |
| M08 | Payment | Método de pago | PaymentSelector (Tarjeta crédito, PayPal, Transferencia). Campos de pago según selección. Resumen de costos. Botón "Confirmar y pagar". |
| M09 | Confirmation | Reserva confirmada | Banner "¡Reserva confirmada!". BookingCodeBadge + QR. Imagen hotel + detalles. Desglose de precios. Estado "Completado". |
| M10 | Search Results | Resultados | Header con búsqueda resumida. Filtros. Contador. Lista de HotelCards. BottomTabBar. |
| M11 | Bookings | Mis reservaciones | Filtros: All, Upcoming, Completed, Cancelled. Lista de HotelCards variante booking. |
| M12 | Booking Detail | Detalle reserva | Info completa de reserva + QR check-in + botón "Cancel". |
| M13 | Booking Cancel | Cancelación | Overlay + AlertDialog para confirmar cancelación. |
| M14 | Notifications | Notificaciones | Lista agrupada por fecha. NotificationItems con indicadores de no leído. |
| M15 | Pick Date | Selector fecha | Modal/overlay con calendario mensual. |

### 3.3 Portal de Hoteles (Desktop, Angular) — Pantallas esperadas

Basado en los requerimientos del proyecto (no se encontró diseño Figma específico para esta plataforma en los archivos del proyecto):

| # | ID | Nombre | Descripción funcional esperada |
|---|-----|--------|---------------------------------|
| H01 | Login | Autenticación hotel | Login diferenciado para usuarios tipo "hotel". Credenciales asociadas al PMS/propiedad. |
| H02 | Dashboard | Dashboard de reservas | Vista ejecutiva: KPIs (reservas del día, ingresos del mes, ocupación). Lista filtrable de reservas (por fecha, estado, cliente). Búsqueda rápida por código de reserva. |
| H03 | Reservation Detail | Detalle de reserva | Información completa del huésped + reserva. Botones "Confirmar" / "Rechazar". Historial de cambios auditado. |
| H04 | Revenue Report | Reporte de ingresos | Gráfico de barras/líneas de ingresos por mes. Tabla detallada con filtros. Exportación a PDF/Excel. |
| H05 | Rate Management | Gestión de tarifa | CRUD de tarifas por tipo de habitación. Creación de descuentos (% o monto fijo). Período de vigencia. Vista previa del precio calculado. |

---

## 4. Mapeo: Pantallas → Historias de Usuario → Endpoints API

### 4.1 Módulo: Autenticación y Autorización

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| W01 / M02 — Login | **HU-AUTH-01:** Como viajero registrado, quiero iniciar sesión con email y contraseña, para acceder a mis reservas y datos personales. | `POST /api/v1/auth/login` | AuthN / AuthZ |
| W01 / M03 — Register | **HU-AUTH-02:** Como viajero nuevo, quiero crear una cuenta con nombre, email y contraseña, para poder realizar reservas. | `POST /api/v1/auth/register` | AuthN / AuthZ |
| W01 / M02 — Login Social | **HU-AUTH-03:** Como viajero, quiero registrarme con Google o Facebook, para un proceso más rápido. | `POST /api/v1/auth/social/{provider}` | AuthN / AuthZ |
| H01 — Login Hotel | **HU-AUTH-04:** Como administrador de hotel, quiero iniciar sesión en el portal de hoteles, para gestionar mis reservas y tarifas. | `POST /api/v1/auth/hotel/login` | AuthN / AuthZ (RBAC) |

### 4.2 Módulo: Catálogo de Oferta (Motor de Búsqueda)

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| W02 / M04 — Home | **HU-CAT-01:** Como viajero, quiero ver hoteles destacados al ingresar, para descubrir opciones sin buscar. | `GET /api/v1/catalog/featured` | Catálogo |
| W02 / M04 — Search | **HU-CAT-02:** Como viajero, quiero buscar hospedajes por destino, fechas, huéspedes y habitaciones, para ver opciones disponibles. | `GET /api/v1/catalog/search?city={}&checkIn={}&checkOut={}&guests={}&rooms={}` | Catálogo |
| W02 / M10 — Filters | **HU-CAT-03:** Como viajero, quiero filtrar y ordenar resultados por precio, rating y amenidades, para encontrar el hotel ideal. | `GET /api/v1/catalog/search?sort={}&minPrice={}&maxPrice={}&amenities={}` | Catálogo |
| W03 / M05 — Property Detail | **HU-CAT-04:** Como viajero interesado, quiero ver el detalle del hotel (fotos, ubicación, amenidades, rating), para evaluar si me conviene. | `GET /api/v1/catalog/properties/{propertyId}` | Catálogo |
| W03-W04 / M05-M06 — Rooms | **HU-CAT-05:** Como viajero, quiero ver las habitaciones disponibles con sus características, capacidad y precio, para elegir la mejor opción. | `GET /api/v1/catalog/properties/{propertyId}/rooms?checkIn={}&checkOut={}` | Catálogo + Tarifa |

### 4.3 Módulo: Gestión de Reservas

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| W04 / M06 — Reservar ahora | **HU05 (existente):** Como viajero que encontró un hospedaje disponible, quiero crear una reserva seleccionando habitación, fechas y huéspedes, para asegurar mi estancia y proceder al pago en menos de 3 segundos. | `POST /api/v1/reservations` (carrito temporal 15 min) | Reservas |
| W05 / M07 — Checkout | **HU-RES-02:** Como viajero, quiero completar mis datos personales y confirmar la reserva, para proceder al pago. | `PUT /api/v1/reservations/{reservationId}/guest-info` | Reservas |
| M11 — My Bookings | **HU-RES-03:** Como viajero, quiero consultar la lista de mis reservas filtrando por estado, para hacer seguimiento de mis viajes. | `GET /api/v1/reservations?status={}&page={}` | Reservas |
| M12 — Booking Detail | **HU-RES-04:** Como viajero, quiero ver el detalle de una reserva (hotel, fechas, precio, estado), para revisar mi viaje. | `GET /api/v1/reservations/{reservationId}` | Reservas |
| M13 — Cancel | **HU-RES-05:** Como viajero, quiero cancelar mi reservación, para recibir reembolso según la política del hotel. | `PATCH /api/v1/reservations/{reservationId}/cancel` | Reservas |
| H02-H03 — Dashboard Hotel | **HU-RES-06:** Como administrador de hotel, quiero ver y gestionar las reservas de mi propiedad (confirmar/rechazar), para mantener mi operación organizada. | `GET /api/v1/hotel/reservations` + `PATCH /api/v1/hotel/reservations/{id}/status` | Reservas |

### 4.4 Módulo: Gestión de Tarifa

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| W03-W04 / M05-M06 — Precio | **HU-TAR-01:** Como viajero, quiero ver el precio por noche en mi moneda local con impuestos, para conocer el costo real. | `GET /api/v1/pricing/calculate?propertyId={}&roomId={}&checkIn={}&checkOut={}&currency={}` | Tarifa |
| H05 — Rate Management | **HU-TAR-02:** Como administrador de hotel, quiero crear y editar tarifas por tipo de habitación con descuentos, para optimizar mis ingresos. | `POST/PUT /api/v1/hotel/rates` + `POST /api/v1/hotel/rates/{id}/discounts` | Tarifa |

### 4.5 Módulo: Gestión de Medios de Pago

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| W06 / M08 — Payment | **HU-PAG-01:** Como viajero, quiero seleccionar un método de pago (tarjeta, PayPal, transferencia) y completar el pago de forma segura, para confirmar mi reservación. | `POST /api/v1/payments` (evento asíncrono) | Facturación / Pagos (desacoplado) |
| W07 / M09 — Confirmation | **HU-PAG-02:** Como viajero, quiero recibir la confirmación de mi reserva con código de referencia y detalles, para tener un comprobante. | `GET /api/v1/reservations/{id}/confirmation` | Reservas + Notificaciones |

### 4.6 Módulo: Gestión Check-In

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| M12 / W07 — QR | **HU-CHK-01:** Como viajero con reserva confirmada, quiero generar un QR de check-in, para registrar mi llegada sin esperar en recepción. | `GET /api/v1/checkin/{reservationId}/qr` | Check-In |

### 4.7 Módulo: Notificaciones (Solo Móvil)

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| M14 — Notifications | **HU-NOT-01:** Como viajero, quiero recibir notificaciones sobre mis reservas (confirmación, recordatorio check-in, ofertas), para estar informado. | `GET /api/v1/notifications` + Push notifications | Notificaciones |

### 4.8 Módulo: Reportes (Solo Portal Hoteles)

| Pantalla | Historia de Usuario | Endpoint(s) API | Módulo Backend |
|----------|---------------------|-----------------|----------------|
| H04 — Revenue Report | **HU-REP-01:** Como administrador de hotel, quiero ver reportes de ingresos por mes con gráficos y tabla, para analizar mi desempeño financiero. | `GET /api/v1/hotel/reports/revenue?from={}&to={}&format={}` | Análisis de datos |

---

## 5. Flujos de Navegación Principales

### 5.1 Flujo de Búsqueda y Reserva — Web (Happy Path)

```
W01 Login → W02 Home/Search → [Buscar hoteles] → W02 Resultados
→ W03 Property Detail → [Seleccionar habitación: "Reservar ahora"]
→ W05 Checkout → [Completar datos] → W06 Payment → [Confirmar y pagar]
→ W07 Confirmation (¡Reserva confirmada!)
```

### 5.2 Flujo de Búsqueda y Reserva — Móvil (Happy Path)

```
M01 Start → M02 Login → M04 Home → [Buscar] → M10 Search Results
→ M05 Property Detail → [Reservar ahora] → M07 Checkout
→ M08 Payment → M09 Confirmation
```

### 5.3 Flujo de Gestión de Reserva — Móvil

```
M04 Home → Bookings Tab → M11 My Bookings → [Tap reserva]
→ M12 Booking Detail → { QR Check-in | Cancelar → M13 AlertDialog }
```

### 5.4 Flujo del Portal de Hoteles

```
H01 Login → H02 Dashboard → [Seleccionar reserva] → H03 Reservation Detail
→ { Confirmar | Rechazar }
H02 Dashboard → H04 Revenue Report → [Exportar PDF/Excel]
H02 Dashboard → H05 Rate Management → [Crear/Editar tarifa + Descuento]
```

---

## 6. Consideraciones Técnicas para Implementación

### 6.1 Internacionalización (i18n) — Hallazgo Clave

El diseño web está localizado en **español** con datos reales de Colombia (Hotel Charleston Cartagena, precios en COP). El diseño móvil tiene textos en **inglés**. Esto confirma la necesidad de i18n completa:

- Todos los textos deben estar en archivos de traducción (es, en como mínimo)
- Las monedas deben adaptarse por país: COP (Colombia), PEN (Perú), MXN (México), ARS (Argentina), CLP (Chile), USD (Ecuador)
- Formatos de fecha deben adaptarse por locale (DD/MM/YYYY para LATAM)
- Angular tiene soporte nativo de i18n; considerar también ngx-translate para flexibilidad

### 6.2 Arquitectura Frontend — Angular + Ionic

La restricción tecnológica define Angular + Ionic. Esto permite compartir componentes entre web y móvil. La estructura recomendada de módulos Angular sería:

- `SharedModule`: Componentes reutilizables (HotelCard, RoomCard, SearchForm, Button, InputField, etc.)
- `AuthModule`: Login, Register, Social Auth
- `CatalogModule`: Home, Search Results, Property Detail, Room Detail
- `BookingModule`: Checkout, Payment, Confirmation, My Bookings, Booking Detail
- `NotificationsModule`: (solo móvil)
- `HotelPortalModule`: Dashboard, Reservations, Rates, Reports (módulo lazy-loaded separado)

### 6.3 Relación con la Arquitectura Backend

Todas las llamadas pasan por el **API Gateway** → AuthN/AuthZ (JWT) → Módulos de negocio (Catálogo, Tarifa, Check-In, Reservas, Facturación). El servicio de **Pagos es independiente** y comunica vía eventos asíncronos. Los sistemas externos (PMS de hoteles) se integran via webhooks para sincronización en tiempo real.

### 6.4 Responsive Design

Enfoque **Mobile-First**: diseño base 375px → adaptación a tablet (768px) → desktop (1024px+). En web, las pantallas W05-W06 usan layout de dos columnas. Las búsquedas en web usan layout horizontal del SearchForm vs. vertical en móvil. Los mismos componentes Angular se adaptan vía CSS media queries y directivas de Ionic.

---

*Documento generado con base en los diseños Figma (páginas Móvil y Web), los PDFs exportados del proyecto (DiseñoWebExportdeFigma.pdf, DiseñoMovilExportdeFigma.pdf), el enunciado del proyecto, la estrategia de pruebas, y el acta de constitución del proyecto TravelHub.*