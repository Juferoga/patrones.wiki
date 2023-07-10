Este manual técnico proporciona instrucciones sobre cómo configurar y ejecutar el proyecto "Portal web Cine Pacho", que consta de un front-end desarrollado con Angular, un back-end desarrollado en Django y una base de datos desarrollada en SqlLite.

# Requisitos Previos

Antes de comenzar, asegúrate de tener instalados los siguientes componentes en la máquina:

## Requisitos despliegue
* Docker, Docker swarm o docker-compose

## Requisitos desarrollo
* Node.js (versión recomendada: 16.20) [Recomendamos seguir la guía o ejecutar el script][1]
* Python (versión recomendada: 3.8)

---

# Ensamblado del sistema para despliegue

## FRONTEND

El repositorio ya contiene todos los archivos necesarios para realizar el despliegue del contenedor, ahora procedemos a explicar como se realiza.

Primeramente se tienen los archivos:

* Dockerfile: Con el cual se construirá la imagen de nuestro aplicativo.
* docker-compose.yml El cual es el encargado de ayudar al despliegue de todos los servicios de forma ágil.
* .nginx/nginx.conf El cual nos permitirá dentro de la imagen servir nuestro aplicativo en el puerto 80.150px

Comandos si esta en el servidor y desea desplegar el aplicativo con las últimas actualizaciones primero baje e contenedor que ya esta subido

$ ```docker-compose down```

Luego elimine las imágenes creadas por docker compose

$ ```docker image ls``` # se busca la imagen creada por compose y se elimina

$ ```docker image rm <hash-de-la-imagen>``` # recordar que basta con los 4 primeros caracteres si no se repiten en otros

Luego de esto bajar o hacer pull a los últimos cambios

$ ```git pull```

Luego construir la nueva imagen de nuestro servicio

$ ```docker-compose build```

Luego levantar el servicio

$ ```docker-compose up -d # el menos d es para ejecutarlo como demonio```

***

## BACKEND

### PATRONES Backend

En este repositorio se encuentra el desarrollo de la sección que maneja el backend del aplicativo para la empresa PATRONES, el cual se desarrollo haciendo uso de la tecnología de docker, Django y weasyprint.

---

### Instrucciones para utilizar el backend

1) Verificar si posee docker y docker-compose instalado.
2) Ejecutar los siguientes comandos de docker.

``` bash
docker-compose build;
docker-compose up;
```

3) Una vez ya creado el contenedor docker, ingresamos a el y ejecutamos los siguientes comandos

```bash
docker-compose exec web bash;
# ya dentro del contenedor
```

``` bash
python manage.py makemigrations users sections workbook;
```

``` bash
python manage.py migrate
```

4) Después de ya creada todo dentro del contenedor creamos un usuario de tipo administrador o root.

``` bash
python manage.py createsuperuser
```

5) Desde un navegador web se accede a localhost:8000/admin para el panel administrativo de Django.

<img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.javatpoint.com%2Fdjango%2Fimages%2Fdjango-admin-interface3.png&f=1&nofb=1" width="auto" height="auto" align="center"/>

6) Se tiene que crear primero usuarios, después agregarlos a su respectivo rol.

7) El entorno de desarrollo se a creado a cabalidad.

[![Juan Felipe Rodriguez Galindo](https://img.shields.io/badge/Juferoga-github-br?style=flat-square)](https://github.com/Juferoga)

[1]:https://gist.github.com/Juferoga/29decb31076d29288248f5680b69f391