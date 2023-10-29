El código de este repositorio está escrito en [Python](https://python.org), utilizando la librería [Flask](https://flask.palletsprojects.com). En esta página se describe cómo ejecutar el servidor integrado de desarrollo, y como crear un servidor de producción utilizando [Docker](https://docker.com) y [Gunicorn](https://gunicorn.org).

## Servidor de desarrollo

Lo primero es crear un entorno virtual en el que instalar las dependencias, que se especifican en `requirements.txt`

```bash
python3 -m venv venv  # Crear el entorno virtual
. venv/bin/activate   # Entrar en el entorno virtual
pip install -r requirements.txt # Instarlar los requisitos
```

Una vez dentro del entorno virtual y con las dependencias instaladas, se puede ejecutar un servidor con `./run.py` o `python3 run.py` desde la raíz del repositorio.

## Servidor de producción

Se puede ejecutar un servidor con gunicorn directamente, o con gunicorn dentro de un contenedor de docker. En cualquiera de los dos casos, es importante modificar la variable `dev`, que se encuentra en `bus/api/routes.py` a True, para que el programa tenga en cuenta que está siendo ejecutado desde gunicorn al trabajar con las rutas de los archivos.

### Gunicorn

Para ejecutar el programa con gunicorn, después de haber generado el entorno virtual e instalado las dependencias igual que para el servidor de desarrollo, simplemente hay que ejecutar

```bash
sed -i 's/dev = True/dev = False/' bus/api/routes.py  # Indicar que no es un servidor de desarrollo
gunicorn --chdir bus bus:app  # Iniciar el servidor
```

### Gunicorn + Docker

Esta es la manera más fácil de ejecutar el proyecto. Para crear la imagen del contenedor la primera vez, hay que ejecutar los siguientes comandos:

```bash
sed -i 's/dev = True/dev = False/' bus/api/routes.py  # Indicar que no es un servidor de desarrollo
docker build -t delthia/buscoruna .  # Crear la imagen
docker run -t -d -p 80:80 --restart unless-stopped --name bus delthia/buscoruna  # Crear el contenedor
```

Esto creará la imagen del contenedor a partir del `Dockerfile` que está en la raíz del repositorio y creará un contenedor que servirá la página por HTTP en el puerto 80. Para modificar el puerto basta con cambiar en el último comando `-p 80:80` por `-p x:80`, siendo _x_ el puerto del servidor.

Una vez que se haya creado el contenedor por primera vez, para actualizar el código y regenerar la imagen es suficiente con ejecutar `./reinstall.sh`, que se encargará de actualizar el repositorio, borrar la imagen existente, generar una nueva y crear el contenedor con la misma configuración. (Si modificaste el puerto al crear el contenedor por primera vez, modifica lo mismo en el script para que se vuelva a crear en el mismo puerto).

---
Para cualquiera de estos métodos al ejecutarse por primera vez, el servidor descargará los datos más actualizados y generará una serie de archivos base que regenerará cada vez que se inicie si los existentes tienen más de 