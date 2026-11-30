# Casos de Prueba: Historia 5 - Realizar pedido

## Caso Positivo: Confirmación de pedido con pago simulado
*   **ID del caso de prueba:** TC-009
*   **Título breve:** Finalizar compra y generar número de orden
*   **Objetivo:** Validar el flujo completo de checkout con un método de pago simulado.
*   **Precondiciones:** El usuario tiene al menos un producto en el carrito.
*   **Datos de prueba:** Producto en carrito: 1 Café. Método de pago: "Tarjeta simulada".
*   **Pasos:**
    1.  Ir al carrito y hacer clic en "Realizar pedido" (o Checkout).
    2.  Verificar el resumen del pedido (productos y total).
    3.  Seleccionar el método de pago simulado.
    4.  Confirmar el pago.
*   **Resultado esperado:** El sistema procesa el pedido, muestra una pantalla de confirmación con un número de orden único (ej. ORD-001) y las instrucciones de recogida.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Intento de compra con carrito vacío
*   **ID del caso de prueba:** TC-010
*   **Título breve:** Intento de checkout sin productos
*   **Objetivo:** Validar que el sistema impide avanzar a la pasarela de pago si no hay productos seleccionados.
*   **Precondiciones:** El usuario ha iniciado sesión, pero su carrito está completamente vacío.
*   **Datos de prueba:** Carrito vacío.
*   **Pasos:**
    1.  Acceder al ícono del carrito de compras.
    2.  Buscar un botón para "Proceder al pago" o "Realizar pedido".
*   **Resultado esperado:** El sistema no permite avanzar. Muestra un mensaje indicando que "El carrito está vacío" o el botón de pago se encuentra deshabilitado.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*