☕ DeliveryBot - Sistema de Pedidos Cafetería

Automatización de pedidos para cafeterías institucionales (oficinas, universidades, centros de trabajo) construida sobre n8n, usando Telegram como interfaz conversacional y Google Sheets como base de datos.

📌 Problema que resuelve

En entornos institucionales, la gestión manual de pedidos de cafetería genera filas largas, errores en la toma de pedidos y falta de visibilidad tanto para el personal de cocina como para los usuarios finales. DeliveryBot digitaliza todo el proceso: desde la exploración del menú hasta la entrega, con notificaciones en tiempo real y reportes automáticos para la administración.

🎯 Objetivos
Implementar un sistema de pedidos digital mediante una interfaz conversacional en Telegram.
Automatizar el cálculo de totales y la generación de números de orden únicos.
Gestionar el ciclo de vida del pedido a través de estados dinámicos (Recibido → Preparación → En camino → Entregado).
Centralizar el inventario y menú en Google Sheets para actualización fácil por parte del administrador.
Generar reportes diarios de ventas y métricas de productos más vendidos.
Optimizar la comunicación entre cocina y cliente mediante notificaciones push automáticas.
🧩 Arquitectura del sistema
Telegram (Usuario) ──▶ n8n (motor de automatización) ──▶ Google Sheets (base de datos)
       ▲                                                          │
       └──────────────── Notificaciones push ◀───────────────────┘
Interfaz de Usuario (Telegram)
Menú digital: navegación por categorías (Bebidas, Comidas, Snacks).
Carrito de compras: selección de productos y cantidades.
Historial y estado: consulta de órdenes pasadas y seguimiento en tiempo real.
Motor de procesamiento (n8n)
Validador de Stock: verifica disponibilidad antes de confirmar el pedido.
Calculador de Precios: suma los productos del carrito y genera el total.
Gestor de Estados: permite a cocina/administración actualizar el estado del pedido y notifica automáticamente al cliente.
Modelo de datos (Google Sheets — DeliveryBot_DB)
Hoja	Columnas
MENU	id_producto, nombre, descripcion, precio, categoria, stock
PEDIDOS	id_pedido, id_usuario, detalles_pedido, total_pago, estado, fecha, hora
USUARIOS	telegram_id, nombre_completo, departamento/oficina, puntos_lealtad
SESSIONS	telegram_id, pantalla_actual, carrito_temporal, ultimo_cambio
🔄 Flujo "Realizar Pedido"
Explorar Menú — el bot presenta botones con categorías.
Selección — el usuario elige producto y cantidad.
Confirmación de Carrito — el bot muestra el resumen y el total.
Procesamiento — se genera el id_pedido, se descuenta el stock y se registra en PEDIDOS.
Notificación de Cocina — el bot avisa al personal encargado del nuevo pedido, con botones para cambiar su estado.
🔔 Gestor de Estados

Cocina recibe el pedido con tres botones inline (Preparación, En camino, Entregado). Al presionar uno:

Se identifica el pedido y el nuevo estado (Parsear Cambio de Estado).
Se actualiza la columna estado en la hoja PEDIDOS.
Se recupera el id_usuario del pedido (Obtener Pedido Actualizado).
Se notifica automáticamente al cliente por Telegram con el nuevo estado.
Se confirma a cocina que la actualización se guardó correctamente.
📊 Reportes automáticos

Todos los días a las 22:00 (Cron: Reporte Diario), el sistema calcula y envía al administrador:

Total de pedidos del día.
Total vendido.
Producto estrella (más vendido).
Hora pico de pedidos.
🚀 Instalación y configuración
Requisitos previos
Cuenta de n8n (self-hosted o n8n.cloud).
Bot de Telegram creado con @BotFather (token de API).
Cuenta de Google con acceso a Google Sheets y credenciales OAuth2 configuradas en n8n.
Copia de la hoja de cálculo DeliveryBot_DB con las 4 hojas descritas arriba.
Pasos
Clona este repositorio:
bash
   git clone https://github.com/stivenurbina044-ops/Proyecto_DeliveryBot_StivenUrbina
En n8n, ve a Workflows → Import from File y selecciona DeliveryBot_con_Gestor_de_Estados.json.
Configura las credenciales:
Telegram account (token del bot).
Google Sheets account (OAuth2).
Reemplaza en los nodos correspondientes:
El documentId de Google Sheets por el de tu propia copia de DeliveryBot_DB.
El chat_id fijo de cocina y de administrador (nodos Notificar Cocina: Nuevo Pedido1 y Enviar Reporte a Administrador1) por los IDs reales de tus chats/grupos de Telegram.
Activa el workflow (toggle Active).
Prueba enviando /start a tu bot en Telegram.
📁 Contenido del repositorio
├── README.md
├── DeliveryBot_con_Gestor_de_Estados.json   # Workflow completo de n8n
└── docs/
    └── (capturas, diagramas, evidencias de prueba)

### Update: Examen [#1]

El administrador necesita saber qué categorías (Bebidas, Comidas, Snacks) generan más ingresos en el día, sin tener que revisar pedido por pedido en la hoja `PEDIDOS`.

### Lógica implementada

**1. Reporte automático (ya existía, se corrigió y quedó activo)**
- `Cron: Reporte Diario (10pm)1` (Schedule Trigger, cron `0 22 * * *`) dispara todos los días a las 10:00 p.m.
- `Obtener Pedidos del Día1` lee la hoja `PEDIDOS` completa.
- `Calcular Métricas del Día1` (nodo Code) filtra los pedidos de la fecha actual, recorre el array `detalles_pedido` de cada uno y **suma los montos agrupados por categoría** (`Bebidas`, `Comidas`, `Snacks`), además del total del día.
- `Enviar Reporte a Administrador1` envía el mensaje ya formateado al chat fijo del administrador.

**2. Reporte bajo demanda (nuevo, oculto en el bot)**
Se agregó el comando de texto oculto `/reportecategorias` (no aparece en ningún botón del menú, solo funciona si el admin lo escribe directamente):

- `Switch1` gana una nueva regla: si `text` empieza con `/reportecategorias`, enruta hacia el flujo de reporte.
- `Verificar Admin (Reporte)1` (Code) compara el `telegram_id` de quien escribió contra el `ADMIN_TELEGRAM_ID` fijo — mismo patrón ya usado en la gestión de stock.
- `Es Admin? (Reporte)1` (IF): si no es el admin, responde `🚫 No tienes permiso para ver el reporte de ventas.` vía `Notificar No Autorizado (Reporte)1` y corta el flujo.
- Si es admin: `Obtener Pedidos del Día (OnDemand)1` → `Calcular Métricas del Día (OnDemand)1` (misma lógica de agregación por categoría, reutilizada) → `Enviar Reporte Bajo Demanda1`, que responde **en el mismo chat de quien pidió el reporte** (no al chat fijo), usando el `chat_id` capturado en `Normalizar Entrada1`.

### Bugs corregidos en el flujo existente
1. **Categoría no viajaba con el pedido**: `Validador de Stock1` armaba `detalle_pedido` sin el campo `categoria`, así que al momento de generar el reporte todos los montos caían en "Otros". Se agregó `categoria: producto.categoria` (tomado de la hoja `MENU`) a cada línea del detalle.
2. **Normalización de mayúsculas**: la columna `categoria` en `MENU` se guarda en mayúsculas (`BEBIDAS`, `COMIDAS`, `SNACKS`), pero el acumulador usaba claves capitalizadas (`Bebidas`, etc.). Se agregó un mapa de normalización en `Calcular Métricas del Día1` para que ambos formatos coincidan.
3. **Mensaje de Telegram no coincidía con el formato pedido**: el nodo `Enviar Reporte a Administrador1` tenía un texto propio (con emojis distintos y "Sancks" mal escrito) en vez de usar `mensaje_telegram`, que ya lo generaba el nodo Code con el formato exacto del enunciado. Se corrigió para que use `{{ $json.mensaje_telegram }}` con `parse_mode: Markdown`.

### Formato del mensaje final (idéntico en ambos flujos)
```
📊 Resumen de Ventas por Categoría
----------------------------
🥤 Bebidas: $[Monto]
🍔 Comidas: $[Monto]
🍫 Snacks: $[Monto]
💰 TOTAL DÍA: $[Suma_Total]
```
![alt text](image.png)
### Nodos nuevos agregados
| Nodo | Tipo | Función |
|---|---|---|
| `Verificar Admin (Reporte)1` | Code | Valida `telegram_id` contra el admin fijo |
| `Es Admin? (Reporte)1` | IF | Bifurca autorizado / no autorizado |
| `Notificar No Autorizado (Reporte)1` | Telegram | Mensaje de rechazo |
| `Obtener Pedidos del Día (OnDemand)1` | Google Sheets | Lee `PEDIDOS` bajo demanda |
| `Calcular Métricas del Día (OnDemand)1` | Code | Agrupa por categoría (misma lógica que el reporte automático) |
| `Enviar Reporte Bajo Demanda1` | Telegram | Responde al chat de quien solicitó el reporte |

### Cómo probarlo
1. Como admin, escribe `/reportecategorias` en el chat del bot → debe llegar el resumen formateado.
2. Como usuario no-admin, escribe `/reportecategorias` → debe llegar el mensaje de "no tienes permiso".
3. Espera al cron de las 10:00 p.m. El admin fijo debe recibir el mismo formato de reporte automáticamente.
![alt text](image.png)

![alt text](image-1.png)

📈 Resultados esperados
Cero pérdida de pedidos gracias al registro automático en la nube.
Reducción de tiempos de espera al permitir pedidos anticipados.
Transparencia total: el usuario sabe en qué fase está su pedido.
Inteligencia de negocio: reporte diario con ventas, producto estrella y hora pico.
⚠️ Limitaciones conocidas / próximos pasos
La hoja USUARIOS (nombre completo, departamento, puntos de lealtad) aún no está integrada al flujo.
No se aplican impuestos ni descuentos en el cálculo de totales.
La selección de cantidad de producto es incremental (+1 por toque); no hay editor de cantidades ni opción de quitar un ítem del carrito.
Los chat_id de cocina y administrador están fijos en el workflow; se recomienda moverlos a una hoja de configuración.
🛠️ Tecnologías utilizadas
n8n — motor de automatización low-code.
Telegram Bot API — interfaz conversacional.
Google Sheets API — base de datos.
👤 Autor

<Garcia, Stiven> — Proyecto académico de automatización con n8n.

