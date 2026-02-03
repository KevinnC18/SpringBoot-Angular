# Sistema de Gestión de Productos

## 📋 Descripción del Proyecto

Este es un sistema completo de gestión de productos desarrollado como una aplicación full-stack que permite realizar operaciones CRUD (Create, Read, Update, Delete) sobre un catálogo de productos. El proyecto está dividido en dos partes principales: un backend desarrollado con Spring Boot y un frontend desarrollado con Angular.

## 🏗️ Arquitectura del Proyecto

El proyecto sigue una arquitectura de tres capas:

- **Frontend (Angular)**: Interfaz de usuario desarrollada con Angular 19, utilizando Angular Material para los componentes de UI
- **Backend (Spring Boot)**: API REST desarrollada con Spring Boot 3.4.5 que expone endpoints para gestionar productos
- **Base de Datos (H2)**: Base de datos en memoria H2 para almacenamiento persistente de productos

## 🛠️ Tecnologías Utilizadas

### Backend
- **Java 21**: Lenguaje de programación
- **Spring Boot 3.4.5**: Framework principal
- **Spring Data JPA**: Para acceso a datos
- **Hibernate**: ORM para mapeo objeto-relacional
- **H2 Database**: Base de datos en memoria
- **Maven**: Gestor de dependencias y construcción
- **Lombok**: Para reducir código boilerplate

### Frontend
- **Angular 19**: Framework frontend
- **TypeScript**: Lenguaje de programación
- **Angular Material**: Biblioteca de componentes UI
- **RxJS**: Para programación reactiva
- **Angular Router**: Para navegación entre vistas
- **Angular Forms (Reactive Forms)**: Para manejo de formularios

## 📁 Estructura del Proyecto

```
Actividad 6/
├── products-backend/          # Backend Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/devsenior/kcorreal/products_backend/
│   │   │   │   ├── Controller/
│   │   │   │   │   └── productController.java    # Controlador REST
│   │   │   │   ├── model/
│   │   │   │   │   └── Product.java              # Entidad Producto
│   │   │   │   ├── Repository/
│   │   │   │   │   └── ProductRepository.java    # Repositorio JPA
│   │   │   │   └── ProductsBackendApplication.java  # Clase principal
│   │   │   └── resources/
│   │   │       └── application.properties         # Configuración
│   │   └── test/                                 # Pruebas unitarias
│   ├── db/
│   │   └── products_db.mv.db                     # Base de datos H2
│   └── pom.xml                                   # Configuración Maven
│
└── products-frontend/         # Frontend Angular
    ├── src/
    │   ├── app/
    │   │   ├── products/
    │   │   │   ├── product-list/                 # Componente lista
    │   │   │   ├── products-form/               # Componente formulario
    │   │   │   ├── confirm-dialog/              # Componente diálogo
    │   │   │   ├── products.service.ts          # Servicio HTTP
    │   │   │   └── products.ts                  # Interface Product
    │   │   ├── app.component.ts                 # Componente raíz
    │   │   └── app.routes.ts                    # Configuración rutas
    │   └── main.ts                              # Punto de entrada
    └── package.json                             # Dependencias npm
```

## ✨ Funcionalidades

### Gestión de Productos
- ✅ **Listar productos**: Visualización de todos los productos en una tabla
- ✅ **Crear producto**: Formulario para agregar nuevos productos
- ✅ **Editar producto**: Modificación de productos existentes
- ✅ **Eliminar producto**: Eliminación con confirmación mediante diálogo
- ✅ **Validación de formularios**: Validación en tiempo real de campos requeridos
- ✅ **Notificaciones**: Mensajes de éxito/error usando Material Snackbar

### Características Técnicas
- **CORS habilitado**: Comunicación entre frontend y backend
- **Validación de datos**: Validación tanto en frontend como backend
- **Manejo de errores**: Gestión adecuada de errores HTTP
- **Interfaz responsive**: Diseño adaptable usando Angular Material
- **Modo mock**: Opción para probar la UI sin backend (deshabilitado por defecto)

## 📡 API Endpoints

El backend expone los siguientes endpoints REST:

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/products` | Obtener todos los productos |
| `GET` | `/api/products/{id}` | Obtener un producto por ID |
| `POST` | `/api/products` | Crear un nuevo producto |
| `PUT` | `/api/products/{id}` | Actualizar un producto existente |
| `DELETE` | `/api/products/{id}` | Eliminar un producto |

### Modelo de Datos (Product)

```json
{
  "id": 1,
  "name": "Nombre del producto",
  "description": "Descripción del producto",
  "price": 99.99,
  "quantity": 10
}
```

## 🗄️ Base de Datos

### Esquema de la Tabla Product

La entidad `Product` se mapea a una tabla con la siguiente estructura:

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| `name` | VARCHAR | NOT NULL |
| `description` | VARCHAR | NOT NULL |
| `price` | DOUBLE | NOT NULL |
| `quantity` | INTEGER | NOT NULL |

### Configuración H2

- **Modo**: Base de datos en archivo (persistente)
- **Ubicación**: `./db/products_db.mv.db`
- **DDL Auto**: `update` (actualiza el esquema automáticamente)
- **Show SQL**: Habilitado para depuración

## 🎨 Componentes Frontend

### ProductListComponent
- Muestra todos los productos en una tabla Material
- Permite editar y eliminar productos
- Incluye manejo de errores y notificaciones

### ProductFormComponent
- Formulario reactivo para crear/editar productos
- Validación en tiempo real
- Modo dual: creación y edición según la ruta

### ConfirmDialogComponent
- Diálogo de confirmación para acciones destructivas
- Personalizable con mensajes y colores de botones

## 🔧 Configuración de Desarrollo

### Variables de Entorno

**Backend (`application.properties`):**
```properties
spring.application.name=simple-products-backend
spring.datasource.url=jdbc:h2:file:./db/products_db
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
```

**Frontend (`products.service.ts`):**
- URL del API: `http://localhost:8080/api/products`
- Modo mock: `false` (conectado al backend)

### CORS

El backend está configurado para aceptar peticiones desde `http://localhost:4200` (puerto por defecto de Angular).

## 📝 Rutas de la Aplicación

| Ruta | Componente | Descripción |
|------|------------|-------------|
| `/` | Redirige a `/products` | Ruta raíz |
| `/products` | ProductListComponent | Lista de productos |
| `/products/new` | ProductFormComponent | Crear nuevo producto |
| `/products/edit/:id` | ProductFormComponent | Editar producto existente |

## 📦 Construcción para Producción

### Backend
```bash
cd products-backend
mvnw clean package
```
El JAR se generará en `target/products-backend-0.0.1-SNAPSHOT.jar`

### Frontend
```bash
cd products-frontend
ng build --configuration production
```
Los archivos estáticos se generarán en `dist/product-frontend/`

## 👥 Autores

Este proyecto fue desarrollado por:

- [@KevinC18](https://github.com/KevinnC18)
- **Saleth Ibarra**

## 📄 Licencia

Este proyecto es parte de una actividad académica de la Corporación Universitaria Iberoamericana.

