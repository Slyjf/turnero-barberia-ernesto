# Turnero · Barbería Cuscatlán

App web de citas para una barbería, hecha en un solo archivo `index.html` con HTML, CSS y JavaScript puro (sin frameworks). Los datos se guardan en el navegador con `localStorage`.

## Qué hace

- **Configuración:** nombre del negocio, horario por día (o cerrado), intervalo de 15 o 30 minutos, moneda (USD por defecto) y prefijo telefónico (+503).
- **Servicios y profesionales:** servicios con duración y precio; barberos con color y días de trabajo.
- **Agenda:** vista de día con una columna por barbero y vista de semana; las citas se ven con el color de cada barbero. Tocar un hueco libre abre una cita a esa hora.
- **Nueva cita:** cliente, teléfono con prefijo, servicio, profesional, fecha y hora. Solo se ofrecen horas donde cabe el servicio completo.
- **Estados:** pendiente, confirmada, atendida, no vino y cancelada.
- **Clientes:** la ficha se crea sola al reservar, con historial de visitas, y hay una lista "para recuperar" (más de 30 días sin venir).
- **WhatsApp:** botón que abre wa.me con un mensaje de recordatorio listo.
- **Panel:** citas de hoy, ingresos del día y de la semana (solo atendidas), servicio más pedido, % de ocupación y % de "no vino".
- **Copia de seguridad:** exportar e importar en JSON, y cargar datos de ejemplo (3 barberos, 5 servicios y citas en 2 semanas).

## Reglas que nunca se rompen

No se pueden crear citas que se crucen para el mismo barbero, fuera de horario, en días cerrados, en días en que el barbero no trabaja ni en el pasado. Si se intenta, la app muestra un aviso claro.

## Cómo probarla

Abre `index.html` en el navegador y pulsa **Cargar datos de ejemplo**. No necesita instalar nada.

## Publicar

Sube la carpeta a un repositorio público de GitHub (con `index.html` en la raíz) e impórtalo en Vercel con Framework Preset "Other".

## Mejoras opcionales

1. **Gráficos de barras:** ingresos de los últimos 7 días y citas por profesional de esta semana, dibujados en SVG sin librerías.
2. **Tarjeta de fidelidad:** cada 10 cortes atendidos, el siguiente es gratis. La ficha del cliente muestra los sellos y la cita gratis se marca con 🎁 y cuesta $0.00.
