# 🧾 API REST – Gestión de Clientes y Pedidos (PHP + MySQL + XAMPP)

API REST desarrollada con **PHP nativo** y **MySQL**, usando **PDO con consultas preparadas** para prevenir inyección SQL. Diseñada para correr sobre **XAMPP** en entorno local.

---

## 📁 Estructura del proyecto

```
api_clientes/
├── api_clientes/
│   ├── config.php        ← Configuración de BD y cabeceras HTTP
│   ├── conexion.php      ← Conexión PDO a MySQL
│   ├── utils.php         ← Funciones helper (responder, validar, limpiar)
│   ├── clientes.php      ← CRUD completo de clientes
│   ├── pedidos.php       ← Crear y listar pedidos
│   └── database.sql      ← Esquema y datos de prueba
├── postman/
│   └── API_REST_XAMPP_CLIENTES.postman_collection.json
├── assets/               ← Imágenes del proyecto
└── README.md
```

---

## 🗄️ Modelo de datos

```sql
CREATE TABLE clientes (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    nombre     VARCHAR(100) NOT NULL,
    correo     VARCHAR(120) NOT NULL UNIQUE,
    telefono   VARCHAR(30)  NULL,
    creado_en  TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE pedidos (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    cliente_id  INT NOT NULL,
    producto    VARCHAR(120) NOT NULL,
    cantidad    INT NOT NULL DEFAULT 1,
    estado      ENUM('pendiente','pagado','enviado','cancelado') DEFAULT 'pendiente',
    creado_en   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (cliente_id) REFERENCES clientes(id) ON DELETE CASCADE
);
```

---

## 🚀 Instalación y ejecución en XAMPP

### 1. Instala y abre XAMPP
- Descarga desde: https://www.apachefriends.org/
- Abre el **Panel de Control de XAMPP**
- Inicia los módulos **Apache** y **MySQL**

### 2. Copia el proyecto
Copia la carpeta `api_clientes` dentro de:
```
C:\xampp\htdocs\         (Windows)
/opt/lampp/htdocs/       (Linux/Mac)
```
Resultado esperado: `htdocs/api_clientes/`

### 3. Crea la base de datos
- Abre tu navegador en `http://localhost/phpmyadmin`
- Haz clic en **"Nueva"** para crear base de datos  
  *(o usa el menú SQL y ejecuta el contenido de `database.sql`)*
- Selecciona la nueva base de datos e importa el archivo `database.sql`

### 4. Verifica la configuración
Abre `api_clientes/config.php` y confirma:
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'api_clientes_db');
define('DB_USER', 'root');
define('DB_PASS', '');   // En XAMPP la contraseña es vacía por defecto
```

### 5. Prueba la API
Abre en el navegador:
```
http://localhost/api_clientes/clientes.php
```
Deberías ver un JSON con los clientes de prueba.

---

## 📡 Endpoints disponibles

### Clientes (`clientes.php`)

| Método   | URL                                      | Descripción              | Body requerido            |
|----------|------------------------------------------|--------------------------|---------------------------|
| `GET`    | `/api_clientes/clientes.php`             | Listar todos los clientes| —                         |
| `GET`    | `/api_clientes/clientes.php?id=1`        | Obtener cliente por ID   | —                         |
| `POST`   | `/api_clientes/clientes.php`             | Crear cliente            | `nombre`, `correo`        |
| `PUT`    | `/api_clientes/clientes.php?id=1`        | Actualizar cliente       | `nombre`, `correo`        |
| `DELETE` | `/api_clientes/clientes.php?id=1`        | Eliminar cliente         | —                         |

### Pedidos (`pedidos.php`)

| Método | URL                               | Descripción       | Body requerido                              |
|--------|-----------------------------------|-------------------|---------------------------------------------|
| `GET`  | `/api_clientes/pedidos.php`       | Listar pedidos    | —                                           |
| `POST` | `/api_clientes/pedidos.php`       | Crear pedido      | `cliente_id`, `producto`, `cantidad`, `estado` |

---

## 📋 Ejemplos de requests (JSON)

### POST – Crear cliente
```json
{
  "nombre": "Valentina Muñoz",
  "correo": "valentina@correo.cl",
  "telefono": "+56944444444"
}
```

### PUT – Actualizar cliente
```json
{
  "nombre": "Valentina Muñoz Actualizada",
  "correo": "valentina.nueva@correo.cl",
  "telefono": "+56955555555"
}
```

### POST – Crear pedido
```json
{
  "cliente_id": 1,
  "producto": "Teclado mecánico",
  "cantidad": 1,
  "estado": "pendiente"
}
```

---

## ⚠️ Códigos de respuesta HTTP

| Código | Significado                                     |
|--------|-------------------------------------------------|
| 200    | OK – operación exitosa                          |
| 201    | Created – recurso creado                        |
| 400    | Bad Request – datos inválidos o faltantes       |
| 404    | Not Found – recurso no encontrado               |
| 405    | Method Not Allowed – método HTTP no soportado   |
| 409    | Conflict – correo ya registrado                 |
| 500    | Internal Server Error – error del servidor      |

---

## 🔒 Seguridad implementada

- **PDO con consultas preparadas**: todos los parámetros de entrada se enlazan mediante `?` en los prepared statements, previniendo SQL Injection.
- **`PDO::ATTR_EMULATE_PREPARES => false`**: activa preparaciones reales en el motor MySQL, no emuladas.
- **Validación de tipos**: `filter_var()` para correos y enteros positivos.
- **Sanitización**: `trim()` + `strip_tags()` en todos los campos de texto.
- **CORS restringido**: las cabeceras solo permiten métodos y headers necesarios.

---

## 🧪 Pruebas con Postman

1. Abre Postman
2. Ve a **File → Import** (o arrastra el archivo)
3. Selecciona: `postman/API_REST_XAMPP_CLIENTES.postman_collection.json`
4. La colección tiene 9 requests listos para ejecutar

---

## 🎥 Guión para el video (máx. 3 min)

| Tiempo     | Contenido                                                          |
|------------|---------------------------------------------------------------------|
| 0:00–0:30  | Mostrar XAMPP corriendo (Apache + MySQL) y la estructura del proyecto |
| 0:30–1:30  | Ejecutar los endpoints en Postman: GET, POST (201), POST duplicado (409), PUT, DELETE |
| 1:30–2:20  | Explicar el flujo: Postman → PHP (clientes.php) → PDO → MySQL → respuesta JSON |
| 2:20–3:00  | Problema técnico: "Al principio usé query() sin parámetros, lo que exponía la API a SQL Injection. Lo resolví usando prepare() + execute() con marcadores de posición `?`" |
