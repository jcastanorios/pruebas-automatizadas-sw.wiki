## Proyecto Producciones Cinematográficas- Grupo015
### Integrantes


|# | Autor | Escenario de Prueba | Check|
|--|-------|---------------------|------|
|11|Juan Gonzalo Castaño Rios| Adicionar miembro a un blog |1. Ingresar a https://ghost-aaej.onrender.com/ghost/#/signin |
||||2. Ingresar en el formulario Email address y Password válidos y pulsar el botón Sign in. 
||||3. Una vez el sistema valida las credenciales se nos presenta la página https://ghost-aaej.onrender.com/ghost/#/dashboard que ubica el dashboard de ghost Una vez ubicados en el dashboard se presenta el menú lateral izquierdo donde se encuentra la opción “Members” hacemos clic. 
||||4. Validamos que luego de hacer clic nos encontremos en la página de “Members” de Ghost 
||||5. Validamos el total de miembros hasta el momento antes de adicionar el siguiente miembro al blog. 
||||6. Ubicamos en la parte superior derecha de la pantalla el botón “New member” y damos clic en él. Se presenta un formulario donde se deben diligenciar el nombre y el email del miembro del blog que vamos a añadir. 
||||7. Digitamos el nombre completo de la persona y pulsamos en el botón “Save”. 
||||8. Verificamos que el sistema no permite almacenar porque nos falta el campo email, adicionalmente el botón “Save” debe haber cambiado su label a “Retry” 
||||9. Digitamos el campo email con un email válido y pulsamos nuevamente en el botón “Retry”. 
||||10. El sistema presenta un botón de color verda con el texto “Saved” que nos indica que el registro ha sido almacenado. 
||||11. Verificamos que el total de miembros se total miembros + 1. |  

||||pruebas-automatizadas-sw/cypress/e2e/members.cy.js|


