### Flujo de Acción y Requerimientos Implementados (Entrega 1)

Durante la Entrega 1 del proyecto Rescate Fresco, se implementaron flujos de interacción básicos centrados en el CRUD de lotes de rescate y la búsqueda/filtrado por fecha y categoría. La navegación se organiza por vistas/componentes, y no todo ocurre desde una única página principal.

**Vista de Listado de Lotes**

* Propósito: Mostrar todos los lotes disponibles de forma clara y permitir su exploración.

* Acciones que puede realizar el usuario:

* Filtrar por nombre, categoría o fecha de vencimiento (RF-07).

* Seleccionar un lote para acceder a su detalle completo (RF-03).

* Visualizar un mensaje cuando no hay resultados coincidentes.

**Vista de Detalle de Lote**

* Propósito: Presentar información completa de un lote y habilitar acciones sobre él.

* Datos mostrados:

* Nombre, descripción, categoría

* Precio original y precio de rescate

* Stock disponible

* Fecha/hora de vencimiento

* Fotos (URL)

* Acciones disponibles:

* Editar lote (RF-04)

* Eliminar lote (RF-06)

**Vista de Creación de Lote**

* Propósito: Permitir que una tienda (rol futuro) agregue nuevos lotes de rescate.

* Campos obligatorios: nombre, categoría, descripción, stock, precio original y de rescate, fecha/hora de vencimiento, fotos.

* Validaciones aplicadas:

* Stock > 0

* Fecha/hora de vencimiento > actual

* PrecioRescate < PrecioOriginal

A* l menos una foto subida

* Resultado: El lote aparece inmediatamente en la lista y es accesible desde el detalle (RF-03).

**Vista de Edición de Lote**

* Propósito: Actualizar información de un lote existente.

* Flujo:

 * El usuario abre el formulario desde la vista de detalle.

* Los datos actuales se precargan en el formulario.

* Se aplican las mismas validaciones que en la creación.

* Resultado: Los cambios se reflejan en el listado y en la vista de detalle (RF-04).

**Eliminación de Lote**

* Propósito: Permitir la eliminación de lotes que ya no deben estar visibles.

* Flujo:

* El usuario selecciona “Eliminar” desde la vista de detalle.

* El sistema solicita confirmación.

* Tras confirmar, el lote desaparece de la lista (RF-06).

**Requerimientos Funcionales Implementados**

RF-03: Publicación de lote de rescate

RF-04: Gestión de estado de lotes (limitada al CRUD básico; no hay reservas ni QR)

RF-06: Panel de métricas (no implementado en esta entrega, pendiente)

RF-07: Exploración y filtrado de lotes (incluyendo fecha de vencimiento)

RF-05, RF-08, RF-09, RF-10, RF-11: No implementados aún (reservas, retiro con QR/PIN, notificaciones, moderación, panel de métricas)

** Requerimientos No Funcionales Parcialmente Cubiertos**

RNF-01 – Usabilidad y simplicidad: Interfaz básica pero funcional, navegación clara entre listado, detalle, creación y edición.

RNF-02 – Rendimiento del sistema: Consultas de listado y filtrado optimizadas para datos locales (Vite + React).

RNF-03 – Seguridad de la información: No hay autenticación ni almacenamiento real de usuarios aún.

RNF-04 – Transparencia y trazabilidad: No implementado; pendiente para futuras iteraciones.

RNF-05 – Disponibilidad del servicio: Entorno local con Vite; no desplegado en nube todavía.

RNF-06 – Integración con pasarela de pagos: No implementado.