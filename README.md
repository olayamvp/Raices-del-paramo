# Raíces del Páramo · Pedidos

Primera versión de una herramienta de pedidos para una cooperativa de 12 mujeres productoras de conservas y mermeladas en Boyacá.

## Qué hace

- **Hacer pedido:** formulario simple para restaurantes y tiendas (producto, cantidad, día, envío o recoge).
- **Pedidos:** tablero de un clic por paso: *Por empacar → Por enviar → Enviados*. Un pedido solo se puede empacar cuando todo lo que lleva ya fue producido.
- **Qué producir:** lista por producto de los pedidos que todavía no se han producido. Cada pedido se marca como producido, así lo que llega en la tarde no se mezcla con lo que ya se hizo en la mañana.

## Cómo usarlo

Es un solo archivo, `index.html`, sin dependencias. Ábrelo en el navegador o publícalo con GitHub Pages (Settings → Pages → rama `main`, carpeta `/root`).

Los datos de ejemplo vienen del caso. Los pedidos se guardan en el navegador (`localStorage`), por lo que esta versión es una demo de un solo dispositivo.

## Próximos pasos

1. Base de datos compartida (Airtable, Google Sheets o Supabase) para que clientes y cooperativa vean los mismos pedidos.
2. Leer los mensajes de WhatsApp de los clientes y convertirlos en pedidos para revisar.
3. Enviar por WhatsApp la confirmación y el aviso «ya salió».
4. Si el volumen crece (pagos en línea, inventario, muchos clientes), evaluar Shopify para la tienda y conectar sus pedidos a este tablero de producción.
