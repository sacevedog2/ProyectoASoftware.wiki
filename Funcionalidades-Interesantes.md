 ## 1. Sistema de Tracking de Estados de Pedidos con Interfaz Visual

Sistema de 6 estados para que el usuario pueda hacer seguimiento de sus pedidos con colores e iconos dinámicos, y panel de administración para cambiar los estados.
### Implementación

1. Los estados se definen como atributo del modelo Pedido en el archivo models.py de la app orders desde la línea 9
2. Desde la línea 35 del mismo archivo, se encuentran las funciones que devuelven el color y el icono del estado.
3. Y la función que permite al administrador cambiar el estado del pedido se encuentra en la misma app en el archivo views.py desde la línea 54.
----
## 2.  Generación Automática de Facturas PDF

 Sistema que genera facturas en PDF con detalles completos del pedido, utilizando ReportLab para crear los documentos.

### Implementación
1. En el archivo pdf_utils.py dentro del directorio services de la app order.
2. Y es utilizada en el archivo views.py desde la línea 30.
---

## 3. Sistema de Recomendaciones Personalizadas Basado en Historial

 Sistema inteligente que recomienda productos basándose en el historial de búsquedas del usuario, excluyendo productos ya comprados.

# Implementación
1. En el archivo recommendations.py dentro del directorio services de la app catalog.
2. Utiliza además el modelo HistorialBusqueda que está en el archivo models_historial.py.
3. Las busquedas del usuario se registran desde la línea 27 del archivo views.py de la misma app. 
4. Las recomendaciones son manejadas en el archivo views.py desde la línea 45.

## 4. Sistema de Ranking de Productos Más Vendidos

Sistema de análisis de ventas que identifica y muestra los productos más populares basándose en datos reales de pedidos completados.

# Implementación
1. En el archivo ranking.py que se encuentra en el directorio services de la app catalog.


