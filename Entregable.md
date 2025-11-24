# Entregable.

## Logo de equipo.
<img width="1024" height="1024" alt="silhouette11" src="https://github.com/user-attachments/assets/ac84e0ca-0f2b-4f90-9d77-d4376c4f4f72" />

## Modelo verbal definitivo.
El proyecto consiste en una plataforma de comercio electrónico especializada en moda y ropa, orientada a brindar una experiencia de usuario intuitiva, personalizada y eficiente. Los usuarios podrán registrarse, explorar el catálogo por categorías, añadir productos al carrito, generar pedidos y completar un proceso de pago simulado. El sistema se desarrollará con diseño orientado a objetos sobre una arquitectura robusta y escalable (patrón MVT con Django), garantizando mantenibilidad y crecimiento futuro.

### Alcance (versión inicial).
- Módulos incluidos: autenticación y gestión de usuarios; catálogo y categorías; carrito de compras; checkout con generación de pedido y pago simulado; historial de pedidos; panel de administración para inventario (altas, bajas, precios, stock).

- Secciones: interfaz de usuario final (navegación y compra) y administrador (backoffice de inventario y pedidos) con control de acceso por roles.

- Datos y persistencia: base de datos SQLite3; uso de migraciones para la evolución del modelo de datos.

- Seguridad y buenas prácticas: sesiones y autorización; organización por apps; principios DRY/ETC.

## Actores.
- Visitante: navega el catálogo y categorías.

- Usuario registrado (cliente): gestiona cuenta, crea carrito, realiza pedidos, consulta historial.

- Administrador: gestiona inventario (productos, categorías, precios, stock) y revisa pedidos.

## Beneficios esperados.
- Para el usuario: navegación clara y rápida, proceso de compra simple y confiable, histórico de compras.

- Para el equipo: control centralizado de inventario y pedidos, base técnica escalable, separación de responsabilidades (front/admin), reducción de errores operativos y facilidades para a futuro extender a pagos reales e integraciones futuras.

## Diagrama
![Imagen de WhatsApp 2025-08-28 a las 17 45 46_287100e7](https://github.com/user-attachments/assets/9568abc7-f752-489f-93c1-e9f64d34aada)

## Diagrama de arquitectura MVT.
<img width="787" height="547" alt="Screenshot 2025-11-23 at 10 35 06 PM" src="https://github.com/user-attachments/assets/f8c7cf38-5005-43b4-9587-02e9791a0040" />


