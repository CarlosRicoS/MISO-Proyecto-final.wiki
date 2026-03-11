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
3. Cómo Iniciar Sesión o Registrarte
4. Cómo Buscar un Hotel
5. Cómo Explorar el Detalle de un Hotel
6. Cómo Seleccionar una Habitación
7. Cómo Completar tu Reserva
8. Cómo Realizar el Pago
9. Cómo Verificar tu Confirmación de Reserva
10. Cómo Consultar y Gestionar tus Reservas
11. Cómo Usar el Check-in con Código QR
12. Notificaciones Push
13. Uso Offline (Sin Conexión)
14. Preguntas Frecuentes (FAQ)
15. Glosario
16. Soporte y Contacto

---

## 1. Introducción

### 1.1. ¿Qué es TravelHub Móvil?

TravelHub Móvil es la aplicación para dispositivos iOS y Android que te permite buscar hospedaje, reservar habitaciones y gestionar tus viajes desde cualquier lugar. La app ofrece la misma funcionalidad que el portal web, con funcionalidades adicionales pensadas para la movilidad: notificaciones push en tiempo real, check-in mediante código QR y capacidad de búsqueda offline.

### 1.2. ¿Para quién es este manual?

Este manual está dirigido a **viajeros y usuarios finales** que utilizan la aplicación móvil de TravelHub en sus dispositivos iOS o Android.

### 1.3. ¿Qué puedes hacer con la app?

- Buscar hoteles en 6 países de Latinoamérica.
- Explorar detalles, fotos, amenidades y reseñas de cada hotel.
- Seleccionar habitaciones y completar reservas.
- Pagar con tarjeta, PayPal o transferencia bancaria.
- Consultar y gestionar tus reservas activas.
- Recibir notificaciones sobre el estado de tus reservas.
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
| **Conectividad** | Conexión Wi-Fi o datos móviles (funcionalidad offline disponible para búsquedas guardadas) |

### 2.2. Instalación

1. Abre la tienda de aplicaciones de tu dispositivo: **App Store** (iOS) o **Google Play Store** (Android).
2. En la barra de búsqueda, escribe **"TravelHub"**.
3. Localiza la aplicación oficial con el logo de TravelHub.
4. Toca el botón **"Instalar"** (Android) o **"Obtener"** (iOS).
5. Espera a que se complete la descarga e instalación.
6. Una vez instalada, toca **"Abrir"** o busca el ícono de TravelHub en la pantalla de inicio de tu dispositivo.

### 2.3. Permisos requeridos

Al abrir la app por primera vez, se te solicitarán los siguientes permisos:

| Permiso | Para qué se usa |
|---------|-----------------|
| **Notificaciones** | Recibir alertas sobre el estado de tus reservas, recordatorios de check-in y ofertas. |
| **Cámara** | Escanear el código QR para el check-in en el hotel. |
| **Ubicación** (opcional) | Mostrar hoteles cercanos a tu ubicación actual. |

Se recomienda aceptar todos los permisos para aprovechar al máximo las funcionalidades de la aplicación.

---

## 3. Cómo Iniciar Sesión o Registrarte

### 3.1. Pantalla de inicio de sesión

Al abrir la aplicación, verás la pantalla de **"Iniciar sesión"** con la barra de navegación superior mostrando el logo de **TravelHub** y un ícono de perfil.

La pantalla presenta dos pestañas en la parte superior: **"Iniciar sesión"** (seleccionada por defecto, resaltada en azul) y **"Registrarse"**.

### 3.2. Iniciar sesión con cuenta existente

1. Ingresa tu **Email** en el campo correspondiente (ícono de correo a la izquierda del campo).
2. Ingresa tu **Contraseña** en el campo correspondiente (ícono de candado a la izquierda). Puedes tocar el ícono del ojo para mostrar/ocultar la contraseña.
3. (Opcional) Activa el interruptor **"Recordar mis credenciales"** para no tener que ingresar tus datos cada vez.
4. Si olvidaste tu contraseña, toca el enlace **"¿Olvidaste tu contraseña?"** para recibir instrucciones de recuperación por email.
5. Toca el botón azul **"Iniciar sesión"**.

### 3.3. Iniciar sesión con redes sociales

Debajo del botón de inicio de sesión encontrarás la opción **"O inicia sesión con"** seguida de dos botones:

- **Google**: Toca para autenticarte con tu cuenta de Gmail.
- **Facebook**: Toca para autenticarte con tu cuenta de Facebook.

La app se conectará con el servicio seleccionado y, si es tu primera vez, creará tu cuenta automáticamente.

### 3.4. Registrarse como nuevo usuario

1. Toca la pestaña **"Registrarse"** en la parte superior.
2. Completa los campos: Email, Contraseña.
3. Acepta los términos y condiciones.
4. Toca el botón **"Crear cuenta"**.
5. Serás redirigido a la pantalla principal de búsqueda.

---

## 4. Cómo Buscar un Hotel

### 4.1. La pantalla de búsqueda

Después de iniciar sesión, llegarás a la pantalla principal que muestra:

- Un banner con el texto **"Encuentra tu hotel"** y el subtítulo *"Miles de opciones en Colombia"* (o el país según tu ubicación).
- Una **barra de búsqueda** con los filtros necesarios.
- Debajo, los resultados bajo el título **"Hoteles disponibles"** con un contador de resultados y un botón de **"Filtros"**.

### 4.2. Configurar la búsqueda

Los filtros de búsqueda están organizados de forma vertical para adaptarse a la pantalla del dispositivo:

| Campo | Cómo interactuar |
|-------|-------------------|
| **Ciudad/Destino** | Toca el campo y escribe o selecciona la ciudad. |
| **Fecha de entrada** | Toca para abrir un selector de fecha tipo calendario. Desliza para navegar entre meses. |
| **Fecha de salida** | Igual que la fecha de entrada. |
| **Huéspedes** | Toca los botones + y – para ajustar el número de personas. |

### 4.3. Ejecutar la búsqueda

1. Una vez configurados los filtros, toca el botón azul con ícono de lupa **"Buscar hoteles"**.
2. Los resultados se cargarán debajo mostrando tarjetas verticales de hoteles.

### 4.4. Interpretar los resultados

Cada tarjeta de hotel en los resultados muestra:

- **Imagen del hotel** ocupando la parte superior de la tarjeta.
- **Nombre del hotel** debajo de la imagen (ejemplo: "Hotel Charleston Cartagena").
- **Ubicación** con ícono de pin (ejemplo: "Cartagena, Colombia").
- **Calificación** con estrella y puntaje (ejemplo: ★ 4.5).
- **Etiquetas rápidas** de amenidades principales (Wifi, Piscina, Parking, Desayuno).
- **Precio por noche** destacado con tipografía más grande (ejemplo: "$280,000").
- Leyenda *"Por noche desde"* debajo del precio.

### 4.5. Usar filtros avanzados

Toca el botón **"Filtros"** junto al contador de resultados para acceder a opciones adicionales como rango de precio, calificación mínima y amenidades específicas.

---

## 5. Cómo Explorar el Detalle de un Hotel

### 5.1. Acceder al detalle

Toca la tarjeta de cualquier hotel en los resultados de búsqueda. Se abrirá la pantalla de detalle del hotel.

### 5.2. Navegación en el detalle

La pantalla de detalle presenta la información de forma vertical, optimizada para desplazamiento (scroll) en el dispositivo:

**Parte superior:** Imagen principal del hotel a pantalla completa con posibilidad de deslizar horizontalmente para ver más fotos.

**Información del hotel:**

- Nombre completo (ejemplo: "Hotel Charleston Cartagena").
- Calificación con ícono de estrella (ejemplo: ★ 4.5).
- Dirección con ícono de ubicación (ejemplo: "Carrera 3 #19-25, Cartagena").
- Número de reseñas (ejemplo: "120 reseñas").

**Pestañas de información:** La pantalla incluye pestañas o secciones desplazables con:

- **Info**: Descripción general del hotel.
- **Amenidades**: Listado visual con íconos de los servicios disponibles.
- **Reseñas**: Opiniones y puntuaciones de otros huéspedes.

### 5.3. Ver habitaciones disponibles

Debajo de las pestañas informativas, encontrarás la sección **"Habitaciones disponibles"** con tarjetas para cada tipo de habitación.

---

## 6. Cómo Seleccionar una Habitación

### 6.1. Tarjetas de habitación en la app

Cada tarjeta de habitación en la versión móvil muestra:

- **Imagen de la habitación** en la parte superior.
- **Nombre del tipo** (ejemplo: "Habitación Standard").
- **Especificaciones**: número de huéspedes, tamaño en m², tipo de cama.
- **Amenidades de la habitación**: listado con íconos pequeños (Wifi, aire acondicionado, TV, caja fuerte, etc.).
- **Precio por noche** destacado (ejemplo: "$280,000 COP/noche").
- Botón azul **"Reservar ahora"**.

### 6.2. Comparar y seleccionar

1. Desplázate verticalmente entre las opciones de habitación.
2. Revisa las especificaciones y precios de cada una.
3. Toca el botón **"Reservar ahora"** en la habitación que prefieras.
4. Serás dirigido a la pantalla de **"Completar reserva"**.

---

## 7. Cómo Completar tu Reserva

### 7.1. Formulario de reserva

La pantalla **"Completar reserva"** (accesible mediante el botón de retroceso **"←"** en la barra superior) presenta un formulario vertical con las siguientes secciones:

**Sección: Fechas de tu estadía**

| Campo | Descripción |
|-------|-------------|
| Check-in | Fecha de llegada (precargada, editable tocando el campo). |
| Check-out | Fecha de salida (precargada, editable tocando el campo). |
| Huéspedes | Número de huéspedes seleccionado. |

**Sección: Información del huésped**

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre del huésped principal. |
| **Apellidos** | Apellidos del huésped principal. |
| **Email** | Correo electrónico para la confirmación. |
| **Teléfono** | Número de contacto. |

### 7.2. Continuar al pago

1. Completa o verifica todos los campos del formulario.
2. Toca el botón azul **"Continuar al pago"** en la parte inferior de la pantalla (el botón incluye un ícono de tarjeta de crédito).

---

## 8. Cómo Realizar el Pago

### 8.1. Selección de método de pago

La pantalla **"Método de pago"** presenta tres opciones como tarjetas seleccionables:

| Método | Indicador Visual |
|--------|-----------------|
| **Tarjeta crédito/débito** | Ícono de tarjeta con texto descriptivo. Seleccionado por defecto. |
| **PayPal** | Logo de PayPal con texto "Pagar con PayPal". |
| **Transferencia bancaria** | Ícono de banco con texto descriptivo. |

Toca la opción que prefieras. La seleccionada se resalta con un borde azul.

### 8.2. Completar el pago (ejemplo con PayPal)

Si seleccionas **PayPal**:

1. Debajo de las opciones de pago, se muestra una sección **"Pagar con PayPal"** con instrucciones: *"Serás redirigido a PayPal para completar el pago."*
2. Se muestra el resumen de costos:
   - Subtotal: monto de la habitación.
   - Impuestos: cálculo automático.
   - **Total a pagar:** monto final (ejemplo: "$554,860.00").
3. Toca el botón azul **"Confirmar y pagar"** en la parte inferior.

### 8.3. Completar el pago (con tarjeta)

Si seleccionas **Tarjeta de crédito/débito**, se mostrarán campos para ingresar: número de tarjeta, fecha de vencimiento, CVC/CVV y nombre del titular. Completa los campos y toca **"Confirmar y pagar"**.

### 8.4. Procesamiento

El sistema procesará el pago de forma segura. Espera unos segundos sin cerrar la aplicación. Una vez completado, serás redirigido automáticamente a la pantalla de confirmación.

---

## 9. Cómo Verificar tu Confirmación de Reserva

### 9.1. Pantalla de confirmación

Tras el pago exitoso, verás la pantalla de **"¡Reserva confirmada!"** que incluye el mensaje *"Tu reserva ha sido procesada exitosamente"*.

**Elementos de la pantalla de confirmación:**

**Número de reserva:** Código único (ejemplo: **TH-2024-00123**) con un botón de copiar para guardarlo fácilmente.

**Información del hotel reservado:**

- Nombre del hotel y categoría de la habitación.
- Dirección completa con ícono de ubicación.

**Detalles de la estadía:**

- Check-in con fecha y hora.
- Check-out con fecha y hora.
- Número de huéspedes.
- Número de noches.

### 9.2. Acciones disponibles en la confirmación

Desde la pantalla de confirmación puedes:

- **Copiar el número de reserva** tocando el ícono de copia junto al código.
- **Compartir los detalles** de la reserva a través de las opciones de compartir del dispositivo.
- **Volver al inicio** para continuar usando la app.

### 9.3. Notificación por email

Al igual que en la versión web, recibirás un correo electrónico con todos los detalles de tu reserva en la dirección registrada.

---

## 10. Cómo Consultar y Gestionar tus Reservas

### 10.1. Acceder a tus reservas

1. En la barra de navegación inferior (o en el menú), toca el ícono de **"Mis reservas"** o accede desde el perfil de usuario.
2. Verás un listado de todas tus reservas ordenadas por fecha.

### 10.2. Estado de las reservas

Cada reserva muestra su estado con un indicador visual de color:

| Estado | Color | Significado |
|--------|-------|-------------|
| **Confirmada** | Verde | La reserva fue procesada y confirmada por el hotel. |
| **Pendiente** | Amarillo | La reserva está en proceso de confirmación por parte del hotel. |
| **Cancelada** | Rojo | La reserva fue cancelada por el usuario o el hotel. |
| **Completada** | Gris | La estadía ya finalizó. |

### 10.3. Ver detalle de una reserva

Toca cualquier reserva del listado para ver su información completa: datos del hotel, fechas, monto pagado, y las opciones disponibles (cancelar, modificar o hacer check-in).

### 10.4. Cancelar una reserva desde la app

1. Accede al detalle de la reserva que deseas cancelar.
2. Toca el botón **"Cancelar reserva"**.
3. Lee la política de cancelación que se muestra en pantalla.
4. Confirma la cancelación.
5. El reembolso se procesará automáticamente según las políticas del hotel (generalmente 5-10 días hábiles).

---

## 11. Cómo Usar el Check-in con Código QR

El check-in con código QR es una funcionalidad exclusiva de la aplicación móvil que te permite registrar tu llegada al hotel sin pasar por recepción. Es como tener tu tarjeta de embarque digital, pero para tu hotel.

### 11.1. ¿Cuándo está disponible el check-in QR?

El check-in QR se habilita automáticamente cuando tu reserva cumple las siguientes condiciones:

- La reserva está en estado **"Confirmada"**.
- Estás dentro del rango de fecha del check-in (generalmente desde 24 horas antes de la hora de llegada).
- El hotel tiene habilitada la funcionalidad de check-in digital.

### 11.2. Pasos para hacer check-in con QR

1. Abre la app y dirígete a **"Mis reservas"**.
2. Toca la reserva correspondiente al hotel donde llegarás.
3. En el detalle de la reserva, busca el botón **"Check-in QR"** o **"Hacer check-in"**.
4. Se generará un código QR único en tu pantalla.
5. Al llegar al hotel, presenta el código QR en el escáner ubicado en el lobby o en la recepción.
6. El sistema del hotel verificará tu identidad y reserva automáticamente.
7. Recibirás una notificación confirmando tu check-in exitoso.

### 11.3. Consideraciones

- Asegúrate de que la pantalla de tu dispositivo esté en máximo brillo para facilitar la lectura del código QR.
- Si el escáner no lee el código, puedes mostrar el número de reserva al personal de recepción como alternativa.
- El check-in QR no reemplaza la necesidad de presentar documentación de identidad si el hotel lo requiere.

---

## 12. Notificaciones Push

### 12.1. ¿Qué notificaciones recibirás?

La aplicación envía notificaciones en tiempo real para mantenerte informado sobre:

| Tipo de Notificación | Cuándo se envía |
|----------------------|----------------|
| **Confirmación de reserva** | Inmediatamente después de que el hotel confirma tu reserva. |
| **Recordatorio de viaje** | 24-48 horas antes de tu fecha de check-in. |
| **Check-in disponible** | Cuando se habilita el check-in QR para tu reserva. |
| **Proximidad al hotel** | Cuando estás cerca del hotel (si activaste la ubicación). |
| **Cambio de estado** | Si el hotel modifica o cancela tu reserva. |
| **Ofertas y promociones** | Descuentos y ofertas especiales (opcional). |

### 12.2. Configurar notificaciones

1. Dirígete al menú de **Configuración** o **Perfil** dentro de la app.
2. Busca la sección **"Notificaciones"**.
3. Activa o desactiva cada tipo de notificación según tu preferencia.

---

## 13. Uso Offline (Sin Conexión)

### 13.1. ¿Qué funciona sin internet?

TravelHub Móvil cuenta con una base de datos caché local que permite acceder a cierta información incluso sin conexión a internet:

| Funcionalidad | Disponible Offline |
|---------------|-------------------|
| Ver tus reservas guardadas | ✓ Sí |
| Ver detalles de hoteles previamente visitados | ✓ Sí |
| Buscar nuevos hoteles | ✗ No (requiere conexión) |
| Hacer nuevas reservas | ✗ No (requiere conexión) |
| Mostrar código QR de check-in | ✓ Sí (si fue generado previamente) |

### 13.2. Sincronización automática

Cuando el dispositivo recupera la conexión a internet, la app se sincroniza automáticamente en segundo plano: actualiza el estado de tus reservas, descarga nuevas notificaciones y envía cualquier acción pendiente.

---

## 14. Preguntas Frecuentes (FAQ)

**¿La app es gratuita?**
Sí. TravelHub Móvil se descarga e instala gratuitamente. Solo pagas por las reservas que realices.

**¿Necesito crear una cuenta nueva si ya uso el portal web?**
No. Tu cuenta de TravelHub es la misma para web y móvil. Usa las mismas credenciales o inicia sesión con Google/Facebook.

**¿Cuánto espacio ocupa la app?**
La app pesa aproximadamente 80-100 MB. Los datos en caché pueden ocupar espacio adicional según el uso.

**¿Puedo tener la app en dos dispositivos?**
Sí, puedes iniciar sesión en múltiples dispositivos con la misma cuenta. Tus reservas se sincronizan automáticamente.

**¿Qué pasa si pierdo la conexión mientras reservo?**
Si pierdes conexión durante el proceso de pago, no se realizará ningún cobro. El carrito provisional se mantiene por 15 minutos; al recuperar la conexión, puedes retomar desde donde quedaste.

**¿Por qué no puedo hacer check-in con QR en ciertos hoteles?**
No todos los hoteles tienen habilitado el check-in digital. Esto depende de la integración del hotel con el sistema de TravelHub. En esos casos, realiza el check-in tradicional en recepción con tu número de reserva.

---

## 15. Glosario

| Término | Definición |
|---------|------------|
| **Push Notification** | Mensaje que la app envía directamente a tu dispositivo, incluso cuando la app está cerrada, para informarte de eventos relevantes. |
| **Código QR** | Código de barras bidimensional que almacena información (en este caso, los datos de tu reserva). Se escanea con la cámara del dispositivo. |
| **Caché / Modo Offline** | Almacenamiento local temporal en tu dispositivo que permite acceder a cierta información sin conexión a internet. |
| **Cross-platform** | Tecnología que permite que la misma aplicación funcione tanto en iOS como en Android, compartiendo una base de código común (en este caso, Ionic + Angular). |
| **Check-in digital** | Proceso de registro de llegada al hotel realizado electrónicamente desde la app, sin necesidad de acudir a la recepción. |
| **Sincronización** | Proceso automático por el cual la app actualiza la información local con los datos más recientes del servidor cuando hay conexión. |

---

## 16. Soporte y Contacto

Si experimentas problemas con la aplicación móvil:

- **Dentro de la app:** Accede a **Perfil → Ayuda y soporte** para reportar un problema o enviar comentarios.
- **Correo electrónico:** soporte@travelhub.com
- **Horario de atención:** Lunes a viernes de 8:00 a.m. a 6:00 p.m. (hora local).
- **Para problemas técnicos de la app:** Incluye en tu reporte el modelo de tu dispositivo, versión del sistema operativo y una descripción del error.

---

*Manual de Usuario — TravelHub Aplicación Móvil v2.0.0*
*Universidad de los Andes — MISW-4501 Proyecto Final — 2026*