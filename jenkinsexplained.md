
## Explicación del script paso a paso

Este es un script de instalación y configuración de **Jenkins con herramientas DevOps** en una máquina Linux (Amazon Linux). Aquí está lo que hace:

### 1. **Actualizaciones del sistema**
- `sudo yum update` - Actualiza los repositorios del sistema
- Descarga e instala el repositorio oficial de Jenkins desde Red Hat

### 2. **Instalación de Java**
- Instala **Java 17** (Amazon Corretto), que es necesario para ejecutar Jenkins
- Configura Java 17 como la versión por defecto

### 3. **Instalación de herramientas de desarrollo**
- **Git** - Para control de versiones
- **Node.js y npm** - Para proyectos JavaScript
- **Apache Maven** - Herramienta de compilación para proyectos Java

### 4. **Instalación y configuración de Jenkins**
- Instala Jenkins como servicio
- **Cambia el puerto** de Jenkins de 8080 a 8081 (para evitar conflictos)
- Inicia el servicio Jenkins
- Verifica su estado

### 5. **Instalación de herramientas AWS**
- Descarga e instala **AWS CLI v2** para interactuar con servicios AWS

### 6. **Instalación de herramientas de seguridad**
- Descarga e instala **ZAP (OWASP ZAP)** - Herramienta para pruebas de seguridad

### 7. **Herramientas de Kubernetes**
- Instala **kubectl** - Cliente para gestionar clusters Kubernetes
- Instala **eksctl** - Herramienta para crear y gestionar clusters EKS (Elastic Kubernetes Service) en AWS

### 8. **Instalación de Docker**
- Instala Docker
- Configura permisos para el usuario actual y para Jenkins (sin necesidad de `sudo`)
- Habilita Docker para iniciarse automáticamente

### 9. **Instalación final**
- Instala **jq** - Herramienta para procesar JSON desde la línea de comandos

**Resumen**: El script prepara una máquina para ser un servidor Jenkins con capacidad de ejecutar pipelines DevOps, incluyendo compilación Java, despliegues en Kubernetes y análisis de seguridad.