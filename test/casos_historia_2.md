# Casos de Prueba: Historia 2 - Inicio de sesión

## Caso Positivo: Inicio de sesión exitoso
*   **ID del caso de prueba:** TC-003
*   **Título breve:** Inicio de sesión con credenciales válidas
*   **Objetivo:** Validar que un usuario registrado puede acceder a su cuenta con email y contraseña correctos.
*   **Precondiciones:** El usuario debe tener una cuenta activa (ej. `cliente@test.com` / `ClaveSegura1`).
*   **Datos de prueba:** Email: `cliente@test.com`, Contraseña: `ClaveSegura1`
*   **Pasos:**
    1.  Ingresar a la pantalla de "Inicio de sesión".
    2.  Introducir el email `cliente@test.com`.
    3.  Introducir la contraseña `ClaveSegura1`.
    4.  Hacer clic en el botón "Ingresar".
*   **Resultado esperado:** El sistema valida las credenciales, permite el acceso y redirige al usuario a la pantalla principal o menú.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*

## Caso Negativo: Inicio de sesión con contraseña incorrecta
*   **ID del caso de prueba:** TC-004
*   **Título breve:** Inicio de sesión fallido por contraseña inválida
*   **Objetivo:** Validar que el sistema bloquea el acceso si la contraseña es incorrecta.
*   **Precondiciones:** El usuario debe tener una cuenta activa (ej. `cliente@test.com`).
*   **Datos de prueba:** Email: `cliente@test.com`, Contraseña: `ClaveIncorrecta999`
*   **Pasos:**
    1.  Ingresar a la pantalla de "Inicio de sesión".
    2.  Introducir el email `cliente@test.com`.
    3.  Introducir la contraseña errónea `ClaveIncorrecta999`.
    4.  Hacer clic en el botón "Ingresar".
*   **Resultado esperado:** El sistema deniega el acceso y muestra un mensaje de error indicando "Credenciales inválidas". El usuario permanece en la pantalla de inicio de sesión.
*   **Resultado obtenido:** *(Se completa al ejecutar)*
*   **Estado:** Pendiente
*   **Notas/Evidencias:** *(Se completará tras ejecución)*