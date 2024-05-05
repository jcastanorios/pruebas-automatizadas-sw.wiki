
|# | Autor | Check|
|--|-------|------|
|14. | Juan | Ingresar a https://ghost-aaej.onrender.com/ghost/#/signin. |
|||1. Ingresar en el formulario Email address y pulsar el botón Sign in. 
|||2. El sistema no permite ingresar y realiza un cambio en el label del botón pasando de “Sign in” a “Retry”. 
|||3. Ingresar en el formulario el campo “Password” sin el “Email” y pulsar el botón “Sign in”. 
|||4. Regresamos al paso 3. Ingresar en el formulario Email address y Password válidos y pulsar el botón Sign in. 
|||5. Una vez el sistema valida las credenciales se nos presenta la página https://ghost-aaej.onrender.com/ghost/#/dashboard que ubica el dashboard de ghost. Una vez ubicados en el dashboard se presenta el menú lateral izquierdo donde se encuentra las opciones de administración de la información. | 

|Path al script de la prueba automatizada en cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/login-ghost.cy.js|

|Responsable | 
|---------|
|Juan Gonzalo Castaño Rios|


