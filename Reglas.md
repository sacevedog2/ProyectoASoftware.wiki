# Reglas de programación.

Estas reglas complementan la guía de estilo (PEP 8 + Django Coding Style).  
Su objetivo es establecer **normas prácticas de implementación** en el proyecto para garantizar consistencia, mantenibilidad y calidad del código.

---

## 1. Reglas para controladores (views / lógica de negocio)
- No mezclar lógica de negocio con presentación.
- Usar **Class-Based Views (CBV)** siempre que sea posible.  
- No repetir código entre controladores: extraer funciones a `services/` o `utils/`.  
- Toda vista debe retornar un `HttpResponse`, `JsonResponse` o redirección clara.  
- Manejar errores con try/except específicos. 
- Controladores deben validar permisos de acceso según el rol (usuario final o administrador).  

---

## 2. Reglas para modelos
- Cada modelo debe implementar `__str__()` para su representación legible.  
- Añadir `Meta.ordering` por defecto en modelos listables.  
- Las validaciones complejas deben colocarse en `clean()` o en servicios externos, **no** en las vistas.  
- Relaciones deben declarar `related_name` de forma explícita (`orders`, `products`, etc.).  
- No incluir lógica de presentación en modelos (ej: formateo HTML).  
- Usar `TextChoices` o `IntegerChoices` para valores enumerados.  

---

## 3. Reglas para vistas (templates + lógica de renderizado)
- Cada vista debe extender de `base.html` para mantener consistencia visual.  
- Evitar vistas con queries pesadas; usar `select_related` o `prefetch_related` para optimizar.   
- Incluir autenticación obligatoria en vistas de pasarela de pago y carrito (`@login_required` o permisos).  

---

## 4. Reglas para rutas (urls)
- Toda ruta debe tener un nombre (`name="..."`).
- Usar prefijos de app (`catalog:product_detail`, `orders:checkout`) para evitar conflictos.  
- No incluir lógica en los `urls.py`, solo mapping a vistas.  
- Agrupar rutas relacionadas en archivos de cada app (`catalog/urls.py`, `orders/urls.py`).  

---

## 5. Reglas para templates
- Todo template debe extender `base.html` e incluir los bloques `title` y `content`.  
- Evitar duplicación de código: usar `{% include %}` para fragmentos comunes (navbar, footer, formularios).   
- Formularios deben usar `{{ form.as_p }}` o widgets personalizados, nunca HTML “quemado” sin validación.  
- No acceder a variables sensibles directamente desde templates; pasar solo lo necesario en el `context`.  

---

## 6. Principios globales aplicables
- Aplicar **DRY (Don’t Repeat Yourself)**: no duplicar código.  
- Aplicar **ETC (Easy to Change)**: el código debe ser fácil de modificar sin romper otras partes.  
- Documentar cambios relevantes con comentarios o docstrings.  
- Commits deben ser descriptivos.
