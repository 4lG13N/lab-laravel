# Laboratorio #2 – Implementación del Login en Laravel

## Unidad I: Modelo Vista Controlador (MVC)

### Introducción
Este laboratorio tuvo como objetivo la implementación de un módulo de login en Laravel, reforzando el entendimiento de la arquitectura Modelo–Vista–Controlador (MVC).

- **Modelos (app/Models):** representan la capa de datos y permiten la interacción con la base de datos.  
- **Vistas (resources/views):** contienen las plantillas Blade que muestran la interfaz gráfica al usuario.  
- **Controladores (app/Http/Controllers):** contienen la lógica del negocio, procesan las peticiones y retornan vistas o respuestas.  
- **Rutas (routes/web.php):** definen la URL que se asigna a un controlador o vista.  

Durante el laboratorio se utilizaron migraciones con el comando:

```bash
php artisan migrate
```

para levantar las tablas necesarias del sistema de autenticación en la base de datos.

---

### Requisitos Previos
Para ejecutar este laboratorio, se utilizaron los siguientes componentes:

- 🐘 PHP 8.4  
- 🎼 Composer 2.4.3  
- 🌐 Laravel Installer (laravel new)  
- 📦 Servidor local: WampServer  
- 🖥️ Servidor web: Apache  
- 🗄️ Base de datos: MySQL  
- ✏️ Editor de código: Visual Studio Code recomendado  
- ⚙️ NPM: utilizado para compilar assets  
- 💻 Sistema operativo: Windows 11  

---

### Flujo de Instalación y Dependencias
El flujo de comandos utilizado para configurar el login en Laravel fue el siguiente (Laravel/UI):

```bash
laravel new labLaravelLogin
cd labLaravelLogin
composer require laravel/ui
php artisan ui bootstrap --auth
npm install && npm run dev
php artisan migrate
```

---

### Base de Datos

- Configuración del archivo `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=labLaravelLogin
DB_USERNAME=root
DB_PASSWORD=
```

- Migraciones ejecutadas:

```bash
php artisan migrate
```

Esto generó las tablas de usuarios, contraseñas y sesiones necesarias para la autenticación.

---

### 🔐 Backup de la Base de Datos

Se generó un respaldo de la base de datos con el siguiente comando en **PowerShell** (usando la ruta completa a `mysqldump.exe` de MySQL 9.1.0):

```powershell
& "D:\wamp64\bin\mysql\mysql9.1.0\bin\mysqldump.exe" -u root -p labLaravelLogin > "D:\wamp64\www\labLaravelLogin\backup_labLaravelLogin.sql"
```

- **root** → usuario de la base de datos.  
- **labLaravelLogin** → nombre de la base de datos.  
- **backup_labLaravelLogin.sql** → archivo de respaldo generado en la carpeta del proyecto.  

📌 Archivo generado:  
`D:\wamp64\www\labLaravelLogin\backup_labLaravelLogin.sql`

Para restaurar el backup, el comando es:

```powershell
& "D:\wamp64\bin\mysql\mysql9.1.0\bin\mysql.exe" -u root -p labLaravelLogin < "D:\wamp64\www\labLaravelLogin\backup_labLaravelLogin.sql"
```

👉 El archivo `backup_labLaravelLogin.sql` debe mantenerse dentro del repositorio como evidencia.

---

### Resultados
El resultado del laboratorio fue un sistema de autenticación funcional en Laravel, permitiendo registro, inicio y cierre de sesión.

---

### Dificultades y Soluciones
- ❌ **Error de conexión a la base de datos:** el archivo `.env` no coincidía con las credenciales de MySQL.  
  ✅ Solución: corregir `DB_DATABASE`, `DB_USERNAME` y reiniciar MySQL.  

- ❌ **Error en migraciones:** tablas duplicadas o conflictos al correr `php artisan migrate`.  
  ✅ Solución: ejecutar `php artisan migrate:fresh` para limpiar y volver a generar la base.  

- ❌ **Problemas con dependencias de Node/NPM:** conflicto con versiones de npm.  
  ✅ Solución: actualizar npm con `npm install -g npm`.  

---

### Referencias
- [Laravel Official Documentation](https://laravel.com/docs)  
- [Laravel UI](https://github.com/laravel/ui)  
- [MySQL Dump Guide](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)  

---

### Footer
Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

- **Nombre:** Wilson Wang  
- **Correo:** wilson.wang@utp.ac.pa  
- **Curso:** Ingeniería Web  
- **Instructor del Laboratorio:** Irina Fong  
- **Fecha de Ejecución del Laboratorio:** 28 de septiembre de 2025  
