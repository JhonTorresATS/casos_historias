# Casos de Prueba: Historia 1 - Registro de usuario

## Caso Positivo: Registro exitoso de usuario
*   **ID del caso de prueba:** TC-001
*   **Título breve:** Registro exitoso de usuario
*   **Objetivo:** Validar que un usuario nuevo puede crear una cuenta correctamente con datos válidos.
*   **Precondiciones:** El usuario no debe estar registrado previamente en el sistema. Debe estar en la pantalla de registro.
*   **Datos de prueba:** Email: `nuevousuario@test.com`, Contraseña: `Password123`
*   **Pasos:**
    1.  Ingresar a la opción "Registro de usuario".
    2.  Introducir el email `nuevousuario@test.com` en el campo correspondiente.
    3.  Introducir la contraseña `Password123`.
    4.  Hacer clic en el botón "Registrarse".
*   **Resultado esperado:** El sistema crea la cuenta, muestra un mensaje de éxito y redirige al usuario a la pantalla de inicio de sesión o al menú principal.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Registro con correo ya existente
*   **ID del caso de prueba:** TC-002
*   **Título breve:** Registro fallido por correo duplicado
*   **Objetivo:** Validar que el sistema rechaza el registro si el correo electrónico ya está en uso.
*   **Precondiciones:** Debe existir una cuenta registrada previamente con el email `usuarioprueba@test.com`.
*   **Datos de prueba:** Email: `usuarioprueba@test.com`, Contraseña: `OtraClave123`
*   **Pasos:**
    1.  Ingresar a la opción "Registro de usuario".
    2.  Introducir el email `usuarioprueba@test.com`.
    3.  Introducir la contraseña `OtraClave123`.
    4.  Hacer clic en el botón "Registrarse".
*   **Resultado esperado:** El sistema no permite el registro, muestra un mensaje de error indicando que "El correo electrónico ya está registrado" y mantiene al usuario en la pantalla de registro.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*