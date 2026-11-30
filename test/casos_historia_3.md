# Casos de Prueba: Historia 3 - Exploración del menú

## Caso Positivo: Visualización correcta del menú
*   **ID del caso de prueba:** TC-005
*   **Título breve:** Visualización de productos disponibles
*   **Objetivo:** Validar que el menú muestra correctamente los productos con sus precios y descripciones.
*   **Precondiciones:** El sistema debe tener al menos 3 productos cargados y con stock disponible.
*   **Datos de prueba:** N/A (Datos del sistema)
*   **Pasos:**
    1.  Acceder a la sección "Menú" o "Explorar".
    2.  Desplazarse por la lista de productos.
    3.  Verificar la información de un producto (ej. "Café Latte").
*   **Resultado esperado:** Se muestra una lista de productos. Cada uno exhibe claramente su nombre, descripción, precio y opción de agregar al carrito.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Visualización de producto agotado
*   **ID del caso de prueba:** TC-006
*   **Título breve:** Visualización de producto sin stock
*   **Objetivo:** Validar que el sistema indica visualmente cuando un producto no tiene stock y bloquea su compra.
*   **Precondiciones:** Debe existir al menos un producto con stock igual a 0 en el sistema.
*   **Datos de prueba:** Producto: "Croissant de Almendra" (Stock: 0)
*   **Pasos:**
    1.  Acceder a la sección "Menú".
    2.  Buscar el producto "Croissant de Almendra" (que tiene stock 0).
    3.  Intentar hacer clic en el botón para agregarlo.
*   **Resultado esperado:** El producto muestra la etiqueta "Agotado". El botón de agregar al carrito debe estar deshabilitado y no permite añadir el producto.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*