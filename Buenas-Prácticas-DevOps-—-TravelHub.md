# Buenas Prácticas DevOps — TravelHub

Este documento describe cómo el proyecto TravelHub aplica las prácticas y principios DevOps en su ciclo de vida de desarrollo, integración y despliegue.

---

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Infraestructura como Código (IaC)](#2-infraestructura-como-código-iac)
3. [Integración Continua (CI)](#3-integración-continua-ci)
4. [Despliegue Continuo (CD)](#4-despliegue-continuo-cd)
5. [Gestión de Secretos y Configuración](#5-gestión-de-secretos-y-configuración)
6. [Contenedores e Imágenes Docker](#6-contenedores-e-imágenes-docker)
7. [Seguridad](#7-seguridad)
8. [Observabilidad y Monitoreo](#8-observabilidad-y-monitoreo)
9. [Gestión de Datos](#9-gestión-de-datos)
10. [Resumen de Prácticas Aplicadas](#10-resumen-de-prácticas-aplicadas)

---

## 1. Visión General

La aplicación esta siguiendo Infrastrcuture as Code en todos sus aspectos como buena práctica de Devops

```
GitHub (fuente de verdad)
  ├── Código fuente (services/)
  ├── Infraestructura (terraform/)
  ├── Pipelines CI/CD (.github/workflows/)
  └── Scripts de datos (db/seeds/)
```

El ciclo de vida completo — desde un `git push` hasta un microservicio corriendo en producción — está automatizado y auditado.

---

## 2. Infraestructura como Código (IaC)

### 2.1 Terraform: Stacks y Módulos

Toda la infraestructura está definida con **Terraform**, organizada en dos capas:

**Módulos reutilizables** (`terraform/modules/`): componentes genéricos sin dependencias de entorno.

| Módulo | Responsabilidad |
|---|---|
| `vpc` | Red virtual, subnets públicas y privadas |
| `ecs` | Cluster ECS con instancias EC2 y capacity provider |
| `ecs_service` | Servicio ECS: task definition, ALB, autoscaling, health check |
| `rds` | Base de datos PostgreSQL en RDS compartido |
| `ecr` | Repositorio de imágenes Docker |
| `api_gateway` | HTTP API Gateway con autorizador JWT |
| `cognito` | User Pool, App Client y grupos de usuarios |
| `iam` | Roles y políticas para ECS tasks y EC2 |
| `monitoring` | Instancia EC2 con Grafana y Prometheus |
| `web_app` | Instancia EC2 con Docker para el SPA |

**Stacks composables** (`terraform/stacks/`): combinan módulos para cada capa de la arquitectura.

| Stack | Propósito | Dependencias |
|---|---|---|
| `ecs_cluster` | Cluster base ECS/EC2 | VPC |
| `container_registry` | Repositorios ECR por servicio | — |
| `database` | Instancia RDS compartida | VPC, ECS Cluster |
| `cognito` | Autenticación de usuarios | — |
| `ecs_api` | Servicios backend en ECS | Cluster, ECR, RDS, Cognito |
| `api_gateway` | Enrutamiento externo + JWT | ECS API, Cognito |
| `monitoring` | Observabilidad (Grafana/Prometheus) | ECS Cluster |
| `web_app` | SPA Angular en EC2 | API Gateway |

### 2.2 Parametrización por Entorno

Cada stack tiene su propia carpeta de configuración por entorno en `terraform/environments/<env>/<stack>/`:

```
terraform/environments/develop/
  ├── ecs_api/
  │   ├── terraform.tfvars   ← configuración del entorno (tamaños, conteos, secrets)
  │   └── backend.tfvars     ← estado remoto en S3
  ├── api_gateway/
  ├── web_app/
  └── ...
```

Esto permite agregar un nuevo entorno (`staging`, `production`) creando una carpeta adicional sin modificar el código de los módulos.

### 2.3 Comandos de Terraform (vía Makefile)

El `Makefile` del repositorio expone comandos estandarizados:

```bash
make tf-init  STACK=ecs_api ENV=develop
make tf-plan  STACK=ecs_api ENV=develop
make tf-apply STACK=ecs_api ENV=develop
make tf-all   STACK=ecs_api ENV=develop   # init + validate + plan + apply
```

---

## 3. Integración Continua (CI)

### 3.1 Flujo de Validación de Pull Requests (`pr_validation.yml`)

Toda PR dirigida a `main` desencadena automáticamente el pipeline de validación. **No se puede hacer merge sin que este pipeline pase.**

```
test (auth · booking · poc-properties — en paralelo)
test_frontend (travelhub)
  │
  ├── build_and_push   (imágenes backend — en paralelo)
  └── build_web_image  (imagen SPA)
        │
        └── terraform_plan  (todos los stacks — en paralelo, fail-fast: false)
```

### 3.2 Pruebas Automatizadas Multllenguaje

El proyecto tiene microservicios en cuatro tecnologías. Cada una tiene su propia acción compuesta en `.github/actions/`:

#### Python — `test-python/action.yml`

Utiliza **uv** como gestor de paquetes y **pytest** como framework de pruebas.

```bash
make unittest-uv DIR=<context-path>
# Ejecuta: uv sync --group dev && uv run pytest tests/ -v --cov --cov-fail-under=80
```

#### Java — `test-java/action.yml`

Utiliza **Maven Wrapper** (`./mvnw`) y **JaCoCo** para cobertura.

```bash
./mvnw clean test
# JaCoCo check está atado a la fase `test`, no se requiere `verify` por separado
```

> El check de JaCoCo está configurado en `pom.xml` con `<phase>test</phase>`, de modo que `mvn clean test` ejecuta las pruebas **y** valida la cobertura en un solo comando.

#### Angular — `test-angular/action.yml`

Utiliza **Karma + Jasmine** con Chrome en modo headless.

```bash
npm ci
npx ng test --watch=false --browsers=ChromeHeadless --no-progress
```

> Los flags `--watch=false` y `--browsers=ChromeHeadless` sobrescriben la configuración local de `karma.conf.js` (que usa Chrome con UI), sin necesidad de modificar el archivo de configuración.

#### .NET — sin acción separada

Los servicios .NET (`PricingEngine`, `PricingOrchestator`) usan Dockerfiles multi-stage que compilan y prueban dentro del build de imagen. No requieren un paso de pre-build en el runner.

### 3.3 Umbrales de Cobertura de Código

La cobertura **no es opcional**: si no se alcanza el mínimo, el pipeline falla y el PR no puede mergearse.

| Servicio | Lenguaje | Framework | Umbral |
|---|---|---|---|
| `auth`, `booking`, `pms` | Python | pytest + coverage | 80% líneas |
| `poc_properties` | Java | JaCoCo | 80% líneas |
| `travelhub` | Angular | Karma / karma-coverage | 85% sentencias, ramas, funciones y líneas |

### 3.4 Construcción y Validación de Imágenes Docker

Además de las pruebas, el pipeline de PR construye y sube las imágenes a **Amazon ECR** con dos etiquetas:

- `<commit-sha>` — etiqueta inmutable por commit para trazabilidad completa
- `latest` — necesaria para que `terraform plan` pueda resolver el digest de la imagen ECR en tiempo de planificación

```yaml
# build_image/action.yml — fragmento clave
IMAGE_URI=$REGISTRY/$REPOSITORY:$IMAGE_TAG
LATEST_URI=$REGISTRY/$REPOSITORY:latest
docker build -t $IMAGE_URI -t $LATEST_URI .
docker push $IMAGE_URI
docker push $LATEST_URI
```

> Sin el tag `latest`, el `data "aws_ecr_image"` de Terraform falla durante el `terraform plan` de `ecs_api` porque intenta resolver el digest de la imagen en tiempo de planificación.

### 3.5 Terraform Plan como Gate de Calidad

El `terraform plan` se ejecuta sobre **todos los stacks** en cada PR, con `fail-fast: false` para que un stack fallido no cancele los demás:

```yaml
strategy:
  fail-fast: false
  matrix:
    stack:
      - container_registry
      - database
      - cognito
      - ecs_api
      - api_gateway
      - web_app
```

Esto garantiza que ningún cambio de código o infraestructura rompa silenciosamente la capacidad de desplegar.

### 3.6 Flujo de trabajo Gitflow

Elegimos Github flow como la estrategia de versionamiento porque nos facilita el estar desplegando continuamente cada incremento de código de los diferentes componentes de la solución. Ademas, al centralizar todos los cambios en main y crear features branches a partir de este, logramos simplificar nuestro flujo de trabajo al no requerir tantos branches intermedios y así agilizar los desarrollos.

La rama principal en este caso sería **main** y de aquí creamos los feature branches para agregar nuevas funcionalidades.

<img width="700" height="394" alt="image" src="https://github.com/user-attachments/assets/4c7dd1ba-c241-4188-b6cb-a7ff0c7c5973" />


---

## 4. Despliegue Continuo (CD)

### 4.1 Pipeline Completo (`deploy_apps.yml`)

Despliegue manual activado desde la interfaz de GitHub Actions. Ejecuta el ciclo completo respetando el orden de dependencias entre stacks:

```
test (pms · auth)
  ├── deploy_ecs_cluster ──────────────────────────┐
  ├── deploy_container_registry → build_and_push ──┤
  ├── deploy_cognito ──────────────────────────────┼── deploy_ecs_api → deploy_api_gateway
  ├── deploy_database ─────────────────────────────┘                 → deploy_web_app
  └── deploy_monitoring
```

Los stacks independientes (`ecs_cluster`, `container_registry`, `cognito`, `database`, `monitoring`) se despliegan **en paralelo** para minimizar el tiempo total de despliegue.

### 4.2 Despliegue por Stack Individual (`deploy_stack.yml`)

Para iteraciones rápidas sin ejecutar el pipeline completo. Selección vía dropdown en GitHub Actions:

```
stack = ecs_api
  build_backend_images (6 servicios en paralelo) → terraform apply ecs_api

stack = web_app
  test_web_app → build_web_image → redeploy EC2 vía SSM → terraform apply web_app

stack = cualquier otro
  terraform apply <stack>   (sin build de imágenes)
```

El job `deploy_stack` usa la condición:

```yaml
if: ${{ always() && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
```

El `always()` es necesario para que el job se ejecute incluso cuando los jobs anteriores fueron **omitidos** (skipped) por no corresponder al stack seleccionado. Sin él, GitHub Actions omite el job dependiente automáticamente.

### 4.3 Estrategia de Despliegue en ECS

Los servicios ECS están configurados con:

```hcl
deployment_minimum_healthy_percent = 0
deployment_maximum_percent         = 100
```

En un cluster de desarrollo con `desired_count = 1` por servicio, esta configuración permite que ECS **detenga la tarea anterior antes de iniciar la nueva**, evitando el bloqueo por falta de capacidad (el comportamiento por defecto `min=100%, max=200%` requeriría correr dos tareas simultáneamente, lo que agota los recursos del cluster).

Adicionalmente, se activa el **deployment circuit breaker**:

```hcl
deployment_circuit_breaker {
  enable   = true
  rollback = true
}
```

Si el nuevo task definition falla los health checks, ECS hace rollback automático a la revisión anterior sin intervención manual.

### 4.4 Redespliegue del Frontend sin SSH (`deploy_stack.yml`)

El frontend (SPA Angular) corre en una instancia EC2 con Docker. Para actualizar el contenedor sin acceso SSH, el workflow usa **AWS SSM Run Command**:

```
GitHub Actions
  └── aws ssm send-command → EC2 (SSM Agent)
        ├── docker pull web_travelhub:latest
        ├── docker stop travelhub
        ├── docker rm travelhub
        └── docker run -d --restart always -p 80:80 travelhub:latest
```

Beneficios:
- No se necesita puerto 22 abierto ni claves SSH almacenadas en GitHub
- El comando es auditado en AWS CloudTrail
- El workflow espera confirmación de éxito y muestra el output en el log de GitHub

---

## 5. Gestión de Secretos y Configuración

### 5.1 AWS SSM Parameter Store

Todos los secretos de aplicación (credenciales de base de datos, URLs de servicios, configuración de Cognito) se almacenan en **AWS SSM Parameter Store** y se inyectan como variables de entorno en los tasks de ECS:

```
/final-project-miso/
  ├── rds/host
  ├── rds/password
  ├── cognito/user_pool_id
  ├── cognito/app_client_id
  ├── poc-properties/service_url
  ├── poc-properties/db_name
  ├── pricing-engine/db_password
  └── api-gateway/url
```

Los parámetros sensibles (`SecureString`) se recuperan con `--with-decryption` y se enmascaran en los logs de GitHub Actions con `echo "::add-mask::$VALUE"` para evitar exposición accidental.

### 5.2 GitHub Secrets

Las credenciales de AWS para los workflows se almacenan como **GitHub Secrets** del repositorio:

| Secret | Uso |
|---|---|
| `AWS_ACCESS_KEY_ID` | Autenticación con AWS |
| `AWS_SECRET_ACCESS_KEY` | Autenticación con AWS |
| `AWS_SESSION_TOKEN` | Para credenciales temporales (STS) |

Estos secretos son inyectados únicamente en los jobs que los necesitan, y nunca se imprimen en los logs.

### 5.3 Parametrización de Entornos

La configuración específica de cada entorno reside en `terraform/environments/<env>/`, lo que permite que el mismo código de Terraform aplique configuraciones distintas (tamaños de instancia, conteos de tasks, políticas de autoscaling) según el entorno sin modificar los módulos.

---

## 6. Contenedores e Imágenes Docker

### 6.1 Estrategia de Build por Lenguaje

| Lenguaje | Pre-build en CI | Estrategia de Dockerfile |
|---|---|---|
| Python | ninguno | Single-stage con uv/pip |
| Java | `./mvnw clean install -DskipTests` | Multi-stage: JAR pre-construido → extracción de capas Spring Boot |
| .NET | ninguno | Multi-stage: `dotnet restore → build → publish` dentro de Docker |
| Angular | ninguno | Multi-stage: `npm ci → ng build → nginx` |

El Dockerfile de Java requiere que el JAR esté construido **antes** de invocar `docker build`, ya que el `COPY target/*.jar` espera el artefacto en el sistema de archivos del runner. Por eso el step de Maven se ejecuta en el job directamente (no dentro de la acción `build_image`).

### 6.2 Doble Etiquetado de Imágenes

Cada imagen se sube con dos etiquetas en el mismo `docker build`:

```bash
docker build -t $REGISTRY/$REPO:$SHA -t $REGISTRY/$REPO:latest .
docker push $REGISTRY/$REPO:$SHA
docker push $REGISTRY/$REPO:latest
```

- **`<sha>`**: garantiza trazabilidad — cada imagen apunta a un commit exacto
- **`latest`**: permite que `terraform plan` resuelva el digest de la imagen sin necesidad de conocer el SHA del commit actual

### 6.3 Imágenes Referenciadas por Digest en ECS

Aunque `terraform plan` resuelve la imagen por tag (`latest`), la **task definition de ECS** almacena la imagen por su **digest SHA256**:

```hcl
image = "${var.ec2_image_uri}@${data.aws_ecr_image.service.image_digest}"
```

Esto garantiza que ECS siempre corra exactamente la imagen que fue planificada, independientemente de que el tag `latest` haya sido sobreescrito por otro push posterior.

---

## 7. Seguridad

### 7.1 Autenticación y Autorización con Cognito

```
Cliente → API Gateway (JWT Authorizer) → Microservicio
                    ↓
           Valida token con Cognito
           Inyecta X-User-Id y X-User-Email como headers
```

- El API Gateway valida el JWT en cada request antes de enrutarlo
- Los backends nunca reciben requests sin autenticar (excepto rutas públicas explícitas)
- Los grupos de Cognito (`travelers`, `hotel-admins`) controlan el nivel de acceso

### 7.2 IAM con Mínimo Privilegio

Cada componente tiene su propio rol IAM con únicamente los permisos que necesita:

- **ECS Task Role**: acceso a SSM para leer secretos específicos de su servicio
- **EC2 Web App Role**: acceso a ECR (pull), SSM (lectura de URL de API Gateway) y `AmazonSSMManagedInstanceCore` (para SSM Run Command)
- **GitHub Actions**: credenciales de IAM User con permisos para ECR, ECS, SSM y Terraform S3/DynamoDB

### 7.3 Acceso Remoto sin SSH

La instancia EC2 del frontend no requiere puerto 22 abierto ni claves SSH. El acceso remoto para redeployments se realiza exclusivamente vía **AWS SSM Run Command**, que:

- Funciona por HTTPS saliente desde el agente SSM en la instancia
- Deja trazas de auditoría en AWS CloudTrail
- No expone ningún puerto adicional en el Security Group

---

## 8. Observabilidad y Monitoreo

El stack `monitoring` despliega una instancia EC2 dedicada con:

- **Prometheus**: recolección de métricas desde los servicios ECS
- **Grafana**: dashboards de visualización

Los microservicios Java (`poc_properties`) exponen métricas en formato Prometheus vía Spring Boot Actuator. Los logs de todos los servicios se envían a **Amazon CloudWatch Logs** mediante el log driver `awslogs` configurado en cada task definition:

```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/final-project-miso",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "ecs",
    "awslogs-create-group": "true"
  }
}
```

---

## 9. Gestión de Datos

### 9.1 Scripts de Seed Organizados por Servicio

Los scripts SQL de inicialización de datos están organizados bajo `db/seeds/` siguiendo la misma convención de nombres que los servicios ECS y los parámetros SSM:

```
db/seeds/
  ├── pricing-engine/
  │   └── 001_seed_pricing_data.sql
  └── poc-properties/
      └── 001_seed_properties_data.sql
```

El prefijo numérico (`001_`) define el orden de ejecución cuando un servicio requiere múltiples scripts.

### 9.2 Workflow de Seed (`seed_database.yml`)

El workflow recupera las credenciales de la base de datos directamente desde SSM en tiempo de ejecución — nunca están hardcodeadas en el repositorio:

```bash
DB_HOST=$(aws ssm get-parameter --name "/$PROJECT/$SERVICE/db_host" ...)
DB_NAME=$(aws ssm get-parameter --name "/$PROJECT/$SERVICE/db_name" ...)
psql -h "$DB_HOST" -d "$DB_NAME" -f "$SQL_FILE"
```

---

## 10. Resumen de Prácticas Aplicadas

| Práctica DevOps | Implementación en TravelHub |
|---|---|
| **Infrastructure as Code** | Terraform con módulos reutilizables y stacks composables |
| **Everything as Code** | Workflows, configuración y scripts en el repositorio |
| **CI con quality gates** | PR validation con pruebas, cobertura y terraform plan obligatorios |
| **Pruebas automatizadas** | Python (pytest), Java (JaCoCo), Angular (Karma/Jasmine) |
| **Cobertura mínima obligatoria** | 80% Java/Python · 85% Angular — pipeline falla si no se cumple |
| **Builds reproducibles** | Maven Wrapper (`./mvnw`), `npm ci`, Docker multi-stage |
| **Imágenes inmutables** | ECS referencia imágenes por digest SHA256, no por tag |
| **Doble etiquetado** | `<sha>` para trazabilidad + `latest` para terraform plan |
| **Gestión de secretos** | AWS SSM Parameter Store — nunca hardcodeado en código |
| **Despliegue sin SSH** | SSM Run Command para redespliegue del frontend en EC2 |
| **Rolling updates seguros** | Circuit breaker con rollback automático en ECS |
| **Despliegue granular** | `deploy_stack.yml` permite desplegar un solo stack sin el pipeline completo |
| **Multi-entorno** | Variables de entorno en `terraform/environments/<env>/` |
| **Observabilidad** | CloudWatch Logs + Prometheus + Grafana |
| **Seguridad por capas** | Cognito JWT + IAM mínimo privilegio + Security Groups + No SSH |