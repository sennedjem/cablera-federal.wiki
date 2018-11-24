## Instalacion

### Backend
* Instalar php
* Instalar composer
* Descargar el proyecto backend: https://github.com/sennedjem/cablera-federal-backend
* Hacer un composer install en la ruta del proyecto backend
* Agregar las migraciones: `php artisan migrate`
* Correr el seeder de sitios: `php artisan db:seed --class=Sites`
* Para correr el servidor hay que lanzar el siguiente comando en ruta de backend: `php artisan serve`

### Frontend
* Instalar npm y node
* Instalar cliente de Angular
* Descargar el proyecto frontend: https://github.com/sennedjem/cablera-federal-frontend
* Hacer un npm install en la ruta del proyecto frotend
* Para correr el servidor hay que lanzar el siguiente comando en ruta de frontend: `npm serve`