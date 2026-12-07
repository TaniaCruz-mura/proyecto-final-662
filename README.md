BiblioApp
Tania Cruz 

App móvil en Flutter para gestionar una biblioteca (libros y categorías), conectada a una API REST propia hecha en Laravel con Sanctum.

Tecnologías

Flutter, Dart, Provider, http, SQLite (sqflite), shared_preferences, Laravel, Sanctum.

Funcionalidades

Inicio de sesión con token Sanctum

CRUD completo de libros contra la API

Búsqueda y filtro por categoría

Instalación y ejecución

Clonar la API: [https://github.com/TU_USUARIO/biblio_api](https://github.com/TaniaCruz-mura/proyecto-final-662/edit/main/README.md)

Ejecutar composer install, copiar .env.example a .env y configurar la base de datos

Ejecutar php artisan key:generate

Ejecutar php artisan migrate:fresh --seed

Ejecutar php artisan serve --host=0.0.0.0 --port=8000

Clonar esta app y ejecutar flutter pub get

Ejecutar flutter run

Usuario de prueba: tania@biblio / 123456789

Estructura

lib/models, lib/services, lib/providers, lib/screens, lib/widgets, lib/database, lib/config
