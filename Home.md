Propuesta de Proyecto Final: MenúDigital SaaS1. PresentaciónTítulo del Proyecto: MenúDigital SaaS - Plataforma Multi-Tenant de Menús Digitales para Restaurantes Locales.Descripción del proyecto:
MenúDigital es una plataforma de Software as a Service (SaaS) diseñada para digitalizar la experiencia de consulta de menús en negocios gastronómicos medianos y pequeños (neverías, cafeterías, taquerías). El sistema utiliza una arquitectura multi-tenant (un solo núcleo de código que atiende a múltiples clientes) para ofrecer tiempos de carga ultrarrápidos mediante contenido estático. Permite a los dueños de los restaurantes administrar sus platillos, categorías y precios a través de un panel de control nativo, reflejando los cambios en tiempo real en una interfaz web móvil accesible mediante códigos QR físicos.2. Componentes y Métodos (CRUD)El sistema se compone de cuatro entidades principales orientadas al negocio. A continuación, se detallan sus componentes y los métodos que las operan:Diagrama de ClasesclassDiagram
    class Restaurante {
        +UUID id
        +String nombre
        +String slug
        +String tema_color
        +Boolean activo
        +crearRestaurante()
        +obtenerRestaurantePorSlug()
        +actualizarTema()
        +eliminarRestaurante()
    }
    class Categoria {
        +UUID id
        +UUID restaurante_id
        +String nombre
        +Int orden
        +crearCategoria()
        +obtenerCategorias()
        +actualizarOrden()
        +eliminarCategoria()
    }
    class Platillo {
        +UUID id
        +UUID categoria_id
        +String nombre
        +String descripcion
        +Float precio
        +String imagen_url
        +Boolean disponible
        +crearPlatillo()
        +obtenerPlatillosPorCategoria()
        +actualizarPrecio()
        +cambiarDisponibilidad()
        +eliminarPlatillo()
    }
    class UsuarioAdmin {
        +UUID id
        +UUID restaurante_id
        +String email
        +String passwordHash
        +String rol
        +registrarUsuario()
        +autenticarUsuario()
        +actualizarPassword()
        +eliminarUsuario()
    }

    Restaurante "1" -- "*" Categoria : contiene
    Restaurante "1" -- "*" UsuarioAdmin : gestionado por
    Categoria "1" -- "*" Platillo : agrupa

3. Stack TecnológicoEl proyecto será desarrollado utilizando tecnologías modernas y escalables:Frontend (App Cliente): Next.js (React), Tailwind CSS (para el manejo dinámico de estilos por plantilla).Backend / API (Panel Admin): Node.js con Express o NestJS.Base de Datos: PostgreSQL (alojado en Supabase para acelerar el desarrollo).Infraestructura en la Nube: Amazon Web Services (AWS).Contenedores: Docker y Docker Hub.Pruebas (Testing): Jest (Pruebas unitarias para la lógica de cálculo de precios y controladores).CI/CD: GitHub Actions.4. Recursos e Infraestructura (Deployment)Para el despliegue del proyecto se utilizará una arquitectura orientada a alta disponibilidad y bajo costo, ideal para el modelo multi-tenant.(Nota para la presentación en PDF: Se recomienda recrear este diagrama en draw.io o PowerPoint utilizando el paquete de [íconos oficiales de AWS](https://aws.amazon.com/architecture/icons/) para cumplir visualmente con la rúbrica).Diagrama de Infraestructura y Deploymentgraph TD
    User([Comensal / Teléfono Móvil])
    Admin([Dueño del Restaurante])
    
    subgraph AWS_Cloud [Nube de AWS]
        DNS[Route 53<br/>DNS & Wildcard SSL]
        CDN[CloudFront<br/>Global Edge Cache]
        S3[S3 Bucket<br/>Static Web Hosting & Imágenes]
        ECS[Amazon ECS / EC2<br/>Docker Container Runner]
    end
    
    subgraph Third_Party [Servicios Externos]
        DB[(PostgreSQL<br/>Supabase)]
        DockerRegistry[Docker Hub<br/>Image Registry]
    end

    %% Flujo del comensal (Cliente)
    User -->|Escanea QR / mimenu.app/local| DNS
    DNS -->|Resuelve peticion| CDN
    CDN -->|Obtiene estaticos (Caché)| S3
    CDN -->|Petición de datos en vivo| ECS
    
    %% Flujo del dueño (Admin)
    Admin -->|Accede al panel / POST cambios| ECS
    ECS -->|Lee/Escribe Datos| DB
    ECS -->|Sube imágenes (WebP)| S3
    
    %% Flujo de Deployment
    DockerRegistry -->|Pull Image| ECS

5. Pruebas Unitarias, Docker Hub y RamasDocker HubEl backend (Panel de Administración/API) será contenedorizado mediante un Dockerfile. Durante el proceso de integración continua, la imagen será compilada y subida al repositorio público/privado de Docker Hub. El servidor en la nube (AWS EC2 o ECS) descargará la imagen más reciente (docker pull) para su ejecución en producción.Pruebas UnitariasSe configurará Jest para ejecutar pruebas automatizadas en los métodos críticos del sistema:Validación de creación de slugs únicos para cada restaurante (ej. convertir "Taquería El Güero" a taqueria-el-guero).Cálculo de impuestos y totales (si aplica en el futuro).Validación de formato e integridad en la carga de platillos (precios positivos, nombres no vacíos).Estrategia de Ramas (Git)Se utilizará la convención GitHub Flow adaptada:main: Rama protegida. Contiene el código de producción. Despliega automáticamente al entorno en vivo.develop: Rama de integración para pruebas en el entorno de staging.feature/nombre-de-funcionalidad: Ramas efímeras creadas a partir de develop para desarrollar nuevos componentes (ej. feature/modulo-categorias).bugfix/nombre-del-error: Para correcciones de errores urgentes.6. Plan de Trabajo (Backlog para GitHub Project Board)Las siguientes tareas (Issues) conformarán el Backlog inicial en el tablero de GitHub (Kanban) con columnas: Todo, In Progress, Review, Done.Epic 1: Configuración de Base y Repositorio$$ $$ ISSUE-01: Inicializar repositorio web (Next.js) y backend (Node.js).$$ $$ ISSUE-02: Diseñar esquema de base de datos en PostgreSQL.$$ $$ ISSUE-03: Configurar Dockerfile para la API y probar compilación local.Epic 2: Desarrollo del Backend (CRUD)$$ $$ ISSUE-04: Crear endpoints CRUD para entidad Restaurante (Tenant).$$ $$ ISSUE-05: Crear endpoints CRUD para entidad Categoria.$$ $$ ISSUE-06: Crear endpoints CRUD para entidad Platillo.$$ $$ ISSUE-07: Implementar lógica de validación e inyección del TenantID en peticiones.$$ $$ ISSUE-08: Escribir pruebas unitarias (Jest) para controladores de platillos y restaurantes.Epic 3: Desarrollo del Frontend (Aplicación Cliente)$$ $$ ISSUE-09: Maquetar plantilla base de menú digital compatible con móviles.$$ $$ ISSUE-10: Implementar lógica de ruteo dinámico por subdominio/slug (ej. /[slug]/index).$$ $$ ISSUE-11: Conectar frontend con la API para consumo de datos del menú.Epic 4: Infraestructura y Deployment (CI/CD)$$ $$ ISSUE-12: Configurar subida de imagen de Docker a Docker Hub mediante GitHub Actions.$$ $$ ISSUE-13: Crear Bucket en AWS S3 y configurar distribución en CloudFront.$$ $$ ISSUE-14: Desplegar contenedor de backend y conectar a base de datos en producción.