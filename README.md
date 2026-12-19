# lotus-web

Página web pública de Lotus Blossom Cleaners (lotusblossomcleaners.com).

- `index.html`: toda la página en un solo archivo (inicio, servicios, reservas, historia, contacto, preguntas y políticas, con rutas `#services`, `#book`, etc.). Viene del borrador "Lotus Blossom website" del 14-dic-2026.
- El formulario de reserva envía cada pedido a Lotus OS (Supabase) con la función `enviar_solicitud` (migración 034 del repo lotus-os). La clave del archivo es la pública (publishable): la base solo le permite llamar a esa función, no leer nada. Los pedidos aparecen en Lotus OS → "Solicitudes web".
- Los datos que no tienen columna propia (tipo de casa, cuartos, mascotas, productos, forma de pago, código del portón, estacionamiento, instrucciones de entrada, aceptación de mensajes de texto) llegan juntos en el campo de mensaje.
- Todavía no se cobra el depósito de $20 en la página: Laura confirma el precio y manda el enlace de pago.

Publicación prevista: GitHub Pages con el dominio lotusblossomcleaners.com (DNS en Hostinger). No está publicada todavía.
