## Objetivo del Proyecto

El objetivo principal de Park-Pay es solucionar la ineficiencia y el estrés asociados con la búsqueda de estacionamiento en zonas concurridas. El proyecto busca ofrecer una plataforma tecnológica que centralice la gestión de cajones, permita a los usuarios asegurar su lugar antes de llegar y automatice el proceso de acceso y pago.

## Alcance

El sistema **SÍ** CUBRE:

* Gestión y autenticación de usuarios.

* Registro de múltiples vehículos por usuario, diferenciando por tipo (AUTOMOVIL, MOTOCICLETA, ELECTRICO).

* Gestión de tarifas y cajones de estacionamiento.

* Visualización de un mapa de ocupación en tiempo real.

* Flujo de reserva "Al Instante" (con 30 min. de gracia para escanear QR).

* Flujo de reserva "A Futuro" (agendada para una fecha/hora específica).

* Validación de acceso mediante un codigo_acceso único (simulando escaneo QR).

* Cálculo de cobros por tiempo y gestión de tiempo extra.

* Una API RESTful que centraliza toda la lógica de negocio.

El sistema **NO** CUBRE (en esta versión):

* Integración con hardware de barreras físicas (plumas de acceso).

* Integración real con pasarelas de pago (se simula con la API del banco).

* Gestión de pagos en efectivo o en sitio.

Tecnologías Usadas

* Frontend: HTML5, CSS3, JavaScript (Desplegado en Vercel)

* Backend: Node.js, Express.js (Desplegado en Render)

* Base de Datos: PostgreSQL (Desplegado en Supabase)

* Gestión de Conexión DB: node-postgres (pg)