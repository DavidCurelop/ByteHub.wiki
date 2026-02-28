# Guía de Estilo de Programación

Este documento define el estándar de escritura de código para garantizar
que el proyecto sea legible y mantenible por cualquier miembro del equipo.

## Estándares Generales

- **Lenguaje:**  
  El código (nombres de variables, funciones, clases) debe escribirse en
  Inglés. Los comentarios pueden ser en Español si facilitan la explicación
  de lógica compleja.

  La pagina debe poder ser visualizada tanto en inglés como en español, 
  dependiendo del idioma del navegador.

- **Formato de Archivo:**  
  Usar codificación UTF-8.

- **Indentación:**  
  Utilizar 4 espacios por nivel. No usar tabulaciones (Tabs).

- **Longitud de Línea:**  
  Máximo 79 caracteres para código y 72 para bloques de texto/docstrings.

## Nombramiento (Naming Conventions)

- **Clases:**  
  PascalCase  
  Ej: `ProductCatalog`, `UserProfile`

- **Funciones y Variables:**  
  snake_case  
  Ej: `calculate_total()`, `user_id`

- **Constantes:**  
  SCREAMING_SNAKE_CASE  
  Ej: `MAX_PAGINATION_LIMIT`

- **Modelos de Django:**  
  Siempre en singular  
  Ej: `Product`, no `Products`

## Reglas de Git y Commits  
*(Basado en CONTRIBUTING.md)*

Se debe seguir el estándar de **Conventional Commits**:

- `feat:` Nueva funcionalidad.
- `fix:` Corrección de un error.
- `docs:` Cambios en documentación.
- `refactor:` Cambio de código que no corrige errores ni añade funciones.