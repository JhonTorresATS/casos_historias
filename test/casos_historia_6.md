# Casos de Prueba: Historia 6 - Historial de pedidos

## Caso Positivo: Consulta de historial con pedidos previos
*   **ID del caso de prueba:** TC-011
*   **Título breve:** Visualización de órdenes anteriores
*   **Objetivo:** Validar que un usuario autenticado puede ver la lista de sus pedidos pasados.
*   **Precondiciones:** El usuario debe tener sesión iniciada y contar con al menos 1 pedido completado en su cuenta.
*   **Datos de prueba:** Usuario: `cliente@test.com`
*   **Pasos:**
    1.  Iniciar sesión con el usuario de prueba.
    2.  Dirigirse a la sección "Mi Perfil" o "Historial de Pedidos".
    3.  Hacer clic en un pedido pasado.
*   **Resultado esperado:** Se muestra una lista de pedidos ordenada por fecha (del más reciente al más antiguo), indicando número de orden, total y estado. Al hacer clic, se ven los detalles del pedido.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Acceso a historial sin autenticación
*   **ID del caso de prueba:** TC-012
*   **Título breve:** Bloqueo de acceso al historial sin iniciar sesión
*   **Objetivo:** Validar que un usuario no registrado (o no logueado) no puede acceder a datos de pedidos.
*   **Precondiciones:** El usuario NO ha iniciado sesión en el sistema.
*   **Datos de prueba:** N/A
*   **Pasos:**
    1.  Sin iniciar sesión, intentar acceder a la URL de "Historial de Pedidos" (o buscar un botón de acceso directo).
    2.  Observar el comportamiento del sistema.
*   **Resultado esperado:** El sistema bloquea el acceso, redirige al usuario a la pantalla de "Inicio de sesión" y muestra un mensaje indicando que debe autenticarse para ver esa sección.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*