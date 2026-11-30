# Tabla de información vs. aplicación – MiniModa

## Objetivo
Comparar lo indicado en la documentación de MiniModa con el comportamiento observado durante las pruebas exploratorias.

| Funcionalidad | Documentación | Comportamiento observado en la aplicación | Resultado |
|---|---|---|---|
| Cuotas en productos | Indica 3 cuotas sin interés. | Se muestran las 3 cuotas sin interés en el detalle del producto. | Coincide. |
| Descuentos | Menciona descuentos del 20%. | Se observó un producto con precio original de $10.600 y precio final de $8.500. | Coincide en el caso probado. |
| Productos sin stock | Indica que no aparecen en el catálogo ni se pueden abrir. | El producto aparece, pero muestra “Sin stock” y no permite comprarlo. | Diferencia observada. |
| Cupón de descuento | Indica que se puede ingresar MINIMODA10 para obtener 10% de descuento. | No se encontró un campo para ingresar el cupón en el checkout. | Diferencia reportada en GitHub #20. |
| Carrito | Indica que los productos permanecen al recargar la página. | Los productos desaparecen después de recargar. La política de privacidad indica que el carrito permanece en memoria de la página. | Información contradictoria; reportada en GitHub #21. |
| Contraseña | Mínimo 8 caracteres. | La aplicación rechaza contraseñas de 6 caracteres y muestra el mensaje de mínimo 8. | Coincide. |
| Créditos | Indica que los créditos se ofrecen siempre sin interés. | Al solicitar $1.000 en 3 cuotas, se aplicaron $100 de interés. | Diferencia reportada en GitHub #22. |
| Envíos | Indica diferentes costos según el destino y tiempos de entrega. | La página de envíos muestra costos y plazos diferenciados por destino. | Coincide en la información general. |
| Cambios y devoluciones | Permite solicitar cambios dentro de 30 días. | La página informa el plazo de 30 días y el procedimiento por correo. | Coincide. |
| Bandeja | Indica que muestra notificaciones generadas por el sitio. | Se observaron notificaciones de bienvenida y aprobación de crédito. | Coincide. |

## Observaciones

- El manual está en versión 0.6 y figura como documento en actualización.
- Algunas diferencias pueden deberse a información desactualizada.
- Las incidencias se registraron en GitHub para que el equipo confirme el comportamiento esperado.
- Las pruebas se realizaron con datos ficticios y en un entorno de práctica.
