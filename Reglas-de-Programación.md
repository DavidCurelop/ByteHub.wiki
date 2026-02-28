# Reglas de Arquitectura y Estructura del Proyecto

Estas reglas son obligatorias para mantener la **Clean Architecture**
y el principio de responsabilidad única.

## Modelos (Capa de Datos)

- **Lógica de Negocio:**  
  Aplicar el principio de *Fat Models, Skinny Views*.  
  La lógica que pertenezca al dominio debe estar en el modelo.

- **Relaciones Reversas:**  
  Toda `ForeignKey` o `ManyToManyField` debe definir un
  `related_name` explícito y semántico.  
  Ej: `comments` en lugar del valor por defecto `comment_set`.

- **Consultas Eficientes:**  
  Está prohibido generar consultas N+1.  
  Se debe usar `select_related` para llaves foráneas y
  `prefetch_related` para relaciones muchos a muchos.

- **Validación:**  
  Las reglas de integridad deben validarse en el método `clean()`
  del modelo.

## Controladores (Views)

- **Inyección de Dependencias:**  
  Las vistas no deben instanciar clases concretas de servicios
  externos directamente.  
  Se deben usar *Providers* o inyectar dependencias para facilitar
  las pruebas unitarias.

- **Responsabilidad Única:**  
  Una vista solo debe encargarse de procesar la petición del usuario
  y devolver una respuesta.  
  No debe contener consultas complejas a la base de datos sin procesar.

- **DRY (Don't Repeat Yourself):**  
  Si una lógica de filtrado se repite en varias vistas, debe moverse
  a un Manager personalizado en el modelo.

## Vistas (Templates)

- **Herencia de Plantillas:**  
  Todos los archivos de template deben iniciar con:  
  `{% extends 'base.html' %}`

- **Uso de Partials:**  
  Componentes reutilizables (headers, footers, cards) deben estar en  
  `templates/partials/` e incluirse con `{% include %}`.

- **Lógica en el Template:**  
  Está prohibido realizar lógica compleja.  
  Si el HTML requiere más de un `if` o `for` anidado, esa lógica debe
  procesarse en la vista o mediante un `template_tag`.

- **Formatos:**  
  Todos los archivos de visualización deben tener extensión `.html`.

## Rutas (URLs)

- **Espacios de Nombres:**  
  Cada aplicación de Django debe definir su `app_name` y sus rutas
  deben ser incluidas en el `urls.py` principal usando `namespace`.

- **Nombres de Ruta:**  
  Todas las rutas deben tener un atributo `name` único.  
  Ej:  
  `path('list/', ProductListView.as_view(), name='product-list')`

- **URLs Limpias:**  
  Las rutas deben ser descriptivas y en minúsculas.  
  Evitar parámetros innecesarios en la query string si pueden ir en
  el path.

## Despliegue y Entorno (Containers)

- **Dockerización:**  
  El proyecto debe contener un `Dockerfile` y un `docker-compose.yml`.  
  El código debe ser agnóstico al entorno (usar variables de entorno
  para la DB y `SECRET_KEY`).

- **Dependencias:**  
  Todas las librerías deben estar listadas en un archivo
  `requirements.txt` con sus versiones exactas.