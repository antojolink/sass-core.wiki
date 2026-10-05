# Propuesta de Proyecto: Plataforma Multi-Tenant de Menús Digitales (SaaS)

## Descripción del Proyecto
El proyecto consiste en el desarrollo de una plataforma SaaS (Software as a Service) enfocada en la creación y alojamiento de menús digitales mediante códigos QR para negocios gastronómicos pequeños y medianos. El sistema utilizará una arquitectura *Multi-Tenant* y *Headless*, permitiendo que múltiples restaurantes administren su menú desde un panel centralizado, mientras que los comensales visualizan una interfaz de carga ultrarrápida optimizada para dispositivos móviles (Jamstack) sin necesidad de descargar aplicaciones.

---

## 1. Componentes y Métodos

El sistema se compone de los siguientes módulos o entidades principales (Componentes):

1. **Tenant (Restaurante):** Gestiona la identidad del negocio, configuración visual (tema, colores) y datos de contacto.
2. **Categoría:** Agrupador lógico para clasificar los elementos del menú (ej. Bebidas, Postres, Platos Fuertes).
3. **Producto (Platillo):** Entidad que almacena el nombre, descripción, precio, imagen y disponibilidad.
4. **Usuario (Administrador):** Credenciales de acceso para el dueño del negocio al panel de control.

### Diagrama de Clases (Métodos CRUD y Componentes)

```mermaid
classDiagram
    class Restaurante {
        +UUID id
        +String nombre
        +String slug
        +String tema_color
        +String logo_url
        +obtenerMenu()
        +actualizarConfiguracion()
    }

    class Usuario {
        +UUID id
        +String email
        +String password_hash
        +String rol
        +login()
        +logout()
        +recuperarPassword()
    }

    class Categoria {
        +UUID id
        +String nombre
        +Int orden
        +crearCategoria()
        +editarCategoria()
        +eliminarCategoria()
        +listarCategorias()
    }

    class Producto {
        +UUID id
        +String nombre
        +String descripcion
        +Float precio
        +Boolean disponible
        +String imagen_url
        +crearProducto()
        +editarProducto()
        +cambiarDisponibilidad()
        +eliminarProducto()
    }

    Usuario "1" -- "1..*" Restaurante : administra >
    Restaurante "1" -- "1..*" Categoria : tiene >
    Categoria "1" -- "1..*" Producto : contiene >

```

---

## 2. Stack Tecnológico

* **Frontend (Menús de Comensales):** Astro o Next.js para carga estática y máxima velocidad.
* **Frontend (Panel de Administración):** React.js.
* **Backend / Base de Datos:** Supabase (PostgreSQL) / Node.js.
* **Almacenamiento de Imágenes:** Amazon S3 (o bucket compatible).
* **Hosting / Infraestructura:** Vercel o AWS CloudFront.
* **Contenedores:** Docker.
* **CI/CD:** GitHub Actions.

---

## 3. Recursos e Infraestructura

### Diagrama de Infraestructura

```mermaid
flowchart TD
    Comensal(["📱 Celular del Comensal"])
    Admin(["💻 PC del Restaurantero"])
    
    subgraph Red ["Capa de Red / CDN"]
        CF["🌐 CDN / Azure Front Door"]
    end
    
    subgraph AppWeb ["Aplicación Web (Contenedores)"]
        WebApp["⚡ Frontend Estático <br> Astro/Next.js"]
        Dashboard["⚙️ Panel de Administración <br> React"]
    end
    
    subgraph Datos ["Capa de Datos (Data Layer)"]
        DB[("🗄️ Base de Datos <br> PostgreSQL")]
        S3["📁 Object Storage <br> Bucket de Imágenes"]
    end

    Comensal -->|Escanea QR| CF
    CF --> WebApp
    WebApp -->|Consulta Datos Públicos| DB
    WebApp -->|Carga Fotos| S3
    
    Admin -->|Inicia Sesión| Dashboard
    Dashboard <-->|Operaciones CRUD| DB
    Dashboard -->|Sube Fotos| S3
```

---

## 4. Diagrama de Deployment (Despliegue)

```mermaid
 flowchart TD
    Dev(["👨‍💻 Desarrollador"])

    subgraph ControlVersiones ["Estrategia de Ramas (GitHub)"]
        RamaFeature["🌿 Rama: feature/nueva-funcion"]
        RamaMain["🌳 Rama: main (Producción)"]
    end

    subgraph Pipeline ["Pipeline CI/CD (GitHub Actions)"]
        TestUnit["🧪 Ejecutar Pruebas Unitarias (Jest)"]
        CheckTest{"¿Pasaron <br>las pruebas?"}
        BuildCode["🛠️ Construir Código (Build)"]
        BuildDocker["🐳 Crear Imagen Docker"]
    end

    subgraph Hub ["Registro (Docker Hub)"]
        PushDocker["📤 Almacenar Imagen <br> (mimenu/app:latest)"]
    end

    subgraph Nube ["Entorno de Producción (AWS)"]
        AppServer["🚀 Instancia Servidor (Contenedor)"]
        StaticS3["🪣 AWS S3 (Archivos Estáticos Frontend)"]
    end

    %% Relaciones y Flujo
    Dev -->|Desarrolla| RamaFeature
    RamaFeature -->|Pull Request / Merge| RamaMain
    
    RamaMain -->|Trigger Automático| TestUnit
    TestUnit --> CheckTest
    
    CheckTest -->|No| Fail(["❌ Detener Despliegue <br> (Notificar Error)"])
    CheckTest -->|Sí| BuildCode
    
    BuildCode --> BuildDocker
    BuildDocker --> PushDocker
    
    PushDocker -->|Actualizar Servicio| AppServer
    BuildCode -->|Sincronizar Archivos| StaticS3
```

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador / Dueño
    participant Dashboard as Dashboard (React)
    participant API as Base de Datos (Supabase)
    participant S3 as Bucket (S3/CloudFront)
    participant WebApp as Web App (Astro/Next.js)
    actor Comensal as Comensal

    Note over Admin, S3: Fase 1: Creación y Configuración del Tenant (Sin escribir código)
    Admin->>Dashboard: 1. Registra el local (ej. "Tacos Pepe"), elige plantilla y colores
    Dashboard->>API: 2. Crea registro del Tenant (slug: 'tacos-pepe')
    API-->>Dashboard: Confirma creación
    
    Admin->>Dashboard: 3. Sube logotipo y fotos de platillos
    Dashboard->>S3: 4. Sube archivos a la ruta /uploads/tacos-pepe/
    S3-->>Dashboard: Devuelve URLs de las imágenes
    
    Admin->>Dashboard: 5. Registra categorías, platillos y precios
    Dashboard->>API: 6. Guarda el menú en la base de datos
    
    Note over Admin, Comensal: ¡El menú ya está en vivo! No se requiere ningún "Build" o "Deploy" en el servidor.

    Note over WebApp, Comensal: Fase 2: Consumo por parte del cliente final
    Comensal->>WebApp: 7. Escanea el código QR (Entra a mimenu.app/tacos-pepe)
    WebApp->>API: 8. Consulta la configuración y platillos usando el 'slug'
    API-->>WebApp: 9. Retorna JSON (Colores, Plantilla, Productos)
    WebApp->>S3: 10. Descarga imágenes cacheadas desde la CDN
    WebApp-->>Comensal: 11. Renderiza el menú en el celular en milisegundos
```
---

## 5. Pruebas Unitarias

Se implementarán pruebas unitarias automatizadas utilizando **Jest** y **React Testing Library** para asegurar la fiabilidad de las reglas de negocio principales:

* **Pruebas de Componentes Frontend:** Validar que los productos con bandera `disponible = false` no permitan agregar órdenes o muestren la etiqueta de "Agotado".
* **Pruebas de Lógica de Negocio:** Validación de que el cálculo del panel de control guarde correctamente el precio con dos decimales y proteja las rutas administrativas de usuarios no autenticados.

---

## 6. Docker Hub

La API/Backend y el panel administrativo estarán *dockerizados*.

* El archivo `Dockerfile` definirá la imagen base de Node.js/Nginx, instalará dependencias e incluirá el código fuente.
* Mediante el flujo de integración continua, cada versión estable generará una imagen que se subirá al repositorio de **Docker Hub**, etiquetada con su respectiva versión (ej. `v1.0.0` y `latest`), facilitando así la orquestación y el despliegue en cualquier proveedor de nube.

---

## 7. Estrategia de Ramas

Se utilizará el modelo de trabajo basado en **GitHub Flow**:

1. **`main`:** Es la rama principal. Todo código en `main` debe ser estable y estar listo para desplegarse a producción.
2. **`feature/*`:** Ramas de funcionalidad (ej. `feature/crud-productos`, `feature/login`). Todo desarrollo nuevo se hará creando una rama a partir de `main`.
3. **Pull Requests (PR):** Una vez terminada la funcionalidad, se crea un PR hacia `main`. Este PR debe pasar las pruebas de GitHub Actions antes de ser mezclado (*merged*).

---

## 8. Plan de Trabajo (GitHub Project Board / Backlog)

El proyecto se gestionará mediante la herramienta Kanban (Board) nativa de GitHub Projects. A continuación, el backlog inicial a cargar como *Issues*:

1. **Issue #1:** Configuración inicial del repositorio (Git, Dockerfile base y README).
2. **Issue #2:** Diseño del modelo relacional en PostgreSQL (Restaurante, Categoria, Producto).
3. **Issue #3:** Desarrollo de la API REST / Backend: Métodos CRUD para Categorías.
4. **Issue #4:** Desarrollo de la API REST / Backend: Métodos CRUD para Productos.
5. **Issue #5:** Implementación del sistema de Autenticación (Login/Logout del restaurante).
6. **Issue #6:** Desarrollo de UI del Panel de Administración y ruteo protegido.
7. **Issue #7:** Integración de la subida de fotos de productos al Bucket de almacenamiento.
8. **Issue #8:** Desarrollo del Menú Público Móvil (Generación dinámica por Slug del tenant).
9. **Issue #9:** Integración de un generador de código QR desde el panel administrativo.
10. **Issue #10:** Configuración de flujos CI/CD en GitHub Actions y enlace a Docker Hub.
11. **Issue #11:** Desarrollo y ejecución de Pruebas Unitarias.
12. **Issue #12:** Configuración y Despliegue en la infraestructura en la nube.

