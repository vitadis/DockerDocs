# Volumes

Un **volumen** es un mecanismo de Docker que permite almacenar datos de forma persistente, independientemente del ciclo de vida de los contenedores. Esto significa que los datos no se pierden al eliminar un contenedor.

Por ejemplo, puedes almacenar los datos de una base de datos para conservarlos aunque elimines y vuelvas a crear su contenedor.

## Vista general

![imagen.representativa](../../resources/imagenes/INTERFAZ_volumenes-main.png)

Desde este apartado puedes consultar los volúmenes disponibles, crear nuevos y gestionar los existentes. Al seleccionar uno, puedes acceder a su información y configuración.

## Configuración de los volúmenes

![imagen.configuracion](../../resources/imagenes/INTERFAZ_volumenes-volumen.png)

Al seleccionar un volumen encontrarás diferentes apartados:

- **Stored data:** Muestra los datos almacenados en el volumen, si te das cuenta te incluye los permisos que tienes.
- **Container in use:** Indica qué contenedores están utilizando ese volumen.
- **Exports:** Permite exportar los datos del volumen para conservarlos o trasladarlos a otro entorno.

## Recursos oficiales

- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Desktop](https://docs.docker.com/desktop/)