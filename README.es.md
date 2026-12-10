# CRM Core

> [English version](README.md)

Un CRM de marca blanca para empresas B2B con comerciales en la calle. Cubre todo el ciclo, de la
oportunidad a la factura: clientes, planificación de visitas con la ruta del día en un mapa,
presupuestos, pedidos y facturas importados del ERP de la empresa, presupuesto anual y seguimiento de
ventas por comercial, gastos de viaje, fichajes del equipo y mensajería interna en tiempo real.

Nació como un CRM a medida para un distribuidor de equipamiento de laboratorio y después se convirtió en
un producto genérico. La marca, la integración con el ERP y las reglas de clasificación de productos son
configuración, y la interfaz funciona en español e inglés.

![Recorrido por la demo](screenshots/demo-tour.gif)

## Demo en vivo

**<https://crm-core-demo-latest.onrender.com>**

| Entra como | Email | Contraseña |
|---|---|---|
| Administrador: toda la empresa, aprobaciones, objetivos | `admin@demo.example.com` | `Demo-Pass-2026!` |
| Comercial: Ana Martín, sus clientes y su ruta de hoy | `comercial1@demo.example.com` | `Demo-Pass-2026!` |

- **La primera carga puede tardar uno o dos minutos.** La demo está en un servidor gratuito que se
  duerme cuando nadie la usa.
- La empresa y todos sus datos son ficticios: puedes crear, editar y borrar. Los datos se restablecen
  cada 6 horas.
- Las cuentas son compartidas y están protegidas: no se puede cambiar su contraseña, email ni estado, y
  los emails no se envían de verdad.
- El idioma se cambia desde la cabecera.

## Capturas

| | |
|---|---|
| ![Ruta del día](screenshots/day-route.png) **Ruta del día.** Las visitas de un comercial en el mapa, con el orden sugerido y los clientes cercanos. | ![Clientes](screenshots/customers.png) **Clientes.** Directorio con niveles por facturación, divisiones, contactos e importación/exportación Excel. |
| ![Presupuesto anual](screenshots/annual-budget.png) **Presupuesto anual.** Unidades y precio medio por marca, repartidos por sector. | ![Seguimiento de ventas](screenshots/sales-tracking.png) **Seguimiento de ventas.** Ventas reales frente al objetivo, por comercial y mes. |
| ![Gastos](screenshots/expenses.png) **Gastos comerciales.** Kilometraje, peajes y dietas vinculados a visitas, con aprobación. | ![Modo oscuro](screenshots/analytics-dark.png) **Modo oscuro.** Sigue la preferencia del sistema o la elige cada usuario. |

## Funcionalidades

- **Ventas:** oportunidades con paso de aprobación antes de convertirse en clientes, directorio de
  clientes con contactos y departamentos, presupuestos y solicitudes de oferta (el comercial la pide y
  el administrador pone el precio), pedidos, proformas y facturas con PDF y envío por email, abonos.
- **Trabajo de campo:** calendario de visitas, planificación masiva por zona, ruta del día en un mapa
  con orden sugerido, informes de visitas en PDF y Excel, gastos de viaje con justificante y aprobación.
- **Objetivos:** presupuesto anual por marca y sector, seguimiento mensual de ventas por comercial,
  seguimiento de presupuestos, analíticas por comercial, cliente y periodo.
- **Catálogo:** productos con precios de varios proveedores, stock, fichas técnicas y documentos,
  proveedores y red de distribuidores.
- **Equipo:** fichajes (entrada, salida y pausas), ausencias con aprobación, roles y permisos por
  usuario.
- **Comunicación:** chat interno y avisos por WebSockets, preferencias de notificación, centro de ayuda
  con manual de usuario y tickets de soporte, y servicio de email con plantillas, claves de API y cuotas.
- **En todas partes:** búsqueda global (Ctrl+K), importación de Excel con vista previa que evita
  duplicados, modo oscuro, español e inglés.

## Cómo está construido

```mermaid
flowchart LR
    SPA["SPA Angular"] -->|"REST + JWT"| API["Django + DRF<br/>(Daphne, ASGI)"]
    SPA <-->|WebSockets| API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    Worker["Celery worker + beat"] --> Redis
    Worker --> DB
    ERP["Exportaciones Excel del ERP"] -.->|"importación con vista previa"| API
```

| Capa | Tecnología |
|---|---|
| Frontend | Angular 22 (componentes standalone, signals), TypeScript, FullCalendar, Leaflet, Vitest |
| Backend | Python 3.13, Django 6, Django REST Framework, Simple JWT, Channels y Daphne, admin Unfold |
| Tareas | Celery (worker y beat), Redis como broker, caché y capa de canales |
| Documentos | WeasyPrint (PDF), openpyxl (Excel) |
| Datos | PostgreSQL en producción, SQLite en desarrollo y en la demo |
| Entrega | Docker Compose con nginx delante, GitHub Actions |
| Calidad | Unos 400 tests de backend y 220 tests unitarios de frontend; el lint y los tests de frontend se ejecutan en CI antes de cada despliegue |

Algunas decisiones a destacar:

- **Multiempresa desde el diseño.** Cada registro pertenece a una empresa y cada consulta se limita a
  ella. Dentro de una empresa, cada comercial solo ve los clientes de sus zonas.
- **Marca blanca.** El nombre, los logos y el email de soporte salen de la configuración. La SPA los
  pide a la API al arrancar, así que una misma build sirve para cualquier marca. El admin, los emails y
  los PDF usan la misma configuración.
- **El ERP es un adaptador.** Pedidos, facturas y datos maestros se importan de las exportaciones Excel
  del ERP. Lo que cambia de un ERP a otro (nombres de columnas, códigos) vive en una clase adaptadora
  que se elige por configuración.
- **Las reglas de clasificación son presets.** Cada producto recibe un concepto y cada cliente un
  sector a partir de un conjunto de reglas. Otro negocio solo necesita su propio preset.
- **Traducción sin librería.** El frontend usa el texto en español como clave, un diccionario por
  idioma, un pipe `| t` y una función `t()`. Un script lista los textos sin traducir. El backend usa
  gettext de Django y responde en el idioma de la petición.
- **Una demo que no cuesta nada.** La demo pública es un único contenedor (nginx, Daphne y SQLite, sin
  Redis ni workers) en una instancia gratuita. Arranca en unos 40 segundos con una décima de CPU, carga
  datos de ejemplo con fechas relativas a hoy y protege las cuentas compartidas.

## Código fuente

El código es privado. Si estás valorando mi trabajo y quieres verlo, escríbeme y te doy acceso.

© Todos los derechos reservados.
