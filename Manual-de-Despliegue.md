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

El back-end estará contenerizado en Docker a través de un Dockerfile, y este contenedor será subido a la nube de Google Cloud Platform (GCP), especificamente, al servicio de Google Cloud Run. Para realizar el despliegue, habrá que seguir los siguientes pasos:

### Back-end (Google Cloud Run)

1. **Preparar el contenedor Docker:** 
    - Asegúrate de tener un archivo `Dockerfile` en la raíz de tu proyecto back-end. Este archivo debe contener las instrucciones para construir una imagen Docker de tu aplicación.
2. **Construir la imagen Docker:**
    - Abre una terminal y navega hasta la raíz de tu proyecto back-end.
    - Ejecuta el siguiente comando para construir la imagen Docker:
      ```bash
      docker build -t [NOMBRE-DE-TU-IMAGEN] .
      ```
      Reemplaza `[NOMBRE-DE-TU-IMAGEN]` con un nombre descriptivo para tu imagen.
3. **Subir la imagen a Google Container Registry:**
    - Asegúrate de haber iniciado sesión en tu cuenta de Google Cloud y de haber seleccionado el proyecto correcto.
    - Ejecuta el siguiente comando para etiquetar la imagen para Google Container Registry:
      ```bash
      docker tag [NOMBRE-DE-TU-IMAGEN] gcr.io/[TU-PROYECTO-ID]/[NOMBRE-DE-TU-IMAGEN]
      ```
      Reemplaza `[TU-PROYECTO-ID]` con el ID de tu proyecto de Google Cloud.
    - Sube la imagen a Google Container Registry:
      ```bash
      docker push gcr.io/[TU-PROYECTO-ID]/[NOMBRE-DE-TU-IMAGEN]
      ```
4. **Desplegar en Google Cloud Run:**
    - Utiliza el siguiente comando `gcloud` para desplegar tu contenedor en Cloud Run:
      ```bash
      gcloud run deploy [NOMBRE-DE-TU-SERVICIO] \
      --image gcr.io/[TU-PROYECTO-ID]/[NOMBRE-DE-TU-IMAGEN] \
      --region [REGION] \
      --allow-unauthenticated \
      --set-env-vars SERVICE_ACCOUNT=[BASE64_ENCODED_SERVICE_ACCOUNT] 
      ```
      - Reemplaza `[NOMBRE-DE-TU-SERVICIO]` con el nombre que deseas darle a tu servicio en Cloud Run.
      - Reemplaza `[REGION]` con la región de Google Cloud en la que deseas desplegar tu servicio.
      - `--allow-unauthenticated` permite el acceso público a tu servicio.
      -  `--set-env-vars` te permite establecer variables de entorno para tu aplicación, en este caso `SERVICE_ACCOUNT` con el valor en Base64 de la variable. 

Una vez finalizado el despliegue, Cloud Run te proporcionará una URL donde podrás acceder a tu aplicación.



### Front-end

Asegúrate de tener instalado el CLI de Firebase:

```bash
npm install -g firebase-tools
```

1. **Construir la aplicación para producción:**
    - Ejecuta el siguiente comando en la raíz de tu proyecto front-end:
      ```bash
      npm run build
      ```
     - Este comando creará una carpeta `dist` en tu proyecto con los archivos optimizados para producción.

2. **Iniciar sesión en Firebase e inicializar proyecto:**
    - En tu terminal, navega hasta la raíz de tu proyecto front-end.
    - Inicia sesión en Firebase:
      ```bash
      firebase login
      ```
    - Inicializa Firebase en tu proyecto si aún no lo has hecho:
      ```bash
      firebase init
      ```
    - Selecciona "Hosting" de la lista de opciones.
    - Selecciona la carpeta `dist` como directorio público.

3. **Desplegar a Firebase Hosting:**
    - Ejecuta el siguiente comando para desplegar tu aplicación:
      ```bash
      firebase deploy
      ```

Una vez finalizado el despliegue, Firebase te proporcionará una URL donde podrás acceder a tu aplicación.

**Desplegar en Firebase Hosting al abrir un Pull Request:**

```yaml
name: Deploy to Firebase Hosting on PR
on: pull_request
permissions:
  checks: write
  contents: read
  pull-requests: write
jobs:
  build_and_preview:
    if: ${{ github.event.pull_request.head.repo.full_name == github.repository }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_EXILUM_2B7D4 }}
          projectId: exilum-2b7d4 
```

**Desplegar en Firebase Hosting al mergear a la rama main:**

```yaml
name: Deploy to Firebase Hosting on merge
on:
  push:
    branches:
      - main
jobs:
  build_and_deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_EXILUM_2B7D4 }}
          channelId: live
          projectId: exilum-2b7d4
```

Estos workflows se encargan de:

- Construir la aplicación para producción.
- Iniciar sesión en Firebase.
- Desplegar la aplicación en Firebase Hosting.