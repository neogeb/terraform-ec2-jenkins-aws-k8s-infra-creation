### 1. **Configuración inicial**
- Define la versión mínima de Terraform (0.12 o superior)
- Configura el proveedor AWS con la región especificada en variables

### 2. **Variables de entrada**
- `aws_region` - Región de AWS donde se creará la infraestructura
- `vpc_id` - ID de la VPC donde se lanzará la instancia
- `key_name` - Nombre de la clave SSH para acceder a la instancia

### 3. **Grupo de Seguridad (Security Group)**
Crea un grupo de seguridad llamado `jenkins_sg` que permite:
- **Puerto 8081** (Jenkins) - Acceso desde cualquier IP (`0.0.0.0/0`)
- **Puerto 22** (SSH) - Acceso desde cualquier IP para administración remota
- **Egress abierto** - La instancia puede salir a cualquier destino

### 4. **Búsqueda de AMI (Imagen)**
Busca automáticamente la AMI más reciente de **Amazon Linux 2023** con:
- Kernel 6.1
- Arquitectura x86_64
- Tipo de virtualización HVM
- Almacenamiento en EBS

### 5. **IAM Role y Permisos**
Crea un rol IAM (`test_role`) que permite a la instancia EC2:
- Asumir permisos (`assume_role_policy`)
- Tener acceso total a todos los recursos AWS (`"Action": "*"`)

Crea un perfil de instancia para asociar este rol a la EC2.

### 6. **Instancia EC2**
Lanza la instancia con:
- **Tipo**: t2.xlarge (máquina potente para Jenkins)
- **AMI**: La encontrada automáticamente en el paso 4
- **Key pair**: La especificada en variables (para SSH)
- **IAM Role**: El creado en el paso 5
- **Security Group**: El creado en el paso 3
- **User Data**: Ejecuta el script install_jenkins.sh al iniciar (instala Jenkins y todas las herramientas)
- **Etiqueta**: La marca como "Jenkins"

**Resumen**: Terraform orquesta la creación de toda la infraestructura necesaria para tener un servidor Jenkins listo y funcional en AWS en un solo comando.