Guía para configurar el entorno de desarrollo local.

## Requisitos Previos

* Node.js: v18.x o superior.

* npm: v9.x o superior.

* PostgreSQL: Una instancia de base de datos. Se recomienda crear un proyecto gratuito en [Supabase](https://supabase.com/).

Guía de Instalación

* 1. Base de Datos (Supabase)

* * Crea un nuevo proyecto en Supabase.

* * Guarda tu connection string de PostgreSQL (la necesitarás para el backend).

* * Ve al SQL Editor de Supabase.

* * Ejecuta el script de la base de datos park_pay_db_postgres_corregido.sql para crear las tablas (Usuarios, Vehiculos, Tarifas, CajonesEstacionamiento) y los ENUMs.

* * Ejecuta el script ReservasAnticipadas.sql para crear la tabla de reservas, las funciones, triggers y vistas.

* * (Opcional) Ejecuta el script Datos_Iniciales_ParkPay.sql para poblar la base de datos con tarifas y cajones de ejemplo.

* 2. Backend (Node.js API)

Clona el repositorio:

git clone [https://github.com/TU_USUARIO/TU_REPO.git](https://github.com/TU_USUARIO/TU_REPO.git)
cd TU_REPO/backend


Instala las dependencias:

npm install


Crea un archivo .env en la raíz de la carpeta backend/ y añade tu connection string de Supabase:

# Reemplaza con tu connection string de Supabase
DATABASE_URL="postgresql://postgres:[TU_PASSWORD]@[TU_HOST].supabase.co:5432/postgres"

# Puerto para el servidor local
PORT=5000


3. Frontend (HTML/JS)

No requiere instalación de dependencias. Puedes abrir el archivo Interfaz_Cliente_Visual_ParkPay.html directamente en tu navegador (aunque se recomienda un servidor local simple).

Ejecución Inicial

Iniciar el Backend:

# Desde la carpeta /backend
npm start


El servidor de la API estará corriendo en http://localhost:5000.

Iniciar el Frontend:
Puedes usar una extensión de VSCode como "Live Server" para abrir Interfaz_Cliente_Visual_ParkPay.html o usar npx serve desde la carpeta frontend/.
