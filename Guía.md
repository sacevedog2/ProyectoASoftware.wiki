# Guía de estilo de programación
Para este proyecto utilizaremos 2 guías de estilos. **PEP8** que es el estándar oficial para formato y estilo (nombres, sangrías, imports, líneas, etc.) y **Django Coding Style (oficial)** que establece convenciones específicas para proyectos Django (nombres de apps, modelos, tests, etc.).

---

## PEP 8.
### Formato y estructura
- **Indentación:** 4 espacios (no tabs).  
- **Largo de línea:** máximo **79 caracteres**.  
- **Espacios en blanco:**  
  - Una línea en blanco entre bloques internos.  
  - **Dos líneas en blanco** entre clases y funciones top-level.  
  - Espacios alrededor de operadores: `a + b`, no `a+b`.  
  - Sin espacio antes de `, ; :`.  
  - En llamadas a funciones, usar `x=1`, no `x = 1`.

- **Imports:** al inicio del archivo, ordenados así:  
  1. Librerías estándar de Python  
  2. Librerías de terceros  
  3. Módulos locales del proyecto  

### Nombres
- **Archivos/módulos:** `snake_case.py`  
- **Clases:** `PascalCase` (ejemplo: `ProductDetailView`)  
- **Funciones y variables:** `snake_case`  
- **Constantes:** `UPPER_CASE`  
- **Privados internos:** prefijo `_` (ejemplo: `_build_context()`)

### Comentarios y docstrings
- Comentarios **claros y actualizados**.  
- Docstrings en **clases, funciones y métodos públicos**.  

---

## Django Coding Style

### Estructura de apps
- Crear apps pequeñas y cohesivas:  
  `users/`, `catalog/`, `cart/`, `orders/`, `payments/`, `inventory/`, `core/`.  
- Dentro de cada app: `models.py`, `views.py`, `urls.py`, `forms.py`, `admin.py`, `templates/<app>/`.

### Modelos
- **Nombre de clase en singular** (`Product`, `OrderItem`).   
- Relaciones: definir `relations` claro y explícito.  

### Migraciones
- Generar con `makemigrations`.
' No editar a mano.

### Templates
- Ubicar en `app/templates/app/`.
- Extender siempre de `base.html`.
- Mantener la lógica fuera de los templates.
- Incluir al menos los bloques: `block title` y `block content`.

