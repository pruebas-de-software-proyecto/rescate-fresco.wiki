# Requerimientos Funcionales (RF)
En base al contexto entregado, el equipo definió los siguientes requerimientos funcionales (sujetos a cambios):

### Requerimiento 1

* **ID:** RF-01

* **Nombre:** Registro de usuarios y selección de rol

* **Prioridad:** Alta

* **Descripción:** El sistema debe permitir el registro de nuevos usuarios (Tiendas y Consumidores) mediante un formulario. Los usuarios seleccionan su rol durante el registro. El rol de _Admin_ se gestiona internamente.

**Criterios de aceptación:**

* Registro de usuarios Tienda y Consumidor.
* Validación de correo único.
* Redirección al panel correspondiente (pendiente).

**Restricciones y validaciones:**

* Correo con formato válido y único.
* Contraseña cumple políticas mínimas.
* Campos obligatorios completos.

***


### Requerimiento 2

* **ID:** RF-02

* **Nombre:** Autenticación de Usuarios (Login)

* **Prioridad:** Alta

* **Descripción:** Los usuarios registrados deben iniciar sesión usando correo y contraseña.

**Criterios de aceptación:**

* Inicio de sesión con credenciales válidas.
* Mensaje de error si las credenciales son incorrectas.

**Restricciones y validaciones:**

* Bloqueo temporal tras múltiples intentos fallidos (pendiente).

***


### Requerimiento 3

* **ID:** RF-03

* **Nombre:** Publicación de Lote de Rescate

* **Prioridad:** Alta

* **Descripción:** La tienda puede crear y publicar un lote desde la página de Gestión de Lotes.

**Criterios de aceptación:**

* Completar formulario con nombre, categoría, descripción, stock, precios, fecha/hora de vencimiento y fotos.
* Lote aparece en la lista de lotes disponibles.

**Validaciones:**

* El stock del lote debe ser mayor a 0.
* La fecha debe ser futura.
* El precio de Rescate debe ser menor al precio original del lote.
* Se debe cargar al menos una foto.

***


### Requerimiento 4

* **ID:** RF-04

* **Nombre:** Gestión de Estado de Lotes

* **Prioridad:** Alta

* **Descripción:** La tienda puede editar o eliminar un lote desde la página de Gestión de Lotes. El CRUD básico permite actualizar información y eliminar lotes. Los estados avanzados (RESERVADO, RETIRADO, CADUCADO, CANCELADO automáticos) no están implementados.

**Criterios de aceptación:**

* Editar lote desde Gestión de Lotes.
* Eliminar lote desde Gestión de Lotes con confirmación.

**Restricciones y validaciones:**

* Solo se pueden gestionar lotes desde Gestión de Lotes.

***


### Requerimiento 5

* **ID:** RF-05

* **Nombre:** Confirmación de Retiro con QR/PIN

* **Prioridad:** Alta

* **Descripción:** La tienda debe confirmar que un consumidor retiró un lote mediante QR o PIN único.

**Criterios de aceptación:** 

* Validación del código.
* Validación de que se cambia el estado a RETIRADO.

**Restricciones y validaciones:** 

* El QR/PIN debe ser de un solo uso y estar asociado a cada reserva.


***

### Requerimiento 6

* **ID:** RF-06

* **Nombre:** Panel de Métricas de la Tienda

* **Prioridad:** Media

* **Descripción:** Mostrar métricas de impacto y rendimiento de la tienda. KPIs: kg rescatados, merma evitada, ingresos por rescate, categorías más exitosas.

***

### Requerimiento 7

* **ID:** RF-07

* **Nombre:** Exploración y Filtrado de Lotes

* **Prioridad:** Alta

* **Descripción:** Consumidor puede explorar lotes disponibles y filtrarlos por categoría, fecha de vencimiento y otros criterios.

**Criterios de aceptación:**

* Lista de lotes por defecto.
* Filtrado por categoría y fecha.
* Combinación de filtros.

**Restricciones y validaciones:**

* Al filtrar por fecha, se deben mostrar únicamente aquellos lotes que estén dentro del rango.
* Al filtrar por categoría, se deben mostrar los lotes que pertenezcan a esa categoría.


***


### Requerimiento 8

* **ID:** RF-08

* **Nombre:** Reserva Express de un Lote

* **Prioridad:** Alta

* **Descripción:** Consumidor puede reservar un lote por un tiempo limitado para completar pago simulado.


***


### Requerimiento 9

* **ID:** RF-09

* **Nombre:** Gestión de “Mis Reservas”

* **Prioridad:** Alta

* **Descripción:** Consumidor puede ver reservas activas y pasadas, acceder a QR/PIN y cancelar según política.


***


### Requerimiento 10

* **ID:** RF-10

* **Nombre:** Sistema de Notificaciones de “Última Hora”

* **Prioridad:** Media

* **Descripción:** Consumidor recibe alertas sobre lotes próximos a vencer según preferencias.


***


### Requerimiento 11

* **ID:** RF-11

* **Nombre:** Moderación de Contenidos

* **Prioridad:** Media

* **Descripción:**El _Admin_ puede revisar, editar y eliminar contenido que no cumpla con las políticas.


***

### Requerimiento 12

* **ID:** RF-12

* **Nombre:** Gestión de Categorías de Productos

* **Prioridad:** Media

* **Descripción:** El _Admin_ puede crear, editar y eliminar categorías para mantener taxonomía clara.


***


### Requerimiento 13

* **ID:** RF-13

* **Nombre:** Configuración de reglas globales

* **Prioridad:** Media

* **Descripción:** El _Admin_ puede definir reglas generales para estandarizar funcionamiento en todas las tiendas.


***

### Requerimiento 14

* **ID:** RF-14

* **Nombre:** Gestión de usuarios

* **Prioridad:** Alta

* **Descripción:** El _Admin_ puede administrar usuarios (ver, editar, bloquear).


***

### Requerimiento 15

* **ID:** RF-15

* **Nombre:** Métricas agregadas de plataforma

* **Prioridad:** Media

* **Descripción:** Admin puede ver métricas agregadas para evaluar impacto y tomar decisiones estratégicas.

***
## Implementado en esta entrega
En esta entrega se implementaron los requisitos RF-3, RF-4 y RF-7