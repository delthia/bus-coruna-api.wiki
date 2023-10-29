El código, escrito en python con flask, tiene esta estructura:

```
├── bus
│   ├── api
│   │   ├── __init__.py
│   │   └── routes.py
│   ├── datos
│   ├── download.py
│   ├── __init__.py
│   ├── static
│   │   ├── css
│   │   ├── geojson
│   │   ├── icons
│   │   ├── img
│   │   └── scripts
│   ├── utils.py
│   └── web
│       ├── __init__.py
│       ├── routes.py
│       └── templates
└── run.py
```

- `run.py` carga el modulo y ejecuta la aplicación de flask
- `bus` es el módulo que contiene todo el programa
  - El módulo se divide en dos _blueprints_, uno para la API y otro para la interfaz web.
    - `web/routes.py` define las rutas de la interfaz web. Renderiza las plantillas que se encuentran en `bus/web/templates`
    - `api/routes.py` tiene las funciones que se encargan de la API. Todas las rutas definidas aquí están bajo el directorio `/api/`.
  - El directorio `bus/static` contiene todos los recursos necesarios para que la página funcione, clasificados por tipo:
    - `css` contiene las hojas de estilo
    - `geojson`: contiene las paradas y el recorrido de cada línea en formato geojson para representaras en el mapa
    - `icons`: Contiene los iconos de la aplicación. Los iconos del mapa están en `icons/maps`
    - `img`: contiene las imágenes de la página principal
    - `scripts`: contiene los scripts de JavaScript de la página
  - En `download.py` están las funciones que se encargan de descargar los datos y generar los archivos que los guardan
  - `utils.py` guarda funciones relacionadas con la descarga y transformación de los datos