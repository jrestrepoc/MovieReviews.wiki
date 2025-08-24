# 🎬 MovieReviews Django - Sistema de Reseñas de Películas

**Documentación del Sistema** | Fecha: 2025

---

## 📋 Descripción General del Sistema

> **🎯 Objetivo:** MovieReviews es una aplicación web desarrollada en Django para gestionar y visualizar información sobre películas. El sistema permite buscar, listar y administrar películas con sus respectivos detalles e imágenes de manera eficiente y escalable.

---

## 🌟 Características Principales

| Característica | Descripción | Estado |
|---|---|---|
| 🎬 **Gestión de Películas** | CRUD completo con validaciones | ✅ Completo |
| 🔍 **Búsqueda Integrada** | Búsqueda en tiempo real insensible a mayúsculas | ✅ Completo |
| 📸 **Sistema de Imágenes** | Upload y visualización de posters optimizada | ✅ Completo |
| ⚙️ **Panel Administrativo** | Panel Django admin personalizable | ✅ Completo |
| 💾 **Base de Datos SQLite** | Almacenamiento local eficiente | ✅ Completo |
| 🚀 **API Ready** | Estructura preparada para APIs REST | 🚧 Pendiente |

---

## 🏗️ Arquitectura del Proyecto

> **💡 Estructura Modular:** El proyecto sigue las mejores prácticas de Django con separación clara de responsabilidades.

```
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

---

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

### Estructura del Modelo Movie

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | BigAutoField | PK, Auto | Identificador único |
| `title` | CharField(100) | NOT NULL | Título película |
| `description` | TextField | Opcional | Sinopsis completa |
| `image` | ImageField | Upload to media/ | Archivo de imagen |

---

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

---

## ⚙️ Configuración del Sistema

> **⚠️ Importante:** Estas configuraciones son para desarrollo. En producción debes ajustar DEBUG, SECRET_KEY y ALLOWED_HOSTS.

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

# Configuración regional
LANGUAGE_CODE = 'es-es'
TIME_ZONE = 'America/Bogota'
USE_I18N = True
USE_TZ = True
```

---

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

---

## 🚀 Guía de Instalación

### 1. Requisitos Previos

| Componente | Versión | Propósito |
|---|---|---|
| **Python** | 3.8+ | Lenguaje base |
| **Django** | 5.2.1+ | Framework web |
| **Pillow** | Latest | Procesamiento imágenes |
| **Sistema Operativo** | Windows/macOS/Linux | Compatibilidad |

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

**✅ Verificación exitosa si:**
- El servidor se ejecuta en http://127.0.0.1:8000/
- Puedes acceder al admin en http://127.0.0.1:8000/admin/
- No hay errores en la consola
- Los directorios media/ están creados

---

## 🔍 Sistema de Búsqueda

### Ejemplos de Búsqueda

| URL | Descripción | Resultado |
|---|---|---|
| `/` | Muestra todas las películas | Lista completa |
| `/?searchMovie=avatar` | Busca películas con 'avatar' en el título | Filtro aplicado |
| `/?searchMovie=STAR` | Búsqueda insensible a mayúsculas | Filtro aplicado |
| `/?searchMovie=the` | Encuentra títulos que contengan 'the' | Filtro aplicado |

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

---

## 📊 Migraciones de Base de Datos

### Historial de Migraciones

| Migración | Fecha | Cambios | Estado |
|---|---|---|---|
| `0001_initial` | Inicial | Creación modelo Movie básico | ✅ Aplicada |
| `0002_movie_image` | V1.1 | Adición campo image | ✅ Aplicada |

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
                upload_to='movie/images/'
            ),
        ),
    ]
```

---

## 🛠️ Comandos Útiles para Desarrollo

### Comandos Django Esenciales

```bash
# 🔄 Gestión de Migraciones
python manage.py makemigrations          # Crear nuevas migraciones
python manage.py migrate                 # Aplicar migraciones pendientes
python manage.py showmigrations          # Ver estado de migraciones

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

# 📁 Archivos Estáticos
python manage.py collectstatic          # Recopilar archivos estáticos
python manage.py findstatic archivo.css # Buscar archivo estático

# 🔍 Información del Sistema
python manage.py check                  # Verificar configuración
python manage.py diffsettings           # Ver configuraciones modificadas
```

---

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

---

## 🔒 Configuración de Seguridad

> **⚠️ Configuración de Producción:** Las siguientes configuraciones son CRÍTICAS para un entorno productivo.

### Settings de Producción

```python
# settings/production.py
import os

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

# Seguridad HTTPS
SECURE_SSL_REDIRECT = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
```

---

## 📈 Roadmap y Mejoras Futuras

### Mejoras Planificadas

| Funcionalidad | Prioridad | Estimación | Estado |
|---|---|---|---|
| 🔐 **Sistema de Usuarios** | Alta | 2 semanas | 🚧 En progreso |
| ⭐ **Sistema de Reseñas** | Alta | 3 semanas | 📋 Planificado |
| 🎭 **Categorías/Géneros** | Media | 1 semana | 📋 Planificado |
| 🌐 **API REST** | Media | 4 semanas | 💡 Idea |
| 🔍 **Búsqueda Avanzada** | Baja | 2 semanas | 💡 Idea |
| 📖 **Paginación** | Alta | 1 semana | 📋 Planificado |

### Integraciones Recomendadas

- **TMDB API**: Para datos automáticos de películas
- **Cloudinary**: Almacenamiento y optimización de imágenes en la nube  
- **Redis**: Sistema de cache para mejor rendimiento
- **Celery**: Procesamiento de tareas en segundo plano
- **Elasticsearch**: Búsqueda avanzada y rápida
- **Docker**: Containerización para deploy consistente

---

## 🐛 Guía de Resolución de Problemas

### Problemas Comunes y Soluciones

| Problema | Causa | Solución |
|---|---|---|
| **Imágenes no se muestran** | Directorio media no existe | `mkdir -p media/movie/images/` |
| **Migraciones fallan** | Conflictos en modelos | `python manage.py migrate --fake` |
| **Error 500 en admin** | Permisos insuficientes | Verificar permisos de archivos |
| **Static files no cargan** | DEBUG=False sin collectstatic | `python manage.py collectstatic` |
| **Database locked** | SQLite en uso por otro proceso | Reiniciar servidor desarrollo |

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
```

---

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

**📚 Documentación del Proyecto MovieReviews Django**  
**Versión:** 1.0 | **Tecnologías:** Django 5.2.1, Python 3.8+