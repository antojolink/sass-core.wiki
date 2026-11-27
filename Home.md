# Plataforma Multi-Tenant de Menús Digitales (SaaS) - AntojoLink

## Descripción del Proyecto
El proyecto consiste en el desarrollo de una plataforma SaaS (Software as a Service) enfocada en la creación y alojamiento de menús digitales mediante códigos QR para negocios gastronómicos pequeños y medianos. El sistema utiliza una arquitectura *Multi-Tenant* y *Headless*: múltiples restaurantes administran su menú desde un panel centralizado, mientras que los comensales visualizan una interfaz de carga ultrarrápida optimizada para dispositivos móviles (Jamstack), sin necesidad de descargar aplicaciones.

Toda la infraestructura se despliega en **AWS (región `us-east-2`, Ohio)**, se crea con **Terraform** y se publica mediante **GitHub Actions** en dos ambientes: **Dev** y **Prod**.

### Equipo

| Integrante | Usuario GitHub | Responsabilidad principal |
|---|---|---|
| Diego Romo Mendoza | `DRomothewriter` | Backend (API Express, base de datos, pruebas, instrumentación APM) |
| Heriberto Vlaminck Salinas | `BeetlejuiceXD` | Frontends (Panel de administración React y Menú público Astro) y sus pipelines |
| Alejandro Fernández Vázquez | `alexfdzv` | Infraestructura (Terraform), pipeline de backend, dominio, monitoreo y documentación |

---

## 1. Componentes y Métodos

1. **Restaurante (Tenant):** identidad del negocio, slug público, configuración visual (color, logo) y datos de contacto.
2. **Usuario (Administrador):** dueño del negocio. La autenticación la gestiona **Amazon Cognito**; en la base de datos solo se guarda su identificador de Cognito (`cognitoSub`) y su relación con el restaurante.
3. **Categoría:** agrupador lógico del menú (Bebidas, Postres, Platos Fuertes).
4. **Producto (Platillo):** nombre, descripción, precio, imagen y disponibilidad.

### Diagrama de Clases

```mermaid
classDiagram
    class Restaurante {
        +UUID id
        +String nombre
        +String slug
        +String temaColor
        +String logoUrl
        +String telefono
        +obtenerMenuPublico(slug)
        +actualizarConfiguracion()
    }

    class Usuario {
        +UUID id
        +String cognitoSub
        +String email
        +String rol
        +UUID restauranteId
        +login() Cognito
        +logout() Cognito
        +recuperarPassword() Cognito
    }

    class Categoria {
        +UUID id
        +UUID restauranteId
        +String nombre
        +Int orden
        +crearCategoria()
        +editarCategoria()
        +eliminarCategoria()
        +listarCategorias()
    }

    class Producto {
        +UUID id
        +UUID categoriaId
        +String nombre
        +String descripcion
        +Decimal precio
        +Boolean disponible
        +String imagenUrl
        +crearProducto()
        +editarProducto()
        +cambiarDisponibilidad()
        +eliminarProducto()
    }

    Usuario "1..*" -- "1" Restaurante : administra
    Restaurante "1" -- "0..*" Categoria : tiene
    Categoria "1" -- "0..*" Producto : contiene
```

### Endpoints de la API (Express)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/health` | No | Estado del servicio (lo usa el pipeline para validar el despliegue) |
| GET | `/public/restaurantes/:slug/menu` | No | Configuración, categorías y productos del restaurante |
| POST | `/restaurantes` | Sí | Crea el restaurante del usuario autenticado (primer inicio de sesión) |
| GET / PUT | `/restaurantes/me` | Sí | Consulta y actualiza la configuración del restaurante |
| GET / POST | `/categorias` | Sí | Lista y crea categorías del tenant |
| PUT / DELETE | `/categorias/:id` | Sí | Edita y elimina una categoría |
| GET / POST | `/productos` | Sí | Lista y crea productos del tenant |
| PUT / DELETE | `/productos/:id` | Sí | Edita y elimina un producto |
| PATCH | `/productos/:id/disponibilidad` | Sí | Marca un producto como disponible o agotado |
| POST | `/uploads/presign` | Sí | Genera una URL prefirmada de S3 para subir una imagen |

Toda ruta con autenticación valida el JWT de Cognito y filtra los datos por el `restauranteId` del usuario (aislamiento Multi-Tenant).

---

## 2. Stack Tecnológico

* **Menú público (comensales):** Astro (sitio estático; los datos se consultan a la API desde el navegador).
* **Panel de administración:** React + Vite.
* **Backend:** Node.js 20 + Express, Knex (migraciones y consultas).
* **Base de datos:** Amazon RDS PostgreSQL 16.
* **Autenticación:** Amazon Cognito (User Pool).
* **Almacenamiento de imágenes:** Amazon S3 servido por CloudFront.
* **Hosting de frontends:** Amazon S3 + CloudFront.
* **Hosting de backend:** Amazon EC2 con Docker Compose (API + Nginx).
* **Registro de imágenes:** Docker Hub.
* **Infraestructura como código:** Terraform.
* **CI/CD:** GitHub Actions con GitHub Environments (aprobación manual para Prod).
* **DNS y certificados:** Cloudflare (dominio registrado en Cloudflare Registrar, proxy y certificado de origen).
* **APM y monitoreo:** AWS X-Ray (trazas y errores), CloudWatch Logs (mensajes) y CloudWatch Metrics (CPU, memoria y requests).
* **Pruebas:** Jest + Supertest (backend, con cobertura); Vitest + React Testing Library (frontends).

### Repositorios (organización `antojolink`)

| Repositorio | Contenido |
|---|---|
| `sass-core` | Backend (API Express), Dockerfile y pipeline de backend. Esta Wiki vive aquí. |
| `admin-web` | Panel de administración (React + Vite) y su pipeline |
| `menu-web` | Menú público (Astro) y su pipeline |
| `infra` | Código de Terraform de toda la infraestructura |

---

## 3. Ambientes

| Recurso | Dev | Prod |
|---|---|---|
| API (EC2) | `http://<IP elástica dev>` (HTTP) | `https://api.<dominio>` (Cloudflare + Origin Certificate) |
| Base de datos | RDS `antojolink-dev` | RDS `antojolink-prod` |
| Panel de administración | Endpoint de sitio web S3 (HTTP) | `https://admin.<dominio>` (CloudFront) |
| Menú público | Endpoint de sitio web S3 (HTTP) | `https://menu.<dominio>/<slug>` (CloudFront) |
| Imágenes | Bucket `antojolink-images-dev` | Bucket `antojolink-images-prod` + CloudFront |
| Cognito | User Pool dev | User Pool prod |
| Despliegue | Automático al hacer merge a `main` | Requiere aprobación manual en GitHub Environment `prod` |

Dev se publica en HTTP para no depender del dominio. Como el frontend y la API de Dev están ambos en HTTP, el navegador no bloquea las llamadas (sin *mixed content*). En Prod todo es HTTPS.

---

## 4. Recursos e Infraestructura

Recursos creados por Terraform **por cada ambiente** (dev y prod):

* VPC con 2 subredes públicas (EC2) y 2 privadas (RDS), sin NAT Gateway.
* Security Groups: EC2 (80/443 de internet), RDS (5432 solo desde el SG de la EC2).
* EC2 `t3.small` (Amazon Linux 2023) con IP elástica, Docker, CloudWatch Agent y X-Ray daemon. Rol IAM con permisos de SSM, CloudWatch, X-Ray y S3 (bucket de imágenes).
* RDS PostgreSQL `db.t4g.micro`, 20 GB, en subredes privadas.
* Buckets S3: `menu-web`, `admin-web` e imágenes. Distribuciones CloudFront para Prod.
* Cognito User Pool y App Client (sin secreto, para la SPA).
* CloudWatch Log Group de la API, metric filter de requests y dashboard.
* Registros DNS en Cloudflare (`api`, `admin`, `menu`) para Prod.

Recursos compartidos: bucket S3 para el estado de Terraform y rol IAM de GitHub Actions (OIDC), que evita guardar llaves de AWS en GitHub.

### Diagrama de Infraestructura

Diagrama con iconos de AWS en Lucid: [AntojoLink - Infraestructura AWS (Dev)](https://lucid.app/lucidchart/5c50f558-07af-49ca-bdbe-04da89f5cf73/view)

<img width="2080" height="1540" alt="diagrama-infraestructura-dev" src="https://github.com/user-attachments/assets/ec01e81f-530b-44dd-adf4-ede6261be5f2" />


Versión en texto (Mermaid):

```mermaid
flowchart TD
    Comensal(["Celular del comensal"])
    Admin(["PC del restaurantero"])

    subgraph CF ["Cloudflare"]
        DNS["DNS + Proxy HTTPS<br>api / admin / menu"]
    end

    subgraph AWS ["AWS us-east-2 (por ambiente)"]
        subgraph Edge ["Distribución"]
            CDN["CloudFront"]
        end
        subgraph Static ["Amazon S3"]
            MenuS3["Bucket menu-web<br>Astro"]
            AdminS3["Bucket admin-web<br>React"]
            ImgS3["Bucket de imágenes"]
        end
        Cognito["Amazon Cognito<br>User Pool"]
        subgraph VPC ["VPC"]
            subgraph Pub ["Subred pública"]
                EC2["EC2 + Docker Compose<br>Nginx + API Express<br>X-Ray daemon + CloudWatch Agent"]
            end
            subgraph Priv ["Subred privada"]
                RDS[("RDS PostgreSQL")]
            end
        end
        CW["CloudWatch<br>Logs, Métricas, Dashboard"]
        XRay["AWS X-Ray<br>Trazas y errores"]
    end

    Comensal -->|Escanea QR| DNS
    Admin --> DNS
    DNS --> CDN
    DNS -->|api| EC2
    CDN --> MenuS3
    CDN --> AdminS3
    CDN --> ImgS3
    Admin -->|Login| Cognito
    EC2 -->|Valida JWT| Cognito
    EC2 --> RDS
    EC2 -->|URL prefirmada| ImgS3
    EC2 --> CW
    EC2 --> XRay
```

---

## 5. Diagrama de Deployment

```mermaid
flowchart TD
    Dev(["Desarrollador"])

    subgraph Git ["GitHub (GitHub Flow)"]
        Feature["Rama feature/*"]
        PR["Pull Request<br>revisión de 1 compañero"]
        Main["Rama main (protegida)"]
    end

    subgraph CI ["GitHub Actions - CI"]
        Test["Pruebas unitarias + cobertura"]
        Build["Build"]
        Docker["Imagen Docker<br>tags: sha y latest"]
    end

    Hub["Docker Hub<br>antojolink/sass-core"]

    subgraph CDDev ["Ambiente Dev (automático)"]
        DeployDev["Backend: SSM ejecuta docker compose pull/up<br>Frontend: s3 sync"]
        SmokeDev["Prueba /health"]
    end

    Approve{"Aprobación manual<br>Environment prod"}

    subgraph CDProd ["Ambiente Prod"]
        DeployProd["Backend: SSM ejecuta docker compose pull/up<br>Frontend: s3 sync + invalidación CloudFront"]
    end

    Dev --> Feature --> PR
    PR -->|Ejecuta pruebas| Test
    PR -->|Merge| Main
    Main --> Test --> Build --> Docker --> Hub
    Hub --> DeployDev --> SmokeDev --> Approve
    Approve -->|Aprobado| DeployProd
```

### Diagrama de Secuencia (uso del sistema)

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador / Dueño
    participant Panel as Panel (React)
    participant Cognito as Amazon Cognito
    participant API as API (Express en EC2)
    participant DB as RDS PostgreSQL
    participant S3 as Bucket de imágenes
    participant Menu as Menú público (Astro)
    actor Comensal

    Note over Admin, S3: Fase 1: Configuración del tenant
    Admin->>Panel: Inicia sesión
    Panel->>Cognito: Usuario y contraseña
    Cognito-->>Panel: Token JWT
    Admin->>Panel: Registra "Tacos Pepe", elige color y logo
    Panel->>API: POST /restaurantes (JWT)
    API->>DB: Crea restaurante (slug tacos-pepe)
    Panel->>API: POST /uploads/presign
    API-->>Panel: URL prefirmada
    Panel->>S3: Sube la foto directamente
    Admin->>Panel: Registra categorías, platillos y precios
    Panel->>API: POST /categorias y /productos
    API->>DB: Guarda el menú

    Note over Menu, Comensal: Fase 2: Consumo por el comensal (sin nuevo deploy)
    Comensal->>Menu: Escanea QR (menu.dominio/tacos-pepe)
    Menu->>API: GET /public/restaurantes/tacos-pepe/menu
    API->>DB: Consulta por slug
    API-->>Menu: JSON (colores, categorías, productos)
    Menu->>S3: Descarga imágenes (CloudFront)
    Menu-->>Comensal: Muestra el menú
```

---

## 6. Pipelines (GitHub Actions)

### Backend (`sass-core`)
1. **En cada Pull Request:** instala dependencias, ejecuta lint y `jest --coverage` (umbral mínimo de 70 %). El reporte de cobertura se publica como artefacto y en el resumen del job.
2. **En merge a `main`:**
   * `build`: pruebas + construcción de la imagen y push a Docker Hub (`antojolink/sass-core:<sha>` y `latest`).
   * `deploy-dev` (Environment `dev`): AWS SSM ejecuta en la EC2 de Dev `docker compose pull && docker compose up -d` y luego se valida `GET /health`.
   * `deploy-prod` (Environment `prod`, requiere aprobación): mismo proceso en la EC2 de Prod.

### Frontends (`admin-web` y `menu-web`)
1. **En cada Pull Request:** instala dependencias, ejecuta pruebas (Vitest) y build.
2. **En merge a `main`:**
   * `deploy-dev`: build con las variables de Dev y `aws s3 sync` al bucket de Dev.
   * `deploy-prod` (requiere aprobación): build con las variables de Prod, `aws s3 sync` e invalidación de CloudFront.

### Conexiones (Service connections)
* **Docker Hub:** secrets `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` (Access Token) en la organización.
* **AWS:** GitHub OIDC con el rol `antojolink-github-actions` (variable `AWS_ROLE_ARN`). No se guardan llaves de acceso.
* **Variables por Environment:** `API_URL`, `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `S3_BUCKET`, `CLOUDFRONT_ID`, `EC2_INSTANCE_ID`.

---

## 7. Pruebas Unitarias

**Backend (Jest + Supertest):**
* El precio se guarda y devuelve con dos decimales.
* Las rutas administrativas responden 401 sin token válido.
* Un restaurante no puede leer ni modificar categorías o productos de otro (aislamiento Multi-Tenant).
* `cambiarDisponibilidad` actualiza el producto sin borrarlo.
* El menú público solo regresa datos del slug solicitado.

**Frontends (Vitest + React Testing Library):**
* Un producto con `disponible = false` muestra la etiqueta "Agotado".
* El precio se muestra con formato de moneda.
* Las rutas del panel redirigen al login cuando no hay sesión.

---

## 8. Docker Hub

La API está dockerizada.
* El `Dockerfile` usa una construcción en dos etapas sobre `node:20-alpine`, instala solo dependencias de producción y expone el puerto 3000.
* En la EC2, `docker-compose.yml` levanta la API, Nginx (proxy inverso; en Prod con el Cloudflare Origin Certificate) y el X-Ray daemon.
* Cada merge a `main` publica `antojolink/sass-core:<sha>` y `latest`. Las versiones estables se etiquetan como `vX.Y.Z`.

---

## 9. Estrategia de Ramas

Se utiliza **GitHub Flow** en los cuatro repositorios:

1. **`main`:** rama protegida. Siempre estable y desplegable. No se permiten commits directos.
2. **`feature/<issue>-<descripcion>`:** todo desarrollo nuevo sale de `main` (ej. `feature/3-crud-categorias`).
3. **`fix/<issue>-<descripcion>`:** correcciones.
4. **Pull Request a `main`:** requiere 1 aprobación de otro integrante y que pasen las pruebas. El PR referencia su issue (`Closes antojolink/sass-core#3`).
5. Tras el merge se despliega a Dev automáticamente; Prod requiere aprobación en el Environment `prod`.

---

## 10. Monitoreo (APM y Métricas)

* **Trazas y errores (APM):** el backend usa el SDK de AWS X-Ray para Express. Cada request genera una traza con sus llamadas a PostgreSQL y S3. Los errores aparecen marcados en el mapa de servicios. El endpoint `GET /debug/error` (solo Dev) genera un error controlado para la demostración.
* **Mensajes:** la API escribe logs en JSON (pino) que Docker envía a CloudWatch Logs (`/antojolink/<ambiente>/api`).
* **Métricas:** dashboard de CloudWatch `antojolink-<ambiente>` con:
  * CPU de la EC2 (`CPUUtilization`).
  * Memoria de la EC2 (`mem_used_percent`, CloudWatch Agent).
  * Requests por minuto (metric filter sobre los logs de la API).
  * Conexiones y CPU de RDS.

---

## 11. Infraestructura como Código (repo `infra`)

```
infra/
  bootstrap/          bucket de estado y rol OIDC de GitHub (se aplica una vez)
  modules/
    network/          VPC, subredes y security groups
    backend/          EC2, IP elástica, rol IAM, user data
    database/         RDS PostgreSQL
    frontend/         buckets S3 y CloudFront
    auth/             Cognito User Pool y App Client
    monitoring/       log group, metric filter y dashboard
    dns/              registros de Cloudflare
  envs/
    dev/              main.tf, terraform.tfvars
    prod/             main.tf, terraform.tfvars
```

El estado se guarda en S3 con bloqueo nativo (`use_lockfile`). Los secretos (contraseña de RDS, token de Cloudflare) se pasan como variables sensibles y no se suben al repositorio.

---

## 12. Plan de Trabajo (GitHub Project)

El backlog vive en los Issues de `sass-core` y se gestiona en el tablero de GitHub Projects de la organización. Cada issue tiene responsable, etiqueta de área y día objetivo.

| Día | Diego (Backend) | Heriberto (Frontends) | Alejandro (Infra y CI/CD) |
|---|---|---|---|
| Sáb 21 | #1 Repo backend, #2 Modelo y migraciones, #3 CRUD Categorías, #4 CRUD Productos | Repos frontend, #6 Panel (inicio), #8 Menú público | Terraform base, red, EC2, RDS, Cognito y S3/CloudFront |
| Dom 22 | #5 Auth Cognito, #7 Fotos, #11 Pruebas, APM en código | #6 Panel (fin), #9 QR, pruebas y pipelines de frontend | #10 Pipeline backend, monitoreo, #12 Prod y dominio |
| Lun 23 | Ensayo de demo | Ensayo de demo | Ensayo de demo |
