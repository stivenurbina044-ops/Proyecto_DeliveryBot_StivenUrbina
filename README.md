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

