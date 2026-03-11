# Documentación Técnica UX/UI — TravelHub v2.0

**Proyecto:** Transformación Digital de la Plataforma de Reservas Hoteleras  
**Versión del documento:** 3.0 (Actualizada con los 3 diseños Figma)  
**Fecha:** Marzo 2026  
**Fuente de diseño:** [Figma – Proyecto Final](https://www.figma.com/design/aiZz5Fw4SG7TISpxRbyRJn/Proyecto-Final)  
**Audiencia:** Equipo completo (Diseño + Desarrollo + Stakeholders)  
**Stack:** Angular (Web/Portal Hoteles) + Ionic (Móvil)

---

## 1. Guía de Estilos (Design Tokens)

Los design tokens son como el "ADN" de la interfaz visual. Si cada componente hereda estos valores, la consistencia se mantiene automáticamente entre las 3 plataformas (Web, Móvil, Portal Hoteles).

### 1.1 Paleta de Colores

| Token | Hex | Uso principal |
|-------|-----|---------------|
| `--color-primary` | `#2563EB` | Botones principales, hero backgrounds, sidebar activa (Portal), tabs activos, links |
| `--color-primary-dark` | `#1D4ED8` | Hover/pressed de botones primarios |
| `--color-primary-light` | `#DBEAFE` | Background de campos seleccionados, highlights, badge "Popular" |
| `--color-success` | `#10B981` | Badge "Confirmed", indicadores positivos (+12%, +18%), badge "Active" en tarifas |
| `--color-warning` | `#F59E0B` | Badge "Pending", estrella de rating, badge "Upcoming", badge "20% Off" |
| `--color-error` | `#EF4444` | Badge "Cancelled", "Rejected", botón "Cancel", alertas, badges "OFF" |
| `--color-info` | `#3B82F6` | Badge "Upcoming" (variante), íconos informativos, dot de notificación no leída |
| `--color-neutral-900` | `#111827` | Texto principal (títulos, nombres de hotel, KPIs) |
| `--color-neutral-700` | `#374151` | Texto secundario (subtítulos, labels, nombres de columna en tablas) |
| `--color-neutral-500` | `#6B7280` | Texto terciario (placeholders, timestamps, metadata) |
| `--color-neutral-200` | `#E5E7EB` | Bordes de inputs/tablas, separadores, divisores |
| `--color-neutral-100` | `#F3F4F6` | Fondos de cards, filas alternadas en tablas, sidebar Portal |
| `--color-neutral-50` | `#F9FAFB` | Fondo general de la app |
| `--color-white` | `#FFFFFF` | Fondo de cards, modales, superficies elevadas, navbar, área principal Portal |

### 1.2 Tipografía

| Token | Valor | Uso |
|-------|-------|-----|
| `--font-family` | `Inter, system-ui, sans-serif` | Fuente base en las 3 plataformas |
| `--font-h1` | 32px / Bold (700) | Título principal de pantalla, nombre de hotel en detalle |
| `--font-h2` | 28px / Semibold (600) | Secciones ("Recommended Hotels", "Popular Amenities", "Dashboard Overview") |
| `--font-h3` | 24px / Semibold (600) | Nombres de hotel en cards, títulos de formulario, "Reservations" |
| `--font-h4` | 20px / Medium (500) | Precios destacados ($299), nombres de habitación, KPI values |
| `--font-body` | 16-17px / Regular (400) | Texto corrido, labels, descripciones, contenido de tabla |
| `--font-body-sm` | 14px / Regular (400) | Texto en cards, amenity tags, metadata de tabla, emails |
| `--font-caption` | 12px / Regular (400) | Labels pequeños, timestamps, "+12% from last month", tab bar labels |
| `--font-kpi` | 36-40px / Bold (700) | Números grandes en dashboard KPIs (247, $89,240, 28, 22) |

### 1.3 Espaciado (4px Grid)

| Token | Valor | Uso |
|-------|-------|-----|
| `--space-xs` | 4px | Gap mínimo entre ícono y texto |
| `--space-sm` | 8px | Padding de badges, gap entre tags |
| `--space-md` | 12px | Padding de chips, gap entre rows en tabla |
| `--space-lg` | 16px | Padding lateral (móvil), gap entre secciones menores |
| `--space-xl` | 20px | Padding de cards, margen entre componentes |
| `--space-2xl` | 24px | Separación de secciones, padding del sidebar Portal |
| `--space-3xl` | 32px | Margen de contenedores principales |
| `--space-4xl` | 48px | Padding horizontal del contenedor web desktop |

### 1.4 Bordes y Sombras

| Token | Valor | Uso |
|-------|-------|-----|
| `--radius-sm` | 8px | Badges, tags, chips, thumbnails, rows de tabla |
| `--radius-md` | 12px | Inputs, botones, cards, KPI cards (Portal) |
| `--radius-lg` | 16px | Cards principales, modales, contenedores de formulario |
| `--radius-xl` | 24px | Hero section, SearchForm web |
| `--radius-full` | 9999px | Avatares, botones circulares, indicadores de notificación |
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Cards, inputs, filas de tabla |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.1)` | Navbar, bottom tab, sidebar, KPI cards |
| `--shadow-lg` | `0 10px 25px rgba(0,0,0,0.15)` | Modales, date picker, dropdowns, booking sidebar |

### 1.5 Iconografía

Estilo **outline** (trazo 1.5-2px). Librería recomendada: **Ionicons** (Ionic) / **Lucide Icons**.

Íconos identificados por plataforma: Search, Heart, Calendar, MapPin, Star, Users, ChevronDown, ArrowLeft, Bell, QrCode, Filter, Sort, Wifi, Car, Utensils, Dumbbell, Waves, CreditCard, Shield, Eye/EyeOff, Mail, Phone, User, Lock, Check, X, Share, Save/Bookmark, Download/Export, BarChart (reportes), DollarSign (pricing), Home (dashboard), Settings, MoreVertical (menú), Building (hotel selector).

---

## 2. Catálogo de Componentes UI Reutilizables

### 2.1 Botones (Button)

| Variante | Apariencia | Uso |
|----------|-----------|-----|
| **Primary** | Fondo primary, texto blanco, bold | "Search Hotels", "Book Now", "Sign In", "Accept", "Confirmar y pagar" |
| **Secondary/Outline** | Borde primary, fondo transparente | "View Details", "View All Hotels", filtros activos |
| **Destructive** | Fondo error, texto blanco | "Cancel", "Reject" (Portal) |
| **Text/Link** | Sin borde, texto primary | "See All", "Forgot Password?", "Load more reviews", "Write a review" |
| **Icon Button** | Circular, fondo blanco/transparente | Favorito (Heart), back, share, save, notificaciones |
| **Chip/Filter** | Redondeado, ícono + texto | "Filters" (relleno primary), "Sort", "Price", "Rating", "Popular", "Budget", "Luxury" |
| **Social Auth** | Borde, ícono proveedor + texto | "Google", "Facebook" |
| **Tab Active** | Fondo primary, texto blanco, rounded | Tab activo en "All (4)", "Iniciar sesión" |
| **Tab Inactive** | Borde, texto neutro | Tab inactivo |
| **Export** | Outline con ícono | "Export", "PDF", "Excel" (Portal Hoteles) |

### 2.2 Card de Hotel (HotelCard)

**Variante Web — Home (Recommended Hotels):**
- Layout vertical: imagen cuadrada arriba con badge de rating (ej: "4.8")
- Nombre del hotel, ubicación con MapPin, precio "/night", botón "Book Now"
- Grid de 4 columnas en desktop, 2 filas de 4

**Variante Web — Search Results:**
- Layout vertical en grid: imagen con rating badge, nombre, ubicación, precio "From $285/night", botón "View Details"
- Grid de 3 columnas con 2 filas, navbar con filtros (Filter, Sort)

**Variante Móvil — Recomendación:**
- Imagen (343×192px) con badge ("Featured", "20% Off") y botón favorito
- Nombre, ubicación, rating, precio, botón "View"

**Variante — My Bookings (Web + Móvil):**
- Imagen + StatusBadge + nombre + rating + fechas + duración + precio total + "View Details"
- Tabs de filtro: All, Upcoming, Completed, Cancelled

**Props:**
```typescript
interface HotelCard {
  imageUrl: string;
  name: string;
  location: string;
  rating?: number;
  reviewsCount?: number;
  pricePerNight?: number;
  totalPrice?: number;
  currency?: string;
  badge?: { text: string; type: 'featured' | 'discount' | 'status' };
  status?: 'confirmed' | 'upcoming' | 'completed' | 'cancelled';
  variant: 'recommended' | 'search-result' | 'booking';
  isFavorite?: boolean;
}
```

### 2.3 Property Detail — Sidebar de Reserva (Web)

Componente lateral fijo en la pantalla de detalle (web). Contiene:

- Precio por noche grande ($299) + label "per night" + badge de descuento ("Save 15% with our winter special")
- Campo Check-in (date picker, formato YYYY-MM-DD)
- Campo Checkout (date picker)
- Campo Guests (selector: "1 Adult")
- Campo Room Type (selector: "Standard Room")
- Desglose: $299 × 3 nights = $897, Service fee $45, Taxes $67, **Total $1,009**
- Botón "Book Now" (Primary, full-width)
- Texto: "You won't be charged yet"
- Íconos de confianza: "Secure booking" + "Free cancellation"
- Sección "Flexible Cancellation" con política detallada

### 2.4 Property Detail — Contenido Principal (Web)

- Galería: imagen principal grande + 5 thumbnails + "View all 24 photos"
- Nombre del hotel + dirección completa + rating ("9.2 Exceptional" + "1,847 reviews") + botones "Save" y "Share"
- Grid de amenidades (9 íconos): Free WiFi, Free Parking, Pool, Fitness Center, Restaurant, Spa, 24/7 Concierge, Air Conditioning, Room Service + link "View all 32 amenities"
- Sección "About This Hotel": descripción larga en prosa
- Sección "Guest Reviews" con ratings por categoría (Cleanliness 9.4, Service 9.1, Location 9.3, Value 9.0) + ReviewCards con nombre, ubicación, fecha, texto, rating individual + botones "Write a review" y "Load more reviews"
- Panel lateral de notificaciones (slideout derecho)

### 2.5 Booking Detail con Cancel (Web)

- Misma estructura que Property Detail pero con estado "Upcoming" + fechas de reserva
- Sidebar muestra desglose de precio + botón "Cancel" (destructivo) en lugar de "Book Now"
- Sección "Flexible Cancellation" con política
- Modal "Cancel booking": "No refund after cancellation. Would you continue?" + botones "ACCEPT" / "CANCEL"

### 2.6 Formulario de Búsqueda (SearchForm)

**Web:**
- Hero azul con título "Find Your Perfect Stay" + subtítulo
- Campos en fila: Destination | Check-in (mm/dd/yyyy) | Check-out | Guests
- Botón "Search Hotels" (Primary, full-width debajo)

**Móvil:**
- Hero azul compacto + campos apilados: Destination, Check-in/Check-out (lado a lado), Guests & Rooms
- Botón "Search Hotels"

### 2.7 Barra de Navegación

**Web — Navbar:**
- Logo TravelHub (ícono + texto) izquierda
- Links: "Search", "Bookings"
- Derecha: selector de moneda (USD), "Account" o "Sign In" + "Sign Up"

**Móvil — BottomTabBar:**
- 4 tabs: Search (lupa), Favorites (corazón), Bookings (calendario), Profile (persona)
- Activo: primary. Inactivo: neutral-500

### 2.8 Componentes del Portal de Hoteles (Nuevos)

**SidebarNav (Portal):**
- Header: nombre del hotel ("Grand Plaza Hotel") + subtítulo ("Downtown Location")
- Logo TravelHub
- Menú principal con 3 items con íconos: Dashboard, Pricing, Reports
- Item activo: fondo primary, texto blanco
- Footer: avatar + nombre del manager ("John Smith, Hotel Manager")
- **Selector de hotel:** dropdown en la parte superior que permite cambiar entre propiedades (ej: "Grand Plaza Hotel Manhattan", "Maison Montmartre", "Le Grand Hotel Paris")

**KPICard (Portal Dashboard):**
- Título (ej: "Total Reservations"), valor grande (247), indicador de tendencia (+12% from last month, en verde)
- 4 KPIs en fila: Total Reservations (247), Monthly Revenue ($89,240), Today's Check-ins (28, con "6 pending confirmation"), Today's Check-outs (22, con "4 late check-outs")

**ReservationsTable (Portal):**
- Barra de búsqueda ("Search by guest name or booking ID...")
- Filtros: "Filter by date" (date picker), "Filter by status" (dropdown: Confirmed/Pending/Cancelled/Rejected)
- Botón "Export"
- Tabla con columnas: Booking ID, Guest Name (+ email + tipo habitación), Check In, Check Out, Status (badge con color)
- Paginación: "Showing 1-4 of 247 reservations"

**QuickStats (Portal):**
- Panel lateral con 4 métricas: Occupancy Rate (87%, barra de progreso), Avg. Rating (4.8), Avg. Stay Duration (2.4 days), Return Rate (34%)

**TodayHighlights (Portal):**
- Lista de bullets con eventos relevantes: "VIP guest arriving at 3 PM", "Maintenance in Room 204", "Conference booking for 50 guests"

**ReservationDetail (Portal):**
- Info del hotel (nombre + dirección + galería de fotos + link "View all 24 photos")
- Estado "Pending" como badge
- Datos de la reserva: Check-in, Check-out, Guests, Room Type
- Info del guest: "Sarah Johnson"
- Desglose de precio: $299 × 3 nights + Service fee + Taxes = Total $1,009
- Botones de acción: "Reject" (outline/destructivo) + "Accept" (Primary)

**RevenueReport (Portal):**
- 2 KPIs: Avg. Daily Revenue ($2,975, +8.3%), Monthly Revenue ($89,240, +18%)
- Gráfico de barras "Revenue Overview" — ingresos mensuales últimos 6 meses (Jan-Jun), con selector "Last 6 months" y toggle USD
- Tabla "Daily Revenue Report": Date, Bookings, Rooms Sold, Revenue, Avg. Rate, Status (Paid/Pending)
- Filtros: "Last 30 days", "USD"
- Botones de exportación: "PDF", "Excel"

**PricingManagement (Portal):**
- Búsqueda por tipo de habitación + selectores USD y "All Seasons"
- Tabla de Room Types: Room Type (nombre + ID + capacidad), Base Rate, Discount (badge "15% OFF", "10% OFF", "20% OFF" o "No discount"), Final Rate, Status (Active/Inactive), Actions (editar)
- Botones: "+ New Rate", "Bulk Edit"
- Sección "Seasonal Pricing Rules": Season (nombre + descripción), Date Range, Modifier (+35%, -20%), Status (Active), Actions
- Botón "+ New Rate" para temporadas

### 2.9 Componentes Secundarios Compartidos

| Componente | Descripción |
|------------|-------------|
| **RatingBadge** | Star + número (ej: "4.8") o "9.2 Exceptional" (web detalle) |
| **RatingBarChart** | Rating por categoría con barra (Cleanliness 9.4, Service 9.1...) — solo web detalle |
| **AmenityTag** | Chip: ícono + texto ("Free WiFi", "Breakfast") |
| **AmenityIcon** | Ícono en círculo + label (grid de amenidades en detalle) |
| **StatusBadge** | Badge con color: Confirmed (verde), Pending (amarillo), Upcoming (azul), Completed (gris), Cancelled (rojo), Rejected (rojo oscuro) |
| **ReviewCard** | Avatar + nombre + ubicación + fecha + texto + rating individual |
| **NotificationItem** | Ícono + dot de no leído + título + mensaje + timestamp |
| **DatePicker** | Calendario mensual con navegación (Jun 2022, S-M-T-W-T-F-S) |
| **AlertDialog** | Modal: "Cancel booking" + mensaje + botones Accept/Cancel |
| **ImageGallery** | Imagen principal + thumbnails + "View all 24 photos" |
| **InputField** | Label + ícono leading + input + ícono trailing (ej: eye toggle) |
| **PriceBreakdown** | Lista: tarifa × noches, service fee, taxes, **Total** |
| **TrendIndicator** | Flecha ↑/↓ + porcentaje + color (verde positivo, rojo negativo) |
| **ProgressBar** | Barra horizontal con porcentaje (ej: Occupancy 87%) |
| **PaginationControl** | "Showing 1-4 of 247" + botones de página |
| **DiscountBadge** | Badge: "15% OFF", "20% OFF", "Save 15%..." |

---

## 3. Inventario de Pantallas por Plataforma

### 3.1 Portal Web — Viajero (13 pantallas)

| # | ID | Nombre | Descripción funcional |
|---|-----|--------|-----------------------|
| W01 | Splash | Pantalla de carga | Logo TravelHub centrado + tagline "Your journey starts here" + spinner. |
| W02 | Login | Inicio de sesión | Centrado en pantalla. Email + Password + "Sign In" + "Forgot Password?" + "Don't have an account? Sign Up". |
| W03 | Register | Registro | Full Name, Email, Password (con toggle), Confirm Password. Checkbox T&C. "Create Account". Login social (Google, Facebook). Link "Already have an account? Sign In". |
| W04 | Home | Página principal | Navbar (TravelHub, Search, Bookings, Sign In, Sign Up). Hero azul "Find Your Perfect Stay". SearchForm horizontal. Sección "Recommended Hotels" con grid de 8 HotelCards (4×2) con rating, precio, "Book Now". Link "View All Hotels". |
| W05 | Home + DatePicker | Home con calendario | Misma pantalla con DatePicker overlay sobre el campo Check-in. |
| W06 | Search Results | Resultados | Navbar con filtros (Filter, Sort). Grid de 6 HotelCards (3×2) con rating, ubicación, precio "From $X/night", "View Details". Título: "127 hotels found in Paris". |
| W07 | Property Detail | Detalle de hotel | Layout 2 columnas. Izquierda: ImageGallery + nombre + dirección + rating "9.2 Exceptional" + saves/share + Amenities grid (9) + "About This Hotel" + Guest Reviews (ratings por categoría + ReviewCards). Derecha: Booking Sidebar ($299/night, fechas, guests, room type, desglose, "Book Now", cancellation policy). |
| W08 | Property Detail + Notifications | Detalle + panel notificaciones | Misma pantalla con slideout de notificaciones a la derecha (Today, Yesterday, This Week). |
| W09 | My Bookings | Mis reservaciones | Tabs: All, Upcoming, Completed, Cancelled. Lista de HotelCards con StatusBadge + rating + fechas + duración + precio total + "View Details". |
| W10 | Booking Detail | Detalle de reserva | Similar a Property Detail pero sidebar muestra estado "Upcoming" + fechas + desglose + botón "Cancel" (destructivo). Policy de cancelación flexible. |
| W11 | Booking Cancel | Modal cancelación | Overlay sobre Booking Detail: "Cancel booking — No refund after cancellation. Would you continue?" + botones "ACCEPT" / "CANCEL". |

### 3.2 Aplicación Móvil — Viajero (11 pantallas)

| # | ID | Nombre | Descripción funcional |
|---|-----|--------|-----------------------|
| M01 | Splash | Pantalla de carga | Logo TravelHub + tagline "Your journey starts here" + spinner. |
| M02 | Login | Inicio de sesión | "Welcome Back" + formulario (Email, Password) + "Sign In" + "Forgot Password?" + "Sign Up". |
| M03 | Register | Crear cuenta | Ícono persona + "Welcome to TravelHub" + campos (Full Name, Email, Password con toggle, Confirm Password) + checkbox T&C + "Create Account" + login social + "Sign In". |
| M04 | Home | Pantalla principal | Header (TravelHub + bell + avatar). Hero azul "Find Your Perfect Stay". SearchForm vertical. Chips de categoría (Popular, Budget, Luxury, Beach). "Recommended for You" con HotelCards verticales. BottomTabBar. |
| M05 | Home + DatePicker | Home con calendario | Overlay de DatePicker (Jun 2022) sobre SearchForm. |
| M06 | Notifications | Centro de notificaciones | Header "Notifications". Lista agrupada: Today, Yesterday, This Week. NotificationItems con dot de no leído. |
| M07 | Search Results | Resultados | Header "Search Results" con resumen ("Paris • 2 guests • Dec 20-25"). Chips de filtro (Filters activo, Sort, Price, Rating). "124 hotels found". HotelCards con rating, amenity tags, precio, "View Details". BottomTabBar. |
| M08 | Property Detail | Detalle de hotel | ImageGallery (1/24 + thumbnails). Nombre + ubicación + rating "4.8 Exceptional 2,847 reviews". Amenities grid (6: WiFi, Pool, Restaurant, Spa, Gym, Parking). Precio $299/night + "Taxes and fees included". Botón "Book Now". |
| M09 | My Bookings | Mis reservaciones | Header "My Reservations". Tabs (All 4, Upcoming 2, Completed 1, Cancelled 1). HotelCards con StatusBadge + fechas + noches + precio total + "View Details". |
| M10 | Booking Detail | Detalle de reserva | ImageGallery + nombre + ubicación + "Upcoming" badge + fechas + "5 nights" + QR code "Check in". Amenities. Precio total $1,250 + botón "Cancel". |
| M11 | Booking Cancel | Modal cancelación | Overlay sobre M10: "Cancel booking — No refund after cancellation. Would you continue?" + "ACCEPT" / "CANCEL". |

### 3.3 Portal de Hoteles (8 pantallas + variantes)

| # | ID | Nombre | Descripción funcional |
|---|-----|--------|-----------------------|
| H01 | Login | Autenticación hotel | "Welcome Back — Sign in to your TravelHub Hotels account". Email + Password + "Sign In" + "Forgot Password?". Diseño sencillo centrado. |
| H02 | Dashboard | Vista principal | Sidebar (hotel name + menú: Dashboard activo, Pricing, Reports + manager info). 4 KPIs en fila (Total Reservations, Monthly Revenue, Today Check-ins, Today Check-outs). ReservationsTable (búsqueda, filtros date/status, export, tabla con paginación). Panel Quick Stats (Occupancy 87%, Rating 4.8, Avg Stay 2.4 days, Return Rate 34%). Today's Highlights. |
| H03 | Dashboard + Hotel Selector | Dashboard con dropdown | Misma pantalla con dropdown abierto mostrando lista de hoteles del usuario (Grand Plaza Hotel Manhattan, Maison Montmartre, Le Grand Hotel Paris). |
| H04 | Dashboard + Status Filter | Dashboard con filtro | Dropdown de "Filter by status" abierto: Confirmed, Pending, Cancelled, Rejected. |
| H05 | Dashboard + Date Filter | Dashboard con calendario | DatePicker overlay sobre "Filter by date". |
| H06 | Reservation Detail | Detalle de reserva | Layout 2 columnas. Izquierda: nombre hotel + dirección + "Pending" badge + galería de fotos. Derecha: datos de reserva (Check-in/out, Guests, Room Type) + info del guest + desglose de precio ($1,009 total) + botones "Reject" / "Accept". |
| H07 | Revenue Report | Reporte de ingresos | Menú: Reports activo. 2 KPIs (Avg Daily Revenue $2,975, Monthly Revenue $89,240). Gráfico de barras "Revenue Overview" (6 meses). Tabla "Daily Revenue Report" (Date, Bookings, Rooms Sold, Revenue, Avg Rate, Status). Exportación PDF/Excel. |
| H08 | Pricing Management | Gestión de tarifas | Menú: Pricing activo. Filtros (búsqueda, USD, All Seasons). Tabla Room Types (tipo, capacidad, base rate, discount badge, final rate, status, actions) + botones "New Rate" y "Bulk Edit". Sección "Seasonal Pricing Rules" (Season, Date Range, Modifier %, Status, Actions). |

---

## 4. Mapeo: Pantallas → Historias de Usuario → Endpoints API

### 4.1 Módulo: Autenticación y Autorización

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| W02/M02 Login | **HU-AUTH-01:** Como viajero, quiero iniciar sesión con email y contraseña, para acceder a mis reservas. | `POST /api/v1/auth/login` |
| W03/M03 Register | **HU-AUTH-02:** Como viajero nuevo, quiero crear una cuenta, para realizar reservas. | `POST /api/v1/auth/register` |
| W03/M03 Social | **HU-AUTH-03:** Como viajero, quiero registrarme con Google o Facebook, para un proceso más rápido. | `POST /api/v1/auth/social/{provider}` |
| H01 Login Hotel | **HU-AUTH-04:** Como administrador de hotel, quiero iniciar sesión en el portal, para gestionar mis reservas y tarifas. | `POST /api/v1/auth/hotel/login` |

### 4.2 Módulo: Catálogo de Oferta

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| W04/M04 Home | **HU-CAT-01:** Como viajero, quiero ver hoteles recomendados al ingresar, para descubrir opciones. | `GET /api/v1/catalog/recommended` |
| W04/M04 Search | **HU-CAT-02:** Como viajero, quiero buscar hospedajes por destino, fechas y huéspedes, para ver disponibilidad. | `GET /api/v1/catalog/search?city={}&checkIn={}&checkOut={}&guests={}` |
| W06/M07 Filters | **HU-CAT-03:** Como viajero, quiero filtrar y ordenar resultados por precio y rating, para encontrar el ideal. | `GET /api/v1/catalog/search?sort={}&filter={}` |
| W07/M08 Detail | **HU-CAT-04:** Como viajero, quiero ver el detalle completo del hotel (fotos, amenidades, ubicación, reseñas, reviews por categoría, política de cancelación), para decidir si reservar. | `GET /api/v1/catalog/properties/{id}` |
| W07/M08 Reviews | **HU-CAT-05:** Como viajero, quiero leer reseñas de otros huéspedes con ratings por categoría (limpieza, servicio, ubicación, valor), para evaluar calidad. | `GET /api/v1/catalog/properties/{id}/reviews?page={}` |

### 4.3 Módulo: Gestión de Reservas

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| W07 Sidebar / M08 Book Now | **HU05 (existente):** Como viajero que encontró hospedaje, quiero crear una reserva seleccionando habitación, fechas y huéspedes, para asegurar mi estancia y proceder al pago en menos de 3 segundos. | `POST /api/v1/reservations` |
| W09/M09 Bookings | **HU-RES-02:** Como viajero, quiero ver mis reservas filtradas por estado (All, Upcoming, Completed, Cancelled), para hacer seguimiento. | `GET /api/v1/reservations?status={}` |
| W10/M10 Booking Detail | **HU-RES-03:** Como viajero, quiero ver el detalle de una reserva con desglose de precio y política de cancelación, para revisar mi viaje. | `GET /api/v1/reservations/{id}` |
| W11/M11 Cancel | **HU-RES-04:** Como viajero, quiero cancelar mi reservación con confirmación explícita, para recibir reembolso según política. | `PATCH /api/v1/reservations/{id}/cancel` |
| H02/H06 Dashboard Hotel | **HU-RES-05:** Como administrador de hotel, quiero ver y gestionar reservas (confirmar/rechazar) con búsqueda, filtros por fecha/estado, y exportación, para mantener mi operación. | `GET /api/v1/hotel/reservations` + `PATCH /api/v1/hotel/reservations/{id}/status` |

### 4.4 Módulo: Gestión de Tarifa

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| W07 Sidebar precio | **HU-TAR-01:** Como viajero, quiero ver el precio calculado con desglose (tarifa × noches, service fee, taxes, total), para saber el costo real. | `GET /api/v1/pricing/calculate?propertyId={}&roomType={}&checkIn={}&checkOut={}` |
| H08 Pricing | **HU-TAR-02:** Como administrador, quiero gestionar tarifas por tipo de habitación con descuentos (% off), para optimizar ingresos. | `GET/POST/PUT /api/v1/hotel/rates` |
| H08 Seasonal | **HU-TAR-03:** Como administrador, quiero configurar reglas de precios por temporada (alta +35%, baja -20%) con rangos de fechas y estados, para ajustar automáticamente. | `GET/POST/PUT /api/v1/hotel/rates/seasonal` |

### 4.5 Módulo: Gestión Check-In

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| M10 QR Check-in | **HU-CHK-01:** Como viajero con reserva confirmada, quiero generar un QR de check-in, para registrar mi llegada sin esperar. | `GET /api/v1/checkin/{reservationId}/qr` |

### 4.6 Módulo: Análisis de Datos / Reportes

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| H07 Revenue Report | **HU-REP-01:** Como administrador, quiero ver reportes de ingresos diarios y mensuales con gráficos de tendencia, para analizar desempeño. | `GET /api/v1/hotel/reports/revenue?period={}&currency={}` |
| H07 Export | **HU-REP-02:** Como administrador, quiero exportar reportes en PDF y Excel, para compartir con mi equipo. | `GET /api/v1/hotel/reports/revenue/export?format={pdf|excel}` |
| H02 Quick Stats | **HU-REP-03:** Como administrador, quiero ver KPIs en tiempo real (ocupación, rating, estadía promedio, tasa de retorno), para monitorear mi hotel. | `GET /api/v1/hotel/stats/quick` |

### 4.7 Módulo: Notificaciones

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| M06 / W08 Notifications | **HU-NOT-01:** Como viajero, quiero recibir notificaciones sobre reservas, ofertas y recordatorios, para estar informado. | `GET /api/v1/notifications` + Push |

### 4.8 Módulo: Favoritos

| Pantallas | Historia de Usuario | Endpoint(s) API |
|-----------|---------------------|-----------------|
| M04/M07/W07 Heart/Save | **HU-FAV-01:** Como viajero, quiero guardar hoteles como favoritos, para compararlos después. | `POST/DELETE /api/v1/favorites/{propertyId}` |

---

## 5. Flujos de Navegación

### 5.1 Web — Búsqueda y Reserva
```
W01 Splash → W02 Login → W04 Home → [Search] → W06 Results
→ W07 Property Detail → [Book Now via sidebar] → Pago → Confirmación
```

### 5.2 Web — Gestión de Reservas
```
W09 My Bookings → W10 Booking Detail → { W11 Cancel Modal }
```

### 5.3 Móvil — Búsqueda y Reserva
```
M01 Splash → M02 Login → M04 Home → M07 Search Results
→ M08 Property Detail → [Book Now] → Confirmación
```

### 5.4 Móvil — Gestión de Reservas
```
M09 My Bookings → M10 Booking Detail → { M11 Cancel | QR Check-in }
```

### 5.5 Portal Hoteles — Operaciones
```
H01 Login → H02 Dashboard → { H06 Reservation Detail → Accept/Reject }
                            → { H07 Revenue Report → Export PDF/Excel }
                            → { H08 Pricing → Edit Rates/Seasonal Rules }
```

---

## 6. Consideraciones Técnicas

### 6.1 Diferencias clave entre plataformas

| Aspecto | Móvil | Web | Portal Hoteles |
|---------|-------|-----|----------------|
| **Idioma UI** | Inglés | Inglés (+ versión ES en Figma alternativo) | Inglés |
| **Navegación** | BottomTabBar (4 tabs) | Navbar horizontal (Search, Bookings, Account) | Sidebar fija (Dashboard, Pricing, Reports) |
| **Booking flow** | Botón "Book Now" → flujo separado | Sidebar lateral en Property Detail | N/A (gestiona reservas entrantes) |
| **QR Check-in** | Sí (M10) | No visible | No |
| **Notificaciones** | Pantalla dedicada + push | Panel slideout en detalle | No (por ahora) |
| **Multi-hotel** | N/A | N/A | Sí (selector de hotel en sidebar) |
| **Exportación** | No | No | PDF + Excel (reportes) |

### 6.2 Angular + Ionic — Módulos compartidos

```
SharedModule: HotelCard, Button, StatusBadge, RatingBadge, AmenityTag,
             InputField, DatePicker, AlertDialog, PriceBreakdown, ImageGallery
AuthModule: Login, Register, SocialAuth (compartido web/móvil)
CatalogModule: Home, SearchResults, PropertyDetail (adaptado por plataforma)
BookingModule: Checkout, MyBookings, BookingDetail, CancelFlow
HotelPortalModule (lazy-loaded): Dashboard, ReservationDetail, RevenueReport,
                                  PricingManagement, SidebarNav, KPICard, ReservationsTable
```

### 6.3 Relación con Arquitectura Backend

Según el diagrama de arquitectura, las 3 plataformas (Portal Web/App Móvil + Portal Hoteles) están en el "Nivel Cliente" y se comunican con el API Gateway → AuthN/AuthZ → Módulos de negocio (Catálogo, Tarifa, Check-In, Análisis de datos, Reservas, Facturación) → Base de datos + sistemas externos (PMS, Pagos).

El Portal de Hoteles requiere **RBAC** (Role-Based Access Control) diferenciado: el rol "hotel_admin" tiene acceso a endpoints `/api/v1/hotel/*` que el rol "traveler" no tiene.

---

*Documento generado con base en los 3 diseños Figma exportados: DiseñoMovilExportdeFigma.pdf (11 pantallas), DiseñoWebExportdeFigma.pdf (13 pantallas), DiseñoHotelExportdeFigma.pdf (8 pantallas + variantes). Total: 32 pantallas documentadas.*