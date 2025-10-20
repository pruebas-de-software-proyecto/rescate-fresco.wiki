# Requerimientos No Funcionales (RNF)
En esta entrega definimos los siguientes requerimientos no funcionales (sujeto a cambios en las siguientes entregas):

### RNF-01

* **ID:** RNF-01

* **Nombre:** Usabilidad y Simplicidad

* **Prioridad:** Alta

* **Justificación:** El éxito del proyecto depende de una adopción rápida tanto por tiendas con poco tiempo como por consumidores que buscan ofertas rápidas. Una interfaz compleja sería una barrera de entrada.

**Descripción:**

* La interfaz debe ser intuitiva, limpia y optimizada para la velocidad.

* Las acciones principales (crear, editar, eliminar y filtrar lotes) deben poder completarse en un máximo de 3-4 clics desde la página de Gestión de Lotes o la vista de listado.

* El diseño debe ser responsivo, asegurando una experiencia consistente en desktop y móviles.

**Estado:** Parcialmente implementado (CRUD básico funcional y filtrado).

***


### RNF-02

* **ID:** RNF-02

* **Nombre:** Rendimiento del Sistema

* **Prioridad:** Alta

* **Justificación:** Las operaciones de visualización y filtrado deben ser rápidas para evitar frustración.

**Descripción:**

* El tiempo de respuesta del servidor/cliente para operaciones críticas (listar lotes, aplicar filtros) no debe exceder los 500 ms bajo la carga esperada.

* La base de datos debe estar indexada para optimizar consultas de búsqueda y filtrado por criterios como fecha de vencimiento y categoría.

**Estado:** Parcialmente implementado (filtrado local optimizado).

***

### RNF-03

* **ID:** RNF-03

* **Nombre:** Seguridad de la Información

* **Prioridad:** Alta

* **Justificación:** Es fundamental proteger los datos de usuarios y la integridad de las operaciones para generar confianza en la plataforma.

**Descripción:**

* Contraseñas de usuarios deben almacenarse de forma segura usando hashing y salting (pendiente).

* Toda la comunicación entre cliente y servidor debe estar cifrada mediante HTTPS (pendiente).

* El sistema debe estar protegido contra vulnerabilidades comunes (SQL Injection, XSS).

* El mecanismo de QR/PIN debe ser de un solo uso y asociado a cada reserva (pendiente).

**Estado:** No implementado.

***

### RNF-04

* **ID:** RNF-04

* **Nombre:** Transparencia y Trazabilidad

* **Prioridad:** Media

* **Justificación:** Es clave que todas las acciones y cambios de estado queden registrados para resolver disputas y generar confianza.

**Descripción:**

* Registrar un historial de cambios de estado para cada lote: creado, editado, eliminado.

* Incluir fecha/hora y usuario que realizó la acción.

* Información accesible para administradores para auditoría.

**Estado:** No implementado.


***


### RNF-05

* **ID:** RNF-05

* **Nombre:** Disponibilidad del Servicio

* **Prioridad:** Alta

* **Justificación:** La plataforma debe estar operativa especialmente en horarios pico.

**Descripción:**

* Disponibilidad mínima del 99.5% del sistema.

* Implementar monitoreo y alertas automáticas ante caídas del servicio.

**Estado:** No implementado (entorno local).


***


### RNF-06

* **ID:** RNF-06

* **Nombre:** Integración con Pasarela de Pagos (Modo Desarrollo)

* **Prioridad:** Media

* **Justificación:** Aunque no se maneja dinero real, es importante simular transacciones para validar lógica de negocio.

**Estado:** No implementado.

**Descripción:**

* Integrar con API de pasarela de pagos en entorno sandbox/test.

* Crear intentos de pago, manejar estados (aprobado/rechazado) vía webhooks y asociar pagos exitosos a reservas.

* Implementación modular para facilitar cambio de proveedor en el futuro.

**Estado:** No implementado.

***
