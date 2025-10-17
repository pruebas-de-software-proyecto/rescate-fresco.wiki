# Requerimientos Funcionales (RF)

### Requerimiento 1
* **ID**: RF-01

* **Nombre**: Registro de usuarios y selección de rol

* **Prioridad**: Alta

* **Descripción**: El sistema debe permitir el registro de nuevos usuarios (Tiendas y Consumidores) a través de un formulario. Durante el registro, el usuario deberá seleccionar si se inscribe como "Tienda" para vender lotes o como "Consumidor" para comprar. La información solicitada se adaptará según el rol. El rol de "Admin" se gestionará internamente y no será parte del registro público.

**Criterios de aceptación**:

* Un usuario puede registrarse exitosamente como "Tienda" proporcionando los datos requeridos (nombre de la tienda, ubicación, etc.).

* Un usuario puede registrarse exitosamente como "Consumidor" proporcionando sus datos básicos (nombre, correo, contraseña).

* El sistema valida que el correo electrónico no esté previamente registrado.

* Al completar el registro, el usuario es redirigido al panel correspondiente a su rol.

**Restricciones y validaciones:**

* El correo electrónico debe tener un formato válido y ser único en el sistema.

* La contraseña debe cumplir con políticas mínimas de seguridad (ej. longitud mínima).

* Todos los campos marcados como obligatorios deben ser completados.

### Requerimiento 2
* **ID:** RF-02

* **Nombre:** Autenticación de Usuarios (Login)

* **Prioridad:** Alta

* **Descripción:** Los usuarios registrados deben poder iniciar sesión en la plataforma utilizando su correo electrónico y contraseña. El sistema debe validar las credenciales y, en caso de éxito, otorgar acceso a las funcionalidades correspondientes a su rol.

**Criterios de aceptación:**

* Un usuario registrado puede iniciar sesión con credenciales válidas.

* El sistema muestra un mensaje de error si las credenciales son incorrectas.

* Tras un inicio de sesión exitoso, el usuario es dirigido a su vista principal (panel de tienda o explorador de lotes para consumidor).

**Restricciones y validaciones:**

* Se podría implementar un bloqueo temporal de la cuenta tras múltiples intentos fallidos de inicio de sesión.

### Requerimiento 3
* **ID:** RF-03

* ** Nombre:** Publicación de Lote de Rescate

* **Prioridad:** Alta

* **Descripción:** Un usuario con rol "Tienda" debe poder crear y publicar un "lote de rescate". El formulario de publicación debe incluir campos para nombre, categoría, descripción, cantidad (peso/unidades), precio original, precio de rescate, fecha/hora de vencimiento, ventana de retiro (hora de inicio y fin) y fotos del producto.

**Criterios de aceptación:**

* La tienda puede llenar todos los campos y publicar un nuevo lote.

* El lote publicado aparece inmediatamente disponible para los consumidores.

* El sistema aplica las validaciones antes de permitir la publicación.

**Restricciones y validaciones:**

* El stock debe ser mayor que 0.

* La fecha/hora de vencimiento debe ser futura.

* El precioRescate debe ser estrictamente menor que el precioOriginal.

* Se debe subir al menos una foto del lote.

### Requerimiento 4
* **ID:** RF-04

* **Nombre:** Gestión de Estado de Lotes

* **Prioridad:** Alta

* **Descripción:** Los lotes publicados por la tienda deben seguir un ciclo de vida claro. La tienda debe poder visualizar y gestionar el estado de sus lotes. Los estados son: PUBLICADO, RESERVADO, RETIRADO, CADUCADO, CANCELADO. El sistema debe actualizar automáticamente el estado a CADUCADO si el lote no fue reservado y su ventana de retiro expiró.

**Criterios de aceptación:**

* Un lote recién creado tiene el estado PUBLICADO.

* Cuando un consumidor reserva un lote, su estado cambia a RESERVADO.

* Cuando la tienda confirma el retiro, el estado cambia a RETIRADO.

* La tienda puede cancelar un lote PUBLICADO o RESERVADO (con políticas claras), cambiando su estado a CANCELADO.

**Restricciones y validaciones:**

* Solo se pueden reservar lotes en estado PUBLICADO.

* Solo se pueden retirar lotes en estado RESERVADO.

### Requerimiento 5
* **ID:** RF-05

* **Nombre:** Confirmación de Retiro con QR/PIN

* **Prioridad:** Alta

* **Descripción:** Para finalizar una transacción, la tienda debe poder confirmar que el consumidor ha retirado el lote. El sistema debe proveer un mecanismo de validación seguro, como escanear un código QR único o ingresar un PIN numérico que el consumidor presentará desde su aplicación.

**Criterios de aceptación:**

* La tienda puede acceder a una interfaz para escanear un QR o introducir un PIN.

* Al validar el código con éxito, el estado de la reserva cambia a RETIRADO.

* El sistema invalida el QR/PIN inmediatamente después de su uso para prevenir reutilización.

* Si el código no es válido, se muestra un mensaje de error.

**Restricciones y validaciones:**

* El QR/PIN debe ser único por cada reserva.

### Requerimiento 6
* **ID:** RF-06

* **Nombre:** Panel de Métricas de la Tienda

* **Prioridad:** Media

* **Descripción:** La tienda debe tener acceso a un panel de control (dashboard) que muestre métricas clave de su impacto y rendimiento. Los KPIs a mostrar incluyen: kilogramos rescatados, porcentaje de merma evitada, ingresos generados por rescates y las categorías de productos más exitosas.

**Criterios de aceptación:**

* El panel muestra los KPIs actualizados en tiempo real o con una frecuencia definida (ej. diaria).

* Los datos pueden ser filtrados por periodos de tiempo (ej. última semana, último mes).

* La visualización es clara y fácil de entender (ej. gráficos, tarjetas de resumen).

**Restricciones y validaciones:**

* Los cálculos de los KPIs deben ser precisos y estar basados en los lotes marcados como RETIRADO.

### Requerimiento 7
* **ID:** RF-07

* **Nombre:** Exploración y Filtrado de Lotes

* **Prioridad:** Alta.

* **Descripción:** Un usuario con rol "Consumidor" debe poder buscar y explorar los lotes disponibles. La interfaz debe permitir filtrar los resultados por cercanía geográfica, categoría de producto, rango de precios y fecha/hora de vencimiento ("vence antes de...").

**Criterios de aceptación:**

* El consumidor ve una lista o mapa de lotes disponibles por defecto, ordenados por cercanía.

* Al aplicar un filtro (ej. categoría "Frutas"), la lista se actualiza mostrando solo los resultados relevantes.

* Se pueden combinar múltiples filtros simultáneamente.

* Cada lote en la lista muestra información clave: nombre, precio de rescate, tienda y tiempo restante para vencer.

**Restricciones y validaciones:**

* La geolocalización requiere permiso del usuario para funcionar correctamente.

### Requerimiento 8
* **ID:** RF-08

* **Nombre:** Reserva Express de un Lote

* **Prioridad:** Alta

* **Descripción:** El consumidor debe poder reservar un lote disponible con un proceso rápido. Al seleccionar un lote, se mostrará claramente la ventana de retiro. Una vez confirmada, la reserva se mantendrá por un tiempo limitado (ej. 15-30 minutos) para completar el pago (en modo desarrollo), asegurando el producto temporalmente.

**Criterios de aceptación:**

* El consumidor puede hacer clic en "Reservar" en un lote PUBLICADO.

* El estado del lote cambia a RESERVADO y deja de estar disponible para otros usuarios.

* El sistema informa al consumidor sobre la ventana de tiempo para el retiro.

**Restricciones y validaciones:**

* Un lote RESERVADO o CADUCADO no puede ser reservado.

### Requerimiento 9
* ** ID:** RF-09

* **Nombre:** Gestión de "Mis Reservas"

* **Prioridad:** Alta

* **Descripción:** El consumidor debe tener una sección "Mis Reservas" donde pueda ver el estado de todas sus reservas activas y pasadas. Para las reservas activas, debe poder acceder al QR/PIN de retiro, ver las instrucciones (dirección, horario) y tener la opción de cancelar la reserva según una política definida.

**Criterios de aceptación:**

* La sección muestra una lista de reservas con su estado (RESERVADO, RETIRADO, CANCELADO).

* Al seleccionar una reserva RESERVADO, se muestra el código QR/PIN para el retiro.

* El consumidor puede cancelar una reserva activa, lo que cambia su estado a CANCELADO y libera el lote (cambia a PUBLICADO nuevamente si aún está en tiempo).

**Restricciones y validaciones:**

* La cancelación puede estar sujeta a restricciones de tiempo (ej. no se puede cancelar 10 minutos antes del inicio de la ventana de retiro).

### Requerimiento 10
* **ID:** RF-10

* **Nombre:** Sistema de Notificaciones de "Última Hora"

* **Prioridad:** Media

* **Descripción:** El sistema debe enviar notificaciones automáticas a los consumidores sobre lotes que están a punto de vencer. Estas alertas de "última hora" (ej. 90, 30, 10 minutos antes del vencimiento) buscan maximizar la probabilidad de rescate. Las notificaciones pueden basarse en las preferencias del usuario (categorías favoritas, tiendas seguidas).

**Criterios de aceptación:**

* El consumidor recibe una notificación push o por correo electrónico cuando un lote cercano a su ubicación y de su interés está por vencer.

* El usuario puede configurar sus preferencias de notificación.

**Restricciones y validaciones:**

* El usuario debe haber otorgado permisos para recibir notificaciones.

### Requerimiento 11
* **ID:** RF-11

* **Nombre:** Moderación de Contenidos

* **Prioridad:** Media

* **Descripción:** Un usuario con rol "Admin" debe poder visualizar, editar y eliminar cualquier contenido generado por los usuarios (lotes, perfiles de tienda) que no cumpla con las políticas de la plataforma.

**Criterios de aceptación:**

* El admin puede buscar y encontrar lotes específicos o perfiles de tienda.

* El admin puede forzar un cambio de estado en un lote (ej. CANCELADO).

* El admin puede eliminar un lote que contenga contenido inapropiado.

**Restricciones y validaciones:**

* Las acciones de moderación deben quedar registradas en un log de auditoría.