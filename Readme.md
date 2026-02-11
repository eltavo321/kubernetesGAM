


# Documentacion Docker
-Version instalada de docker 
```docker -- version```

-Version instalada de docker
```docker info```

## Imagen

-Descargar una imagen
```docker pull [image]```

-listado de imagen
```docker images```

-Eliminar una imagen
```docker rmi [nombre de la imagen]```

-construir una imagen desde un Dockerfile
```docker build -t[nombre]./app```
```docker build -t mi_imagen .[ubicacion donde esta]```

## Contenedores

-Crear y ejecutar un contenedor
```docker run -d --name mi_contenedor -p 3000:3306 mysql:8.0```
```docker run -d --name mi_contenedor -p 3000:80 nginx```

-Listar contenedores en ejecuccion:
```docker ps```

Listar contenedores:
```docker ps -a```

Detener un contenedor:
```docker stop[nombre / Id]```
```docker stop mi-contenedor```

Eliminar un contenedor: (Tiene que estar detenido)
```docker rm(nombre / id)```
```docker rm mi_contenedor```

-eliminar forzando su detenido
```docker rm -f(nombre / id```

-Iniciar un contendor
```docker start[nombre / id]```

-Reiniciar el contenedor:
```docker restart[nombre / id]```

-Este elimnina todo lo que esta detenidos o no se este usando:
```docker system prune```



## Docker compose

-Levantar servicios definiso en el docker compose.yml
```docker compose up -d```

-Detemer los servicios:
```docker compose dowwn```