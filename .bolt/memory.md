# Project memory

## Product intent & audience

- App web (HTML de una sola página) para gestión de órdenes de compra (OC), con historial filtrable y cálculos/formatos impresos.
- Usuario final opera captura de órdenes y consultas de historial; espera flujo simple tipo oficina (compartir por correo/WhatsApp).

## Brand personality & voice

- Comunicación práctica y directa en español; avisos de validación claros (p. ej., bloqueo de folios fuera de año).

## Visual design & UX direction

- Historial con filtros combinables: año (autogenerado a partir de los años existentes en las órdenes), proveedor y estatus.
- Cada orden en historial incluye botón "Compartir" que usa Web Share API nativa (correo/WhatsApp); fallback: modal con opciones WhatsApp, correo y descarga de PDF de la orden.
- Preferir mantener patrones existentes de formato, impresión y exportación a Excel; evitar cambiar flujos ajenos a la solicitud.

## Decisions, constraints & rationale

- Folios dependientes del año calendario actual: en 2026 → OC-26xxxx; a partir del 01/01/2027 → OC-270001 en adelante. No se permiten capturar órdenes con folio de años anteriores.
- Validación: si la fecha de captura pertenece a un año distinto al folio, el sistema bloquea con aviso (evita OC-26 en 2027).
- Filtro de año se llena automáticamente con los años presentes en las órdenes (2026, 2027…).
- Archivo usa saltos de línea Windows (CRLF): las ediciones parciales fallan; reescribir el archivo completo al modificarlo.
- No hay repositorio de GitHub conectado; el usuario debe compartir enlace/autorizar conexión o publicar desde Bolt.
- Fuera de estas mejoras, todo lo demás se mantiene igual (instrucciones globales del usuario viven en `.bolt/prompt` cuando exista).

## Open questions & assumptions

- Supuesto: el año del folio se determina por la fecha actual del sistema al capturar.
- Pendiente: conexión a GitHub para desplegar los cambios (usuario no respondió aún).
- Sin confirmación del usuario sobre el comportamiento exacto si intenta capturar una orden con fecha de 2026 después del 01/01/2027 (se asumió bloqueo con aviso).