# todo — gestor de tareas (Vue + Django)

Aplicación de lista de tareas con interfaz en Vue 2 y Vuetify. El front-end permite crear tareas (título, descripción y estado) y marcarlas como completadas, y consume una API REST en `http://localhost:8000/api/todo/`.

> **Estado:** el front-end está implementado. El proyecto Django de `myproject/` tiene la estructura inicial y la configuración segura; el endpoint `/api/todo/` está pendiente de implementar.

## Stack

- Front-end: Vue 2, Vuetify 2, Vue Router, Axios
- Back-end: Django 5 (estructura inicial)

## Front-end (Windows, CMD)

```cmd
npm install
npm run serve
```

Abra http://localhost:8080/. Otros comandos: `npm run build` (producción) y `npm run lint`.

## Back-end

```cmd
cd myproject
python -m venv venv
venv\Scripts\activate
pip install "Django>=5.0,<5.1"

set DJANGO_DEBUG=True
set DJANGO_SECRET_KEY=una-clave-larga-y-aleatoria

python manage.py migrate
python manage.py runserver
```

`SECRET_KEY`, `DEBUG` y `ALLOWED_HOSTS` se leen de variables de entorno; las opciones están en `myproject/.env.example`. En Linux o macOS use `source venv/bin/activate` y `export VARIABLE=valor`.

## Estructura

```
src/          Componentes Vue (Todo.vue), vistas, router y plugins
public/       HTML base
myproject/    Proyecto Django
```

## Autor

Fabián Núñez · [@fabnupi23](https://github.com/fabnupi23)
