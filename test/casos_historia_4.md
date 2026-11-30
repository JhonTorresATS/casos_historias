# Casos de Prueba: Historia 4 - Agregar productos al carrito

## Caso Positivo: Agregar producto con cantidad válida
*   **ID del caso de prueba:** TC-007
*   **Título breve:** Agregar múltiples unidades de un producto
*   **Objetivo:** Validar que el usuario puede seleccionar una cantidad mayor a 1 y agregarla correctamente al carrito.
*   **Precondiciones:** El usuario está explorando el menú y hay stock disponible.
*   **Datos de prueba:** Producto: "Café Americano", Cantidad: 2
*   **Pasos:**
    1.  Seleccionar el producto "Café Americano".
    2.  En el selector de cantidad, elegir "2".
    3.  Hacer clic en el botón "Agregar al carrito".
*   **Resultado esperado:** El sistema agrega 2 unidades del producto al carrito, muestra una notificación de éxito y actualiza el ícono del carrito indicando que hay 2 ítems.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Intentar agregar cantidad inválida (0)
*   **ID del caso de prueba:** TC-008
*   **Título breve:** Intento de agregar cantidad cero al carrito
*   **Objetivo:** Validar que el sistema no permite agregar productos con cantidad 0 o negativa.
*   **Precondiciones:** El usuario está en el menú visualizando un producto.
*   **Datos de prueba:** Producto: "Té Verde", Cantidad: 0
*   **Pasos:**
    1.  Seleccionar el producto "Té Verde".
    2.  Intentar modificar el selector de cantidad e ingresar "0" (o usar el botón de reducir hasta llegar a 0).
    3.  Hacer clic en el botón "Agregar al carrito".
*   **Resultado esperado:** El sistema no agrega el producto, o el botón de agregar se deshabilita cuando la cantidad llega a 0, evitando que se añadan productos nulos al carrito.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*