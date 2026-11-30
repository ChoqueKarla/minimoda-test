# Mapa de afirmaciones – MiniModa

## Objetivo
Identificar las afirmaciones de la documentación de MiniModa y relacionarlas con las funcionalidades que deben verificarse en la aplicación.

| Fuente | Afirmación | Dónde verificar en la aplicación | Estado |
|---|---|---|---|
| Manual de uso v0.6 – Tienda | Los productos sin stock no aparecen en el catálogo. | Tienda y detalle del producto. | Diferencia observada. |
| Manual de uso v0.6 – Tienda | Los productos pueden mostrar descuentos del 20%. | Catálogo y detalle de productos. | Verificado en un producto. |
| Manual de uso v0.6 – Detalle del producto | Se ofrecen 3 cuotas sin interés. | Detalle de cada producto. | Verificado. |
| Manual de uso v0.6 – Carrito | Los productos permanecen en el carrito al recargar. | Carrito y recarga del navegador. | Diferencia observada. |
| README.md | El carrito conserva los productos. | Agregar un producto y recargar la página. | Revisado; comportamiento contradictorio con la política de privacidad. |
| Manual de uso v0.6 – Checkout | Existe un cupón opcional MINIMODA10 con 10% de descuento. | Checkout. | No se encontró el campo. |
| Manual de uso v0.6 – Registro | La contraseña debe tener al menos 8 caracteres. | Formulario de registro. | Verificado. |
| Criterios de aceptación Sprint 14 | Se menciona un mínimo de 6 caracteres para la contraseña. | Formulario de registro y comparación con el manual actualizado. | Información anterior; el manual v0.6 indica 8 caracteres. |
| Manual de uso v0.6 – Créditos | Los créditos se ofrecen siempre sin interés. | Sección Créditos. | Diferencia observada. |
| Manual de uso v0.6 – Envíos | Los costos y tiempos dependen del destino. | Página Envíos y checkout. | Verificado en la información general. |
| Manual de uso v0.6 – Cambios y devoluciones | Se aceptan solicitudes dentro de los primeros 30 días. | Página Cambios y devoluciones. | Verificado. |
| Manual de uso v0.6 – Ayuda | La Bandeja muestra notificaciones generadas por el sitio. | Bandeja. | Verificado. |
| Política de privacidad | El carrito permanece en la memoria de la página. | Agregar un producto, recargar y revisar el carrito. | Coincide con el comportamiento observado. |

## Consideraciones
- El manual v0.6 está marcado como documento en actualización.
- Las afirmaciones deben contrastarse con el comportamiento real de la aplicación.
- Los estados indican lo observado durante la exploración, no necesariamente defectos confirmados.
- Las diferencias que necesitan una decisión del equipo se registraron en GitHub.
