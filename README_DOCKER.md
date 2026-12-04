# Despliegue Docker del gestor de tareas

**Equipo:** TODO
**Integrantes:** 
Rocio Caño, Melisa Moreno, Mª Paz Noreña, Marta del Olmo
**Repositorio de GitHub:** 
https://github.com/MeryNore/gestor-tareas.git

## Requisitos

- TODO: requisitos necesarios en el ordenador.
- Tener instalado **Docker** y **Docker Compose** en el ordenador.
- Git para clonar el repositorio.
- No tener ocupados los puertos `8080` en la máquina local.

## Ejecutar la aplicación

```bash
# TODO: comando para construir e iniciar los servicios
```
docker compose up -d --build

**URL de acceso:** TODO
http://localhost:8080

## Detener y eliminar los contenedores

```bash
# TODO: comando
```
docker compose down
## Arquitectura

- **web**: Contenedor basado en Nginx (nginx:stable-alpine) que aloja los archivos estáticos del gestor de tareas (HTML, CSS y JavaScript). No expone puertos hacia el exterior.
- **proxy**: Servidor Nginx que actúa como proxy inverso. Es el único servicio que expone el puerto 80 del contenedor hacia el puerto 8080 de la máquina local (127.0.0.1:8080:80).
- **Comunicación entre servicios**: Ambos servicios se comunican internamente a través de una red que Docker Compose crea de forma automática. El proxy redirige las peticiones directamente al servicio web utilizando su nombre interno (http://web:80/).

## Posibles problemas

Escribid brevemente un error encontrado y cómo lo habéis solucionado.

### Error 1 - Puerto 8080 ocupado: qué ocurrió y cómo lo resolvimos

Al intentar iniciar el nuevo sistema mediante Docker Compose utilizando el puerto 8080, apareció un error indicando que dicho puerto ya estaba ocupado. El problema se debía a que seguía ejecutándose el contenedor individual que habíamos utilizado en el paso anterior, el cual estaba utilizando ese mismo puerto. Para solucionarlo, detuvimos y eliminamos el contenedor antiguo con el comando docker rm -f gestor-tareas, liberando así el puerto 8080.

### Error 2 - Imagen no actualizada: qué ocurrió y cómo lo resolvimos

Después de modificar el título de la aplicación en el código y volver a generar la imagen de Docker, comprobamos que, al acceder de nuevo a la página, seguía apareciendo el título anterior. Esto ocurría porque el contenedor que estaba en ejecución seguía utilizando la versión antigua de la imagen. Para resolverlo, detuvimos y eliminamos el contenedor anterior mediante los comandos docker stop y docker rm. Posteriormente, creamos un nuevo contenedor utilizando la imagen actualizada, consiguiendo que se reflejaran los cambios realizados.

### Error 3 - Servicio incorrecto en Nginx: qué ocurrió y cómo lo resolvimos

Durante la configuración inicial, el proxy de Nginx no conseguía establecer conexión con nuestra aplicación web, lo que provocaba errores al intentar acceder a la página. Tras revisar el archivo de configuración de Nginx (default.conf), detectamos que el destino al que intentaba conectarse no coincidía con el nombre del servicio definido en el archivo compose.yaml. Para solucionarlo, modificamos la configuración de Nginx y cambiamos el destino para que apuntara correctamente al servicio web, permitiendo así que el proxy se comunicara con la aplicación.
