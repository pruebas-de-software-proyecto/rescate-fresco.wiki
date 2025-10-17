
### RNF-01
* **ID:** RNF-01

* **Nombre:** Usabilidad y Simplicidad

* **Prioridad:** Alta

* **Justificación:** El éxito del proyecto depende de una adopción rápida tanto por tiendas con poco tiempo como por consumidores que buscan ofertas rápidas. Una interfaz compleja sería una barrera de entrada.

* **Descripción:** La interfaz de usuario debe ser intuitiva, limpia y optimizada para la velocidad. Las acciones principales (publicar un lote, reservar un lote) deben poder completarse en un máximo de 3-4 clics. El diseño debe ser responsivo, garantizando una experiencia de usuario consistente en dispositivos de escritorio y móviles.

### RNF-02
* **ID:** RNF-02

* **Nombre:** Rendimiento del Sistema

* **Prioridad:** Alta

* **Justificación:** Las operaciones de reserva son sensibles al tiempo ("el primero que llega, se lo lleva"). El sistema debe responder rápidamente para evitar frustración y reservas fallidas por concurrencia.

* **Descripción:** El tiempo de respuesta del servidor para operaciones críticas (cargar lotes, procesar una reserva) no debe exceder los 500 ms bajo una carga de usuarios esperada. La base de datos debe estar indexada para optimizar las consultas de búsqueda y filtrado por geolocalización.

### RNF-03
* **ID:** RNF-03

* **Nombre:** Seguridad de la Información

* **Prioridad:** Alta

* **Justificación:** Es fundamental proteger los datos de los usuarios (personales y de transacciones) y asegurar la integridad de las operaciones para construir confianza en la plataforma.

**Descripción:**

* Las contraseñas de los usuarios deben ser almacenadas de forma segura utilizando algoritmos de hashing y salting.

* Toda la comunicación entre el cliente y el servidor debe estar cifrada mediante HTTPS.

* El sistema debe estar protegido contra vulnerabilidades comunes (ej. SQL Injection, XSS).

* El mecanismo de QR/PIN debe ser de un solo uso y estar asociado unívocamente a una reserva.

### RNF-04
* **ID:** RNF-04

* **Nombre:** Transparencia y Trazabilidad

* **Prioridad:** Media

* **Justificación:** De acuerdo con los principios del proyecto, es clave que las reglas sean claras y que exista un registro de las acciones para resolver disputas y generar confianza.

* **Descripción:** El sistema debe registrar un historial de cambios de estado para cada lote (creado, reservado, retirado, cancelado), incluyendo la fecha/hora y el usuario que inició la acción. Esta información debe ser accesible para los administradores con fines de auditoría.

### RNF-05
* **ID:** RNF-05

* **Nombre:** Disponibilidad del Servicio

* ** Prioridad:** Alta

* **Justificación:** La plataforma debe estar operativa, especialmente en los horarios pico donde las tiendas publican sus ofertas de última hora (ej. final de la jornada laboral).

* **Descripción:** El sistema debe tener una disponibilidad del 99.5% o superior. Se deben implementar mecanismos de monitoreo y alertas para que el equipo de desarrollo sea notificado proactivamente de cualquier caída del servicio.

### RNF-06
* **ID:** RNF-06

* **Nombre:** Integración con Pasarela de Pagos (Modo Desarrollo)

* **Prioridad:** Media

* **Justificación:** Aunque no se manejará dinero real en esta fase, es crucial simular el flujo completo de una transacción para validar la lógica de negocio y estar preparados para una implementación futura.

* **Descripción:** El sistema debe integrarse con la API de una pasarela de pagos en su entorno de sandbox o test. Debe ser capaz de crear intentos de pago, manejar los estados (aprobado, rechazado) a través de webhooks, y asociar un pago exitoso a una reserva antes de confirmarla. La implementación debe ser modular para facilitar el cambio de proveedor en el futuro.