# Images

Una imagen Docker es una plantilla inmutable que contiene todo lo necesario para ejecutar una aplicación, como el código, las dependencias, las librerías y la configuración del entorno. A partir de ella se crean los contenedores, proporcionando un entorno consistente y reproducible independientemente del sistema donde se ejecuten.

## Vista general

![imagen.representativa](../../resources/imagenes/INTERFAZ_imagens-local.png)

### Local

Permite gestionar las imágenes almacenadas localmente.

- **Gordon:** Asistente de IA de Docker. Consulta [Gordon](gordon.md).
- **Start / Stop:** Iniciar o detener, cuando esté disponible.
- **Menú de opciones:**
  - View container usage
  - View packages and CVEs
  - Pull
  - Push to Docker Hub
- **Delete:** Eliminar la imagen local.

### My Hub

Permite visualizar las imágenes y repositorios vinculados a tu cuenta.

### Docker Hub

![imagen.docker](../../resources/imagenes/INTERFAZ_imagens-docker-hub.png)

Permite buscar y consultar imágenes disponibles en Docker Hub para utilizarlas en tus proyectos.

Para crear un contenedor, debes configurar previamente sus parámetros. Consulta [Configuración de Docker](../docker_compose/docker-compose-yaml.md).

## Recursos oficiales

- [Docker Images](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Desktop](https://docs.docker.com/desktop/)