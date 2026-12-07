# Historial de cambios — Barro & Galera

Copiado tal cual del comentario de cabecera de la versión 1.8.

```text
Barro & Galera  v1.8   (2026-11-10)
Cambios v1.8 (auditoría):
 - Exportar sin depender del navegador: "Ver imagen para guardarla" (mantener el dedo) y
   "Copiar / Pegar respaldo como texto". En WebView sin puente, visores dentro de apps e iOS instalada
   ya no se finge una descarga: el respaldo solo se marca como hecho cuando el usuario lo confirma.
 - La tarjeta PNG lleva 300 dpi (bloque pHYs): se imprime a 8.9 × 5.1 cm.
 - Corregido: millares/cantidades enormes se aceptaban al capturar y la hornada se perdía al recargar.
 - Corregido: en millares y cantidades "1,500" valía 1.5 (en dinero vale 1500); ahora se pregunta.
 - Corregido: fit() devolvía un tamaño distinto al de la letra puesta; texto de equilibrio sin gastos;
   falso "cambio nuevo" al sincronizar otra ventana; cambio de fecha a medianoche con la app abierta.
 - Limpieza de atributos duplicados (inputmode, min, step) en campos de texto.
 - Se quita "Invítame un café": la app se regala completa, sin pedir nada. La dedicatoria pasa a "Hecha para El Castillo".
Cambios v1.7:
 - "Pago a triqueros" se renombra a "Flete / acarreo" (mismo campo interno: respaldos compatibles).
Cambios v1.6:
 - Recordatorio de respaldo cada 30 o 60 días (a elección), solo si hubo cambios desde el último respaldo.
 - Textos del aviso de respaldo más discretos; "de vez en cuando y siempre antes de cambiar de teléfono".
Cambios v1.5:
 - Aviso destacado: los datos viven solo en el teléfono; compartir o guardar respaldo,
   pasos para cambiar de teléfono y recordatorio si pasan 7 días sin respaldo.
 - Papelera: lo borrado se puede restaurar; eliminar para siempre pide DOS confirmaciones.
 - Medidor de espacio usado y estimación de cuánto tiempo alcanza.
 - Puente con la app Android (BarroNativo) para compartir y guardar sin permisos.
Cambios v1.4 (auditoría):
 - Dinero en centavos enteros y millares en piezas: un solo redondeo por resultado,
   totales que cuadran al centavo, sin "-$0.00" ni falsos avisos de pérdida.
 - Captura que acepta "1,500", "1.500,50", "2,5"; un número mal escrito se avisa, nunca se guarda como 0.
 - Punto de equilibrio redondeado hacia arriba y aviso si no se alcanza.
 - Sin dependencias de internet: fuente Bevan (OFL 1.1) incrustada; política CSP que bloquea conexiones.
 - Ventanas propias en lugar de alert/confirm/prompt; respaldo que se comparte o descarga.
 - Respaldos importados validados (fechas, montos, tamaños) con aviso de lo corregido.
 - Historial por páginas, guardado diferido en la tarjeta, cierre seguro de la presentación,
   cambio de fecha a medianoche, botones de 44 px, pantallas de 360 px.
 - Tarjetas: "Fletes y acarreos" y "Camión de volteo" reemplazan a "Barro y sol" y "Diagonal".
 - Dedicatoria a Zeferino Hernández.
App de una sola página para galeras de tabique y fleteros: costo por hornada,
control semanal de fletes, tarjetas de presentación y respaldo JSON.
Hecha con cariño para la comunidad de El Castillo.
Cambios v1.3:
 - Hornada: pago a moldeadores, merma (millares rotos o crudos), millares vendidos,
   costo por millar bueno, margen, punto de equilibrio, tabique en patio y
   aviso de hornada rentable / pérdida. Botón para actualizar lo vendido.
 - Nueva sección FLETES: viajes (compra y venta de material, gastos del viaje),
   gastos sueltos y composturas del camión, con calendario semanal y resumen del mes.
 - Sección "Hecho para El Castillo" y "Invítame un café" (enlace configurable en CAFE_URL).
Cambios v1.2:
 - Pantalla de presentación al abrir (logo, título, frase de honor), se salta tocando.
 - Icono de la app (galera + tabique) usado en pestaña del navegador, acceso directo,
   encabezado y en las tarjetas de presentación.
 - Datos de ejemplo con apellidos comunes en lugar de "Don Mateo".
Cambios v1.1:
 - Las hornadas se guardan en el teléfono (localStorage) y se listan en un historial.
 - Se agregan "otros gastos", precio de venta, ganancia por millar y total.
 - Respaldo JSON completo (hornadas + tarjeta) y carga de respaldo funcional.
 - 8 diseños de tarjeta dibujados en canvas, 8 colores + color libre,
   descarga/compartir como imagen PNG (1050x600 px, proporción 3.5" x 2").
 - Corregidos: contraste de la tarjeta, color inválido #fafa8, uso de "event" global.
```
