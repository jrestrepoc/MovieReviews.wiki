---
title: "🎬 MovieReviews Django - Sistema de Reseñas de Películas"
author: "Documentación del Sistema"
date: "`r Sys.Date()`"
output: 
  html_document:
    toc: true
    toc_depth: 3
    toc_float: 
      collapsed: false
      smooth_scroll: true
    theme: cosmo
    highlight: kate
    code_folding: hide
    df_print: paged
    css: |
      body { 
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        line-height: 1.6;
      }
      .main-container {
        max-width: 1200px;
        margin-left: auto;
        margin-right: auto;
      }
      h1, h2, h3 { 
        color: #2c3e50;
        border-bottom: 2px solid #3498db;
        padding-bottom: 10px;
      }
      .alert {
        padding: 15px;
        margin-bottom: 20px;
        border: 1px solid transparent;
        border-radius: 4px;
      }
      .alert-info {
        color: #31708f;
        background-color: #d9edf7;
        border-color: #bce8f1;
      }
      .alert-warning {
        color: #8a6d3b;
        background-color: #fcf8e3;
        border-color: #faebcc;
      }
      .alert-success {
        color: #3c763d;
        background-color: #dff0d8;
        border-color: #d6e9c6;
      }
      .badge {
        display: inline-block;
        padding: 3px 7px;
        font-size: 75%;
        font-weight: bold;
        color: white;
        background-color: #337ab7;
        border-radius: 10px;
        margin-right: 5px;
      }
      pre {
        background-color: #f8f9fa;
        border: 1px solid #e9ecef;
        border-radius: 6px;
        padding: 15px;
        overflow-x: auto;
      }
      .section-header {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 20px;
        border-radius: 10px;
        margin: 20px 0;
        text-align: center;
        font-size: 24px;
        font-weight: bold;
      }
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(
  echo = TRUE, 
  warning = FALSE, 
  message = FALSE,
  fig.align = 'center',
  fig.width = 10,
  fig.height = 6
)

# Cargar librerías necesarias
library(knitr)
library(DT)
library(plotly)
library(dplyr)

# Configurar opciones de visualización
options(knitr.table.format = "html")
```

<div class="section-header">
📋 Descripción General del Sistema
</div>

<div class="alert alert-info">
<strong>🎯 Objetivo:</strong> MovieReviews es una aplicación web desarrollada en Django para gestionar y visualizar información sobre películas. El sistema permite buscar, listar y administrar películas con sus respectivos detalles e imágenes de manera eficiente y escalable.
</div>

## 🌟 Características Principales

```{r features-table, echo=FALSE}
features_data <- data.frame(
  Característica = c(
    "🎬 Gestión de Películas",
    "🔍 Búsqueda Integrada", 
    "📸 Sistema de Imágenes",
    "⚙️ Panel Administrativo",
    "💾 Base de Datos SQLite",
    "🚀 API Ready"
  ),
  Descripción = c(
    "CRUD completo con validaciones",
    "Búsqueda en tiempo real insensible a mayúsculas",
    "Upload y visualización de posters optimizada",
    "Panel Django admin personalizable",
    "Almacenamiento local eficiente",
    "Estructura preparada para APIs REST"
  ),
  Estado = c("✅ Completo", "✅ Completo", "✅ Completo", "✅ Completo", "✅ Completo", "🚧 Pendiente")
)

kable(features_data, format = "html", table.attr = 'class="table table-striped table-hover"')
```

## 🏗️ Arquitectura del Proyecto

<div class="alert alert-success">
<strong>💡 Estructura Modular:</strong> El proyecto sigue las mejores prácticas de Django con separación clara de responsabilidades.
</div>

```bash
moviereviews/
├── 📁 manage.py                 # Punto de entrada Django
├── 📁 moviereviews/             # Configuración principal
│   ├── __init__.py
│   ├── ⚙️ settings.py          # Configuraciones globales
│   ├── 🌐 urls.py              # URLs principales
│   ├── asgi.py                 # ASGI config
│   └── wsgi.py                 # WSGI config
├── 📁 movie/                    # App principal
│   ├── __init__.py
│   ├── 👨‍💼 admin.py             # Configuración admin
│   ├── apps.py
│   ├── 🗃️ models.py            # Modelos de datos
│   ├── 🧪 tests.py             # Tests unitarios
│   ├── 👁️ views.py             # Vistas/Controladores
│   └── 📁 migrations/          # Migraciones BD
│       ├── 0001_initial.py
│       └── 0002_movie_image.py
├── 📁 media/                    # Archivos multimedia
│   └── movie/images/
├── 🗄️ db.sqlite3               # Base de datos
└── .gitignore
```

## 🗄️ Modelo de Datos

### Entidad Principal: Movie

```python
class Movie(models.Model):
    """
    Modelo para almacenar información de películas
    
    Attributes:
        title (str): Título de la película (máx. 100 caracteres)
        description (str): Descripción detallada sin límite
        image (ImageField): Poster/imagen de la película
    """
    title = models.CharField(
        max_length=100,
        verbose_name="Título",
        help_text="Nombre de la película"
    )
    description = models.TextField(
        verbose_name="Descripción",
        help_text="Sinopsis o descripción detallada"
    )
    image = models.ImageField(
        upload_to='movie/images/',
        verbose_name="Imagen",
        help_text="Poster o imagen representativa"
    )
    
    class Meta:
        verbose_name = "Película"
        verbose_name_plural = "Películas"
        ordering = ['title']
    
    def __str__(self):
        return self.title
```

```{r model-diagram, echo=FALSE}
# Crear un diagrama simple del modelo
model_info <- data.frame(
  Campo = c("id", "title", "description", "image"),
  Tipo = c("BigAutoField", "CharField(100)", "TextField", "ImageField"),
  Restricciones = c("PK, Auto", "NOT NULL", "Opcional", "Upload to media/"),
  Descripción = c("Identificador único", "Título película", "Sinopsis completa", "Archivo de imagen")
)

datatable(model_info, 
          options = list(pageLength = 10, dom = 't'),
          caption = "Estructura del Modelo Movie")
```

## 🎮 Sistema de Vistas

### Vista Principal - Home

```python
def home(request):
    """
    Vista principal que maneja la lista y búsqueda de películas
    
    Args:
        request: HttpRequest object
        
    Returns:
        HttpResponse: Página renderizada con lista de películas
        
    Query Parameters:
        searchMovie (str): Término de búsqueda opcional
    """
    searchTerm = request.GET.get('searchMovie')
    
    if searchTerm:
        # Búsqueda insensible a mayúsculas
        movies = Movie.objects.filter(
            title__icontains=searchTerm
        ).order_by('title')
    else:
        # Mostrar todas las películas
        movies = Movie.objects.all().order_by('title')
    
    context = {
        'searchTerm': searchTerm,
        'movies': movies,
        'total_movies': movies.count()
    }
    
    return render(request, 'home.html', context)
```

### Configuración de URLs

```python
from django.contrib import admin
from django.urls import path
from django.conf import settings
from django.conf.urls.static import static
from movie import views as movieViews

urlpatterns = [
    path('admin/', admin.site.urls, name='admin'),
    path('', movieViews.home, name='home'),
    path('about/', movieViews.about, name='about'),
]

# Servir archivos media en desarrollo
if settings.DEBUG:
    urlpatterns += static(
        settings.MEDIA_URL, 
        document_root=settings.MEDIA_ROOT
    )
```

## ⚙️ Configuración del Sistema

<div class="alert alert-warning">
<strong>⚠️ Importante:</strong> Estas configuraciones son para desarrollo. En producción debes ajustar DEBUG, SECRET_KEY y ALLOWED_HOSTS.
</div>

### Settings Principales

```python
import os
from pathlib import Path

# Directorio base del proyecto
BASE_DIR = Path(__file__).resolve().parent.parent

# Configuración de seguridad (¡CAMBIAR EN PRODUCCIÓN!)
SECRET_KEY = 'django-insecure-tu-clave-secreta-aqui'
DEBUG = True
ALLOWED_HOSTS = ['localhost', '127.0.0.1']

# Aplicaciones instaladas
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'movie',  # 👈 Nuestra aplicación principal
]

# Middleware
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

# Configuración de base de datos SQLite
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
        'OPTIONS': {
            'timeout': 20,  # Timeout en segundos
        }
    }
}

# Configuración de archivos media
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'

# Configuración de archivos estáticos
STATIC_URL = '/static/'
STATICFILES_DIRS = [
    BASE_DIR / "static",
]

# Configuración regional
LANGUAGE_CODE = 'es-es'
TIME_ZONE = 'America/Bogota'
USE_I18N = True
USE_TZ = True
```

## 🖥️ Panel de Administración

### Configuración del Admin

```python
from django.contrib import admin
from .models import Movie

@admin.register(Movie)
class MovieAdmin(admin.ModelAdmin):
    """
    Configuración personalizada del admin para Movie
    """
    list_display = ('title', 'description_short', 'has_image')
    list_filter = ('title',)
    search_fields = ('title', 'description')
    list_per_page = 20
    
    def description_short(self, obj):
        """Mostrar descripción truncada en la lista"""
        return obj.description[:100] + '...' if len(obj.description) > 100 else obj.description
    description_short.short_description = 'Descripción'
    
    def has_image(self, obj):
        """Indicar si la película tiene imagen"""
        return bool(obj.image)
    has_image.boolean = True
    has_image.short_description = 'Imagen'

# Personalizar el admin site
admin.site.site_header = "🎬 MovieReviews Admin"
admin.site.site_title = "MovieReviews"
admin.site.index_title = "Panel de Administración"
```

## 🚀 Guía de Instalación

### 1. Requisitos Previos

```{r requirements, echo=FALSE}
requirements_data <- data.frame(
  Componente = c("Python", "Django", "Pillow", "Sistema Operativo"),
  Versión = c("3.8+", "5.2.1+", "Latest", "Windows/macOS/Linux"),
  Propósito = c("Lenguaje base", "Framework web", "Procesamiento imágenes", "Compatibilidad")
)

kable(requirements_data, format = "html", table.attr = 'class="table table-info"')
```

### 2. Instalación Paso a Paso

```bash
# 1. Crear directorio del proyecto
mkdir moviereviews-project
cd moviereviews-project

# 2. Crear entorno virtual (recomendado)
python -m venv moviereviews_env

# 3. Activar entorno virtual
# En Windows:
moviereviews_env\Scripts\activate
# En macOS/Linux:
source moviereviews_env/bin/activate

# 4. Instalar dependencias
pip install django==5.2.1
pip install Pillow

# 5. Clonar o crear el proyecto
# Si tienes el código:
git clone <tu-repositorio>
# Si empiezas desde cero:
django-admin startproject moviereviews

# 6. Navegar al directorio del proyecto
cd moviereviews

# 7. Crear la aplicación movie
python manage.py startapp movie

# 8. Crear directorios necesarios
mkdir -p media/movie/images
mkdir -p static/css static/js static/images

# 9. Aplicar migraciones
python manage.py makemigrations
python manage.py migrate

# 10. Crear superusuario
python manage.py createsuperuser

# 11. Ejecutar servidor de desarrollo
python manage.py runserver
```

### 3. Verificación de la Instalación

<div class="alert alert-success">
<strong>✅ Verificación exitosa si:</strong>
<ul>
<li>El servidor se ejecuta en http://127.0.0.1:8000/</li>
<li>Puedes acceder al admin en http://127.0.0.1:8000/admin/</li>
<li>No hay errores en la consola</li>
<li>Los directorios media/ están creados</li>
</ul>
</div>

## 🔍 Sistema de Búsqueda

### Funcionalidad de Búsqueda

La búsqueda implementada incluye las siguientes características:

```{r search-examples, echo=FALSE}
search_examples <- data.frame(
  URL = c(
    "/",
    "/?searchMovie=avatar",
    "/?searchMovie=STAR",
    "/?searchMovie=the"
  ),
  Descripción = c(
    "Muestra todas las películas",
    "Busca películas con 'avatar' en el título",
    "Búsqueda insensible a mayúsculas",
    "Encuentra títulos que contengan 'the'"
  ),
  Resultado = c(
    "Lista completa",
    "Filtro aplicado",
    "Filtro aplicado",
    "Filtro aplicado"
  )
)

datatable(search_examples, 
          options = list(pageLength = 5, dom = 't'),
          caption = "Ejemplos de Búsqueda")
```

### Algoritmo de Búsqueda

```python
def search_movies(search_term=None):
    """
    Función de búsqueda optimizada para películas
    
    Args:
        search_term (str): Término de búsqueda
        
    Returns:
        QuerySet: Películas que coinciden con la búsqueda
    """
    if not search_term:
        return Movie.objects.all()
    
    # Búsqueda insensible a mayúsculas en título y descripción
    return Movie.objects.filter(
        Q(title__icontains=search_term) | 
        Q(description__icontains=search_term)
    ).distinct().order_by('title')
```

## 📊 Migraciones de Base de Datos

### Historial de Migraciones

```{r migrations-timeline, echo=FALSE}
migrations_data <- data.frame(
  Migración = c("0001_initial", "0002_movie_image"),
  Fecha = c("Inicial", "V1.1"),
  Cambios = c("Creación modelo Movie básico", "Adición campo image"),
  Archivos = c("Tabla movies", "Campo image + directorio media"),
  Estado = c("✅ Aplicada", "✅ Aplicada")
)

kable(migrations_data, format = "html", table.attr = 'class="table table-striped"')
```

### Migración 0001 - Inicial

```python
# 0001_initial.py
from django.db import migrations, models

class Migration(migrations.Migration):
    initial = True
    dependencies = []
    
    operations = [
        migrations.CreateModel(
            name='Movie',
            fields=[
                ('id', models.BigAutoField(
                    auto_created=True, 
                    primary_key=True, 
                    serialize=False, 
                    verbose_name='ID'
                )),
                ('title', models.CharField(max_length=100)),
                ('description', models.TextField()),
            ],
            options={
                'verbose_name': 'Película',
                'verbose_name_plural': 'Películas',
            },
        ),
    ]
```

### Migración 0002 - Campo Image

```python
# 0002_movie_image.py
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [
        ('movie', '0001_initial'),
    ]
    
    operations = [
        migrations.AddField(
            model_name='movie',
            name='image',
            field=models.ImageField(
                default='',
                upload_to='movie/images/',
                verbose_name='Imagen'
            ),
        ),
    ]
```

## 🛠️ Comandos Útiles para Desarrollo

### Comandos Django Esenciales

```bash
# 🔄 Gestión de Migraciones
python manage.py makemigrations          # Crear nuevas migraciones
python manage.py migrate                 # Aplicar migraciones pendientes
python manage.py showmigrations          # Ver estado de migraciones
python manage.py migrate --fake-initial  # Marcar migración como aplicada

# 👨‍💼 Gestión de Usuarios
python manage.py createsuperuser         # Crear administrador
python manage.py changepassword usuario  # Cambiar contraseña

# 🗄️ Gestión de Base de Datos
python manage.py dbshell                 # Acceder a shell de BD
python manage.py dumpdata > backup.json # Backup de datos
python manage.py loaddata backup.json   # Restaurar datos

# 🧪 Testing y Debugging
python manage.py test                    # Ejecutar tests
python manage.py shell                  # Shell interactivo Django
python manage.py runserver              # Servidor desarrollo
python manage.py runserver 8080         # Servidor en puerto específico

# 📁 Archivos Estáticos
python manage.py collectstatic          # Recopilar archivos estáticos
python manage.py findstatic archivo.css # Buscar archivo estático

# 🔍 Información del Sistema
python manage.py check                  # Verificar configuración
python manage.py diffsettings           # Ver configuraciones modificadas
```

## 🎨 Personalización y Extensión

### Agregar Nuevos Campos al Modelo

```python
# Ejemplo: Agregar rating y fecha de lanzamiento
class Movie(models.Model):
    title = models.CharField(max_length=100)
    description = models.TextField()
    image = models.ImageField(upload_to='movie/images/')
    
    # 🆕 Nuevos campos
    release_date = models.DateField(
        null=True, 
        blank=True,
        verbose_name="Fecha de Estreno"
    )
    rating = models.FloatField(
        default=0.0,
        validators=[MinValueValidator(0.0), MaxValueValidator(10.0)],
        verbose_name="Calificación"
    )
    genre = models.CharField(
        max_length=50,
        choices=[
            ('action', 'Acción'),
            ('comedy', 'Comedia'),
            ('drama', 'Drama'),
            ('horror', 'Terror'),
            ('scifi', 'Ciencia Ficción'),
        ],
        default='drama',
        verbose_name="Género"
    )
```

### Proceso de Actualización

```bash
# Después de modificar models.py:
python manage.py makemigrations
python manage.py migrate

# Actualizar admin.py para nuevos campos:
# Agregar campos a list_display, list_filter, etc.
```

## 🔒 Configuración de Seguridad

<div class="alert alert-warning">
<strong>⚠️ Configuración de Producción:</strong> Las siguientes configuraciones son CRÍTICAS para un entorno productivo.
</div>

### Settings de Producción

```python
# settings/production.py
import os
from .base import *

# Seguridad
DEBUG = False
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
ALLOWED_HOSTS = ['tudominio.com', 'www.tudominio.com']

# Base de datos (ejemplo PostgreSQL)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}

# Archivos estáticos y media
STATIC_ROOT = '/var/www/moviereviews/static/'
MEDIA_ROOT = '/var/www/moviereviews/media/'

# Seguridad HTTPS
SECURE_SSL_REDIRECT = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True

# Logging
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'INFO',
            'class': 'logging.FileHandler',
            'filename': '/var/log/moviereviews/django.log',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'INFO',
            'propagate': True,
        },
    },
}
```

## 📈 Roadmap y Mejoras Futuras

### Mejoras Planificadas

```{r roadmap, echo=FALSE}
roadmap_data <- data.frame(
  Funcionalidad = c(
    "🔐 Sistema de Usuarios",
    "⭐ Sistema de Reseñas", 
    "🎭 Categorías/Géneros",
    "🌐 API REST",
    "🔍 Búsqueda Avanzada",
    "📖 Paginación",
    "📱 App Mobile",
    "☁️ Deploy Cloud"
  ),
  Prioridad = c("Alta", "Alta", "Media", "Media", "Baja", "Alta", "Baja", "Media"),
  Estimación = c("2 semanas", "3 semanas", "1 semana", "4 semanas", "2 semanas", "1 semana", "8 semanas", "1 semana"),
  Estado = c("🚧 En progreso", "📋 Planificado", "📋 Planificado", "💡 Idea", "💡 Idea", "📋 Planificado", "💡 Idea", "📋 Planificado")
)

datatable(roadmap_data, 
          options = list(pageLength = 10),
          caption = "Roadmap de Desarrollo")
```

### Integraciones Recomendadas

- **TMDB API**: Para datos automáticos de películas
- **Cloudinary**: Almacenamiento y optimización de imágenes en la nube  
- **Redis**: Sistema de cache para mejor rendimiento
- **Celery**: Procesamiento de tareas en segundo plano
- **Elasticsearch**: Búsqueda avanzada y rápida
- **Docker**: Containerización para deploy consistente

## 🐛 Guía de Resolución de Problemas

### Problemas Comunes y Soluciones

```{r troubleshooting, echo=FALSE}
issues_data <- data.frame(
  Problema = c(
    "Imágenes no se muestran",
    "Migraciones fallan",
    "Error 500 en admin",
    "Static files no cargan",
    "Database locked"
  ),
  Causa = c(
    "Directorio media no existe",
    "Conflictos en modelos",
    "Permisos insuficientes",
    "DEBUG=False sin collectstatic",
    "SQLite en uso por otro proceso"
  ),
  Solución = c(
    "mkdir -p media/movie/images/",
    "python manage.py migrate --fake",
    "Verificar permisos de archivos",
    "python manage.py collectstatic",
    "Reiniciar servidor desarrollo"
  )
)

kable(issues_data, format = "html", table.attr = 'class="table table-warning"')
```

### Comandos de Diagnóstico

```bash
# Verificar configuración
python manage.py check --deploy

# Ver logs en desarrollo
python manage.py runserver --verbosity=2

# Verificar migraciones
python manage.py showmigrations

# Limpiar cache de Python
find . -name "*.pyc" -delete
find . -name "__pycache__" -type d -exec rm -rf {} +

# Verificar dependencias
pip list
pip check
```

## 📞 Recursos y Soporte

### Documentación Útil

- **Django Official**: https://docs.djangoproject.com/
- **Django Tutorial**: https://docs.djangoproject.com/en/stable/intro/tutorial01/
- **Python.org**: https://www.python.org/
- **Pillow Docs**: https://pillow.readthedocs.io/

### Comunidad y Ayuda

- **Stack Overflow**: [django] tag
- **Django Discord**: Comunidad oficial
- **Reddit**: r/django
- **GitHub Issues**: Para reportar bugs del proyecto

---

<div class="alert alert-info" style="text-align: center; margin-top: 40px;">
<strong>📚 Documentación generada automáticamente</strong><br>
Versión: 1.0 | Última actualización: `r Sys.Date()` | 
<span class="badge">Django 5.2.1</span> <span class="badge">Python 3.8+</span>
</div>a una página de inicio con un formulario de búsqueda y una lista de resultados dinámicos.