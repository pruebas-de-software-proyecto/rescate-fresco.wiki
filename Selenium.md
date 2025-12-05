# Test E2E con Selenium

Selenium nos permite realizar pruebas de la interacción del usuario con el navegador con la aplicación "viva". Esto lo vuelve ideal para probar escenarios críticos. En nuestro caso probamos los siguientes test:

- Login
El objetivo de este test es la seguridad y el acceso. Verificamos que un usuario pueda ingresar credenciales y validamos la redirección correcta post-login (esperando que la URL cambie).

- Registrar Consumidor y Registrar Tienda
Verificamos que un usuario pueda ingresar credenciales. El objetivo de hacer estos dos tests es el onboarding de usuarios.

- UI Parrilla de lotes

El objetivo es la Experiencia de Usuario. Con este test validamos la carga de la parrilla de productos y verificamos tiempos de carga (espera del spinner) y detección de imágenes rotas.


El motivo por el que se decidió probar solo estos cuatro escenarios fue porque estos son los que abren el paso a la interacción con la aplicación. 