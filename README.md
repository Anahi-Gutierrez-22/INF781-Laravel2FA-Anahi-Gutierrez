# INF781-Laravel2FA-Anahi

Proyecto desarrollado para la materia INF781 - Seguridad de Software.  
La aplicación implementa autenticación de dos factores (2FA) usando Laravel 13, PostgreSQL y Google Authenticator mediante códigos TOTP.

## Tecnologías utilizadas

- Laravel 13
- PHP 8.3
- PostgreSQL
- Laravel Breeze
- Google2FA
- Tailwind CSS

## Requisitos

Antes de ejecutar el proyecto se debe tener instalado:

- PHP 8.3 o superior
- Composer
- Node.js y NPM
- PostgreSQL
- Git

## Instalación del proyecto

Clonar el repositorio:

```bash
git clone https://github.com/TU-USUARIO/INF781-Laravel2FA-Anahi.git
```

Entrar a la carpeta del proyecto:

```bash
cd INF781-Laravel2FA-Anahi
```

Instalar dependencias de PHP:

```bash
composer install
```

Instalar dependencias de Node:

```bash
npm install
```

Copiar el archivo .env:

```bash
copy .env.example .env
```

Generar la clave de Laravel:

```bash
php artisan key:generate
```

Configurar PostgreSQL en el archivo `.env`

Ejecutar migraciones:

```bash
php artisan migrate
```

Compilar los assets:

```bash
npm run build
```

Iniciar el servidor:

```bash
php artisan serve
```

## Funcionalidades

- Registro e inicio de sesión
- Autenticación con Laravel Breeze
- Activación y desactivación de 2FA
- Generación de códigos QR
- Verificación OTP con Google Authenticator
- Protección de rutas mediante middleware

## .gitignore

El proyecto excluye:

```gitignore
.env
/vendor
/node_modules
```

## Versión

Tag final del laboratorio:

```bash
v1.0
```

## Datos de contacto

Nombre: Anahi Gutiérrez Cárdenas  
Carrera: Ingeniería Informática  
Universidad: Universidad Autónoma Tomás Frías