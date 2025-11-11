Para la segunda entrega del proyecto, se mantuvo la estrategia de pruebas, es decir, cada una hacia sus pruebas unitarias manuales y luego se utilizaba Vitest + React Testing Library. Una vez todo estaba bien, se subía a develop una vez que funcionaba.

## Casos de prueba

* Autenticación
<html>

<!--StartFragment--><h1 data-pm-slice="1 4 []">Casos de Prueba: Autenticación (RF-02)</h1><h2>T1: Lógica de Login (RF-02)</h2>
ID | Requerimiento | Caso de Prueba | Pasos a Seguir | Resultado Esperado
-- | -- | -- | -- | --
TEST-T1-01 | RF-02 | Login exitoso | 1. Ir a /login.  2. Ingresar credenciales válidas.  3. Hacer clic en "Iniciar Sesión". | 1. El usuario es redirigido a la página principal (/).  2. Se muestra la NavBar correspondiente al rol del usuario.
TEST-T1-02 | RF-02 | Login fallido | 1. Ir a /login.  2. Ingresar credenciales inválidas.  3. Hacer clic en "Iniciar Sesión". | 1. Se muestra un mensaje de error (ej. "Email o contraseña incorrectos").  2. El usuario permanece en la página /login.
TEST-T1-03 | RF-02 | Acceso a ruta protegida sin login | 1. (Sin estar logueado) Intentar acceder a una ruta protegida (ej. / o /gestion-lotes). | 1. El usuario es redirigido automáticamente a /login.  2. No se muestra el contenido de la ruta protegida.


</html>

