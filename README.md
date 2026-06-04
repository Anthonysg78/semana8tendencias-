# Práctica Semana 8 — Automatización del Despliegue de un Backend con Docker y Docker Compose

---

## 1. Título

**Automatización del despliegue de una aplicación backend con Docker, Docker Compose, PostgreSQL y pgAdmin mediante Multi-Stage Builds**

---

## 2. Tiempo de Duración

**90 minutos** aproximadamente, distribuidos de la siguiente manera:

| Actividad | Tiempo estimado |
|---|---|
| Clonación del repositorio y revisión del código fuente | 10 min |
| Creación y configuración del archivo `.env` | 5 min |
| Diseño del `docker-compose.yml` (PostgreSQL, pgAdmin, Backend) | 20 min |
| Investigación e implementación del Dockerfile multi-stage | 20 min |
| Construcción de imágenes y levantamiento de contenedores | 15 min |
| Verificación de conectividad entre servicios | 10 min |
| Documentación del informe | 10 min |

---

## 3. Fundamentos

### 3.1. Docker y la Contenerización

Docker es una plataforma de código abierto que permite empaquetar aplicaciones junto con todas sus dependencias en unidades estandarizadas llamadas **contenedores**. A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el kernel del sistema operativo anfitrión, lo que los hace significativamente más ligeros, rápidos de iniciar y eficientes en el consumo de recursos. Cada contenedor opera de manera aislada, garantizando que la aplicación se comporte de forma idéntica independientemente del entorno donde se ejecute, ya sea en el equipo de un desarrollador, en un servidor de staging o en producción (Docker Inc., 2024).

![Arquitectura de Docker vs Máquinas Virtuales](https://docs.docker.com/get-started/images/docker-architecture.webp)
*Figura 3-1. Arquitectura de Docker: los contenedores comparten el kernel del host OS.*

### 3.2. Docker Compose

**Docker Compose** es una herramienta complementaria a Docker que permite definir y ejecutar aplicaciones compuestas por múltiples contenedores. A través de un archivo declarativo en formato YAML (`docker-compose.yml`), se especifican todos los servicios, redes y volúmenes necesarios. Con un solo comando (`docker compose up`), se levanta todo el ecosistema de manera orquestada, respetando las dependencias entre servicios. Esto resulta indispensable en arquitecturas donde el backend, la base de datos y los servicios auxiliares deben comunicarse entre sí de forma confiable (Docker Inc., 2024).

### 3.3. PostgreSQL

PostgreSQL es un sistema de gestión de bases de datos relacional de código abierto, reconocido por su robustez, extensibilidad y cumplimiento con los estándares SQL. En el contexto de esta práctica, PostgreSQL actúa como la capa de persistencia de datos para la aplicación backend, almacenando la información de los usuarios gestionados por el microservicio de seguridad. Su imagen oficial en Docker Hub (`postgres:15-alpine`) permite desplegarlo rápidamente dentro de un contenedor con configuración mínima (The PostgreSQL Global Development Group, 2024).

### 3.4. pgAdmin

**pgAdmin** es la herramienta de administración gráfica más popular para PostgreSQL. Proporciona una interfaz web completa que permite explorar bases de datos, ejecutar consultas SQL, gestionar usuarios y permisos, y monitorizar el rendimiento del servidor. En esta práctica se utiliza la imagen `dpage/pgadmin4`, que se despliega como un contenedor independiente conectado a la misma red que PostgreSQL (pgAdmin Development Team, 2024).

### 3.5. Multi-Stage Builds en Docker

Los **multi-stage builds** son una técnica avanzada de Docker que permite utilizar múltiples instrucciones `FROM` en un solo Dockerfile. Cada instrucción `FROM` inicia una nueva etapa de construcción. El beneficio principal es que los artefactos de compilación (como herramientas de build, código fuente intermedio y dependencias de desarrollo) se descartan en la imagen final, reduciendo drásticamente su tamaño y superficie de ataque. Solo los archivos estrictamente necesarios para la ejecución son copiados a la etapa final mediante la instrucción `COPY --from=<etapa>` (Stokel-Walker, 2023).

![Diagrama de Multi-Stage Build](https://docs.docker.com/build/guide/images/multi-stage.png)
*Figura 3-2. Flujo de un Multi-Stage Build: la etapa final solo contiene el artefacto compilado.*

---

## 4. Conocimientos Previos

Para realizar esta práctica, el estudiante necesita tener claros los siguientes temas:

- **Comandos básicos de terminal** (PowerShell / Bash): navegación de directorios, ejecución de scripts.
- **Fundamentos de Docker**: concepto de imagen, contenedor, volumen y red.
- **Sintaxis YAML**: estructura de archivos de configuración usados por Docker Compose.
- **Conceptos de bases de datos relacionales**: tablas, usuarios, conexiones TCP.
- **Manejo básico de Git**: clonar repositorios (`git clone`).
- **Fundamentos de Spring Boot / Kotlin**: estructura de un proyecto backend con controladores, servicios y repositorios.
- **Manejo de navegador web**: para acceder a pgAdmin y verificar endpoints REST.

---

## 5. Objetivos a Alcanzar

- Implementar contenedores para PostgreSQL y pgAdmin utilizando Docker Compose con volúmenes y redes correctamente configurados.
- Construir la imagen de la aplicación backend mediante un Dockerfile optimizado con multi-stage builds.
- Levantar el contenedor de la aplicación backend y verificar su conexión correcta a la base de datos PostgreSQL.
- Investigar y aplicar la técnica de multi-stage builds para reducir el tamaño de la imagen final.
- Centralizar las variables de entorno sensibles en un archivo `.env`.
- Verificar que pgAdmin pueda conectarse exitosamente a PostgreSQL dentro de la red de Docker.

---

## 6. Equipo Necesario

| Recurso | Detalle |
|---|---|
| **Sistema Operativo** | Windows 10/11 (también compatible con Linux/Mac) |
| **Docker Desktop** | v4.x o superior con Docker Engine v24+ |
| **Docker Compose** | v2.x (incluido en Docker Desktop) |
| **Git** | v2.x para clonar el repositorio |
| **Editor de código** | Visual Studio Code o cualquier IDE compatible |
| **Navegador web** | Chrome, Firefox o Edge para acceder a pgAdmin y el API |
| **Conexión a Internet** | Para descargar imágenes de Docker Hub |

---

## 7. Material de Apoyo

- Documentación oficial de Docker: [https://docs.docker.com/](https://docs.docker.com/)
- Documentación de Docker Compose: [https://docs.docker.com/compose/](https://docs.docker.com/compose/)
- Guía de Multi-Stage Builds: [https://docs.docker.com/build/building/multi-stage/](https://docs.docker.com/build/building/multi-stage/)
- Documentación de PostgreSQL: [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
- Documentación de pgAdmin: [https://www.pgadmin.org/docs/](https://www.pgadmin.org/docs/)
- Repositorio base del proyecto: [https://github.com/maguaman2/tendencias-mar22-security.git](https://github.com/maguaman2/tendencias-mar22-security.git)
- Guía de la asignatura — Semana 8

---

## 8. Procedimiento

### Paso 1: Clonar el repositorio base

Se clonó el proyecto desde GitHub para obtener el código fuente de la aplicación backend en Kotlin/Spring Boot. Para ello, se abrió la terminal y se ejecutaron los siguientes comandos:

```bash
git clone https://github.com/maguaman2/tendencias-mar22-security.git
cd tendencias-mar22-security
```

![alt text](image-6.png)
---

### Paso 2: Crear el archivo de variables de entorno (`.env`)

A continuación, se creó un archivo `.env` en la raíz del proyecto para centralizar toda la configuración sensible (credenciales, puertos) y evitar hardcodear valores en el `docker-compose.yml`. El contenido del archivo fue el siguiente:

```env
# Configuración de la Base de Datos PostgreSQL
DB_USER=admin
DB_PASSWORD=supersecretpassword
DB_NAME=tendencias_db
DB_PORT=5432

# Configuración de pgAdmin (Panel Web)
PGADMIN_EMAIL=admin@correo.com
PGADMIN_PASSWORD=adminpassword
PGADMIN_PORT=8085

# Puerto del Backend
APP_PORT=8081
```

![alt text](image.png)

### Paso 3: Crear el `docker-compose.yml`

Se definió el archivo de orquestación con los tres servicios principales, sus volúmenes y la red compartida. Este archivo permitió describir toda la infraestructura de forma declarativa:

```yaml
services:
  # 1. Base de Datos PostgreSQL
  postgres_db:
    image: postgres:15-alpine
    container_name: postgres_backend_container
    restart: always
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    ports:
      - "${DB_PORT}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - net-backend

  # 2. Administrador pgAdmin
  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin_container
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_PASSWORD}
    ports:
      - "${PGADMIN_PORT}:80"
    depends_on:
      - postgres_db
    networks:
      - net-backend

  # 3. Aplicación Backend
  backend_app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: backend_security_container
    restart: always
    ports:
      - "8089:${APP_PORT}"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres_db:5432/${DB_NAME}
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    depends_on:
      - postgres_db
    networks:
      - net-backend

volumes:
  postgres_data:
    driver: local

networks:
  net-backend:
    driver: bridge
```

**Elementos clave del `docker-compose.yml`:**

| Elemento | Función |
|---|---|
| `postgres_data` (volumen) | Persiste los datos de PostgreSQL entre reinicios de contenedores |
| `net-backend` (red bridge) | Red aislada que permite la comunicación interna entre los 3 servicios |
| `depends_on` | Garantiza que PostgreSQL inicie antes que pgAdmin y el backend |
| `${VARIABLE}` | Inyecta valores automáticamente desde el archivo `.env` |

![alt text](image-1.png)

---

### Paso 4: Crear el Dockerfile con Multi-Stage Build

Se diseñó un Dockerfile optimizado con dos etapas. En la primera etapa, se utilizó una imagen con Maven para compilar el proyecto; en la segunda, se empleó una imagen ligera con solo el JRE para ejecutar la aplicación:

```dockerfile
# --- ETAPA 1: Compilación (Builder) ---
FROM maven:3.9.6-eclipse-temurin-21 AS builder
WORKDIR /app

# Copiar archivos de configuración de dependencias
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copiar el código fuente y compilar el archivo JAR omitiendo los tests
COPY src ./src
RUN mvn clean package -DskipTests -B

# --- ETAPA 2: Ejecución (Runner) ---
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copiar solo el JAR generado desde la etapa anterior
COPY --from=builder /app/target/*.jar app.jar

# Exponer el puerto interno del backend
EXPOSE 8081

# Comando para arrancar la app
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Comparación de tamaños de imagen:**

| Estrategia | Imagen base | Tamaño aproximado |
|---|---|---|
| Sin multi-stage (todo en una imagen) | `maven:3.9.6-eclipse-temurin-21` | ~800 MB |
| **Con multi-stage** (solo JRE) | `eclipse-temurin:21-jre-alpine` | **~150 MB** |


![alt text](image-2.png)

### Paso 5: Construir y levantar todos los contenedores

Se ejecutó un solo comando para construir la imagen del backend y levantar todo el ecosistema de servicios de forma simultánea:

```bash
docker compose up -d --build
```

La salida obtenida fue la siguiente:

```
 ✔ Container postgres_backend_container   Started
 ✔ Container pgadmin_container            Started
 ✔ Container backend_security_container   Started
```

![alt text](image-3.png)

---

### Paso 6: Verificar los contenedores en ejecución

Se verificó que los tres contenedores se encontraran activos mediante el comando:

```bash
docker ps
```

| Contenedor | Imagen | Puerto | Estado |
|---|---|---|---|
| `postgres_backend_container` | `postgres:15-alpine` | `5432:5432` | ✅ Up |
| `pgadmin_container` | `dpage/pgadmin4` | `8085:80` | ✅ Up |
| `backend_security_container` | `tendencias-mar22-security-backend_app` | `8089:8081` | ✅ Up |

*Figura 8-6. Resultado del comando `docker ps` mostrando los tres contenedores activos.*

---

### Paso 7: Conectar pgAdmin a PostgreSQL

Se abrió el navegador web y se accedió a la interfaz de pgAdmin para registrar la conexión al servidor PostgreSQL. Los pasos realizados fueron los siguientes:

1. Se abrió el navegador en `http://localhost:8085`
2. Se inició sesión con las credenciales configuradas:
   - **Email:** `admin@correo.com`
   - **Password:** `adminpassword`
3. Se hizo click derecho en **"Servers"** → **"Register"** → **"Server..."**
4. En la pestaña **General**: se ingresó el nombre `tendencias_db`
5. En la pestaña **Connection** se configuraron los datos del servidor:
   - **Host:** `postgres_db` (nombre del servicio en Docker Compose)
   - **Port:** `5432`
   - **Database:** `tendencias_db`
   - **Username:** `admin`
   - **Password:** `supersecretpassword`

![alt text](image-4.png)

---

### Paso 8: Verificar el endpoint del Backend

Finalmente, se verificó que el backend estuviera funcionando correctamente accediendo al endpoint REST desde el navegador: `http://localhost:8089/users`

El sistema respondió con un JSON que contenía la lista de usuarios registrados en la base de datos, confirmando que la conexión entre el backend y PostgreSQL era exitosa.

![alt text](image-5.png)

---

## 9. Resultados Esperados

Al completar la práctica exitosamente, se obtienen los siguientes resultados:

1. **Tres contenedores ejecutándose simultáneamente** (PostgreSQL, pgAdmin y Backend) visibles con `docker ps`.

2. **pgAdmin accesible en `http://localhost:8085`** con la interfaz de administración de base de datos completamente funcional y conectada al servidor PostgreSQL.

3. **El endpoint del backend en `http://localhost:8089/users`** responde correctamente con datos JSON, confirmando que la aplicación Spring Boot se conecta exitosamente a la base de datos PostgreSQL a través de la red interna de Docker.

4. **La imagen del backend optimizada** con multi-stage build pesa aproximadamente 150 MB, comparado con los ~800 MB que pesaría sin esta técnica.

5. **Los datos persisten** entre reinicios gracias al volumen `postgres_data`, verificable al detener y volver a levantar los contenedores sin pérdida de información.

---

## 10. Bibliografía

- Docker Inc. (2024). *Docker overview*. Docker Documentation. https://docs.docker.com/get-started/overview/

- Docker Inc. (2024). *Docker Compose overview*. Docker Documentation. https://docs.docker.com/compose/

- Docker Inc. (2024). *Multi-stage builds*. Docker Documentation. https://docs.docker.com/build/building/multi-stage/

- pgAdmin Development Team. (2024). *pgAdmin 4 Documentation*. pgAdmin. https://www.pgadmin.org/docs/pgadmin4/latest/

- Stokel-Walker, C. (2023). *Optimizing Docker Images with Multi-Stage Builds*. Docker Blog. https://www.docker.com/blog/multi-stage-builds/

- The PostgreSQL Global Development Group. (2024). *PostgreSQL 15 Documentation*. PostgreSQL. https://www.postgresql.org/docs/15/index.html

- Maguaman, M. (2026). *tendencias-mar22-security* [Repositorio de código]. GitHub. https://github.com/maguaman2/tendencias-mar22-security
