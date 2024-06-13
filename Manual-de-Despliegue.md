# Manual de Despliegue

***

Los contenidos del manual se separarán en dos apartados: despliegue local y despliegue en la nube.

## Despliegue local

### Base de datos

Habrá que instalar mySQL (versión 5.7), y asegurarse de que el firewall del sistema operativo no esté bloqueando el puerto 3306 (esto debería hacerlo automaticamente la instalación de mySQL si se usa un wizard). El resto de la base de datos será generado automaticamente por Spring al ejecutar el back-end, gracias a JPA (Jakarta Persistance API).

### Back-end

Empezaremos clonando este mismo repositorio remoto a un repositorio local (mediante comandos de consola git, algún cliente git externo como Sublimerge, o las herramientas integradas en los IDEs). Una vez el repositorio esté clonado, habrá que añadir la variable de entorno codificada en base64 con el nombre `SERVICE_ACCOUNT`. Si no sabes que valor debería ir dentro, probablemente significa que no deberías estar intentando desplegar el proyecto en local, ya que este valor te otorga acceso a todas las funcionalidades de admin.

### Front-end

Asegúrate de tener node.js instalado. Repetiremos el paso de clonar del apartado anterior, pero esta vez con el repositorio Exilum-front. Una vez clonado, solo habría que ejecutar los comandos: `npm install` y `npm run dev`. El proyecto quedara desplegado en la URL `localhost:5173` (configuración por defecto de Vite)

***

## Despliegue en la nube

### Base de datos

La base de datos está alojada en una instancia de AWS RDS. Asegúrate de crear una VPC nueva para asignarsela a esta nueva instancia, ya que el default no funcionará (aunque se le hayan añadido reglas de entrada para permitir todo). Dentro de las opciones de esta nueva VPC, entraremos a las reglas de entrada/salida, y añadiremos una regla para permitir todas las solicitudes entrantes al puerto :3306 (puerto mySQL por defecto).

### Back-end

El back-end estará contenerizado en Docker a través de un Dockerfile, y este contenedor será subido a la nube de Google Cloud Platform (GCP), especificamente, al servicio de Google Cloud Run.

### Front-end
