## Explicación y Justificación de Tecnologías

### 1. Frontend: React

**React** es una biblioteca de JavaScript esencial para construir **interfaces de usuario (UI) declarativas**, cuyo concepto principal se basa en el uso de **componentes reutilizables**.

**Justificación de uso:**

* **Experiencia de Usuario (UX) Ágil:** Permite construir una interfaz moderna y rápida, fundamental para la Reserva Express y la Exploración y Filtrado de lotes , que deben actualizarse sin recargar toda la página.
* **Eficiencia en el Desarrollo:** Su arquitectura basada en componentes acelera el desarrollo y garantiza la consistencia visual en elementos clave como las tarjetas de lote y los formularios de publicación.

### 2. Backend: NodeJS

**NodeJS** es un entorno de ejecución que permite ejecutar JavaScript del lado del servidor. Se caracteriza por su modelo **asíncrono y no bloqueante**.

**Justificación de uso:**

* **Rendimiento y Escalabilidad:** Su modelo asíncrono es ideal para gestionar las múltiples operaciones de I/O (consultas a la DB, manejo de estados) de un *marketplace*. Esto permite a NodeJS manejar muchas peticiones simultáneas de manera eficiente.
* **Lógica de Negocio Central:** Es la capa responsable de implementar las **Validaciones Críticas** (e.g., $Precio\text{Rescate} < Precio\text{Original}$) y el control estricto del **Ciclo de Vida del Lote** (PUBLICADO $\to$ RESERVADO $\to$ RETIRADO).

### 3. Base de Datos: MongoDB

**MongoDB** es una base de datos **NoSQL** orientada a documentos (formato BSON/JSON), que no impone un esquema fijo.

**Justificación de uso:**

* **Flexibilidad de Esquema:** Es perfecta para el modelo de "Lotes de Rescate" donde la información del producto puede variar (un lote de frutas tiene diferentes atributos que un lote de pan). MongoDB se adapta a esta variedad sin requerir complejas migraciones.
* **Integración Natural:** Su formato nativo JSON se sincroniza perfectamente con el *stack* de JavaScript (NodeJS), simplificando la capa de persistencia de datos.

### 4. Cloud/Despliegue: Microsoft Azure

**Microsoft Azure** es la plataforma de servicios en la nube de Microsoft, utilizada para proporcionar la infraestructura necesaria para el *hosting* de aplicaciones.

**Justificación de uso:**

* **Entorno Robusto:** Proporciona un entorno escalable y de nivel empresarial para desplegar la aplicación completa (Frontend, Backend, DB), lo que es fundamental para la disponibilidad continua de la aplicación.

### 5. Herramientas de Testing: Vitest + React Testing Library

* **Vitest (Pruebas Unitarias):**
    * **Justificación:** *Framework* rápido y moderno elegido para escribir **pruebas unitarias** en el *Backend* (NodeJS). Es crucial para validar la **lógica de negocio** más sensible (precios, fechas, stock) y el correcto **Ciclo de Vida del Lote**.
* **React Testing Library (RTL):**
    * **Justificación:** Se enfoca en probar los componentes del Frontend **como lo haría un usuario final**. Esto asegura que las interacciones críticas (Reserva Express, Formularios) sean fluidas, probando la usabilidad y la correcta interacción con el *Backend*.