# Servidor de documentos

Microservicio para el almacenamiento y la gestión de documentos con autenticación y autorización.

## Características

- 📄 Almacenamiento de documentos (archivos y JSON)
- 🔐 Autenticación JWT
- 👥 Gestión de derechos de acceso
- 🚀 Respuestas rápidas gracias al almacenamiento en caché
- 📁 Carga de archivos con metadatos

## Requisitos

- Go 1.20+
- MySQL 8.0+

## Instalación

1. Clonar el repositorio:
```bash
   git clone https://github.com/yourusername/docs-server.git
   cd docs-server
```
2.  Configurar (véase la sección «Configuración»)
    
3.  Instalar dependencias:

```bash
    go mod tidy
```
4.  Iniciar el servidor:

```bash
    go run cmd/main.go
 ```   

## Configuración

Crear el archivo  `config.yml`  en la raíz del proyecto o en  `/etc/docs-server/`:

```yaml

servidor:
  host: "127.0.0.1"
  puerto: "8080"

base de datos:
  dsn: "usuario:contraseña@tcp(localhost:3306)/docs_db"

autenticación:
  admin_token: "su-token-administrador-secreto"
  jwt_secret: "base64-encoded-32-byte-secret"

storage:
  upload_dir: "uploads"
```
O utilice variables de entorno:

```bash
export DB_DSN="user:password@tcp(localhost:3306)/docs_db"
export JWT_SECRET="your-jwt-secret"
```

## Puntos finales de la API

### Autenticación

-   `POST /api/register`  - Registro (solo para administradores)
    
-   `POST /api/auth`  - Inicio de sesión (obtención del token)

-   `DELETE /api/auth/:token`  - Cierre de sesión (invalidación del token)


### Documentos

-   `POST /api/docs`  - Cargar documento
    
-   `GET /api/docs`  - Lista de documentos

-   `GET /api/docs/:id`  - Obtener documento

-   `DELETE /api/docs/:id`  - Eliminar documento

### Documentación detallada
docs/swagger

Traducido con DeepL (https://dee.pl/apps)