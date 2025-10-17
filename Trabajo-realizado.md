### Flujo de Acción y Requerimientos Implementados (por vistas)
**Vista de Listado de Lotes**

El usuario ingresa a la vista de lotes publicados.

Desde aquí puede:

* Buscar lotes por nombre o categoría (RFN-02).

* Seleccionar un lote para ver su detalle (RFN-03).

* Si no hay lotes o la búsqueda no arroja resultados, se muestra un mensaje indicativo.

**Vista de Detalle de Lote**

Al seleccionar un lote desde el listado, se accede a su detalle completo:

* Nombre, descripción, categoría

* Precio original y de rescate

* Stock disponible

* Fecha de vencimiento

* Fotos

Desde esta vista se puede:

* Editar lote (RFN-05)

* Eliminar lote (RFN-06)

**Vista de Creación de Lote**

* El usuario abre el formulario para crear un nuevo lote (RFN-04).

* Campos obligatorios: nombre, categoría, descripción, stock, precio original y de rescate, fecha de vencimiento, fotos (URL).

* El sistema valida los datos antes de guardar.

Tras la creación, el lote aparece en el listado y es accesible desde la vista de detalle.

**Vista de Edición de Lote**

* Desde la vista de detalle, el usuario selecciona editar lote (RFN-05).

* El formulario se completa con los datos actuales del lote.

* Se aplican las mismas validaciones que en la creación.

* Los cambios se reflejan inmediatamente en la lista y detalle del lote.

**Eliminación de Lote**

* Desde la vista de detalle, el usuario puede eliminar un lote (RFN-06).

* El sistema solicita confirmación antes de eliminar.

* Tras eliminarlo, el lote desaparece de la lista y no puede recuperarse desde el MVP.

###  Requerimientos Funcionales Implementados (Entrega 1)

RFN-01 – Listado de lotes

RFN-02 – Búsqueda de lotes

RFN-03 – Visualización de detalle de lote

RFN-04 – Creación de lote

RFN-05 – Edición de lote

RFN-06 – Eliminación de lote

### Requerimientos No Implementados (Pendientes)

Autenticación de usuarios y roles (Tienda/Consumidor/Admin)

Integración de pagos (sandbox o real)

Métricas y panel de KPIs

Notificaciones de última hora

Gestión de reservas y ventana de retiro