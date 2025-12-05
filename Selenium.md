# Test E2E con Selenium

Selenium nos permite realizar pruebas de la interacción del usuario con el navegador con la aplicación "viva". Esto lo vuelve ideal para probar escenarios críticos. En nuestro caso probamos los siguientes test:

- Login
El objetivo de este test es la seguridad y el acceso. Verificamos que un usuario pueda ingresar credenciales y validamos la redirección correcta post-login (esperando que la URL cambie).

- Registrar Consumidor y Registrar Tienda
Verificamos que un usuario pueda ingresar credenciales. El objetivo de hacer estos dos tests es el onboarding de usuarios.

- UI Parrilla de lotes
El objetivo es la Experiencia de Usuario. Con este test validamos la carga de la parrilla de productos y verificamos tiempos de carga (espera del spinner) y detección de imágenes rotas.


El motivo por el que se decidió probar solo estos cuatro escenarios fue porque estos son los que abren el paso a la interacción con la aplicación. Cubren la entrada del usuario al sistema, lo que quiere decir que, si estas etapas fallan, el resto de la aplicación es irrelevante porque nadie puede llegar a ella. Aquí el registro viene a ser la "adquisión", pues sin registro no hay usuario en la app y si pensamos en el negocio, la plataforma muere por falta de masa crítica. Por otro lado, el login es la "retención". Bajo este concepto, un usuario registrado, pero que no puede entrar, es un usuario perdido. Finalmente, la parrilla de lotes es el "descubrimiento", pues si al ingresar al sitio, el usuario entra pero NO ve productos, entonces, la "promesa de valor" no se cumple.

# Ejecución de pruebas

Al ejecutar las pruebas con Selenium, todas pasaron de manera exitosa.

<img width="620" height="386" alt="image" src="https://github.com/user-attachments/assets/d5bd1343-53f5-4b1c-8378-6d9f126ebd80" />
