|Paso | Escenario de Prueba: Editar y validar tag |
|--|-------|
|1.| Abrir el navegador e ingresar a la URL del panel de administración de Ghost: [https://ghost-aaej.onrender.com/ghost/#/signin](https://ghost-aaej.onrender.com/ghost/#/signin). Esta es la página de inicio de sesión de Ghost.|
|2.| Ingresar las credenciales válidas en los campos de "Email address" y "Password". Estas credenciales deben ser previamente creadas y tener acceso al sistema.|
|3. | Hacer clic en el botón "Sign in" para iniciar sesión en la plataforma. Esto enviará la información ingresada y verificará la autenticidad de las credenciales.|
|4. | Verificar que se redirige correctamente al usuario al dashboard de Ghost ubicado en la URL [https://ghost-aaej.onrender.com/ghost/#/dashboard](https://ghost-aaej.onrender.com/ghost/#/dashboard). Este es el panel de control principal de Ghost, donde se gestionan los contenidos del blog.|
|5. | En la barra de navegación lateral, ubicar “Tag” y hacer click en “New tag” |
|6. | En el listado principal de tag ubicar un tag por nombre especifico e ingresar|
|7. | En el tag,  hacer click sobre el botón de Delete.|
|8. | En el tag, hacer click sobre el botón de confirmacin de Delete |
|9. | En la barra de navegación lateral, ubicar “Post” y seleccionarlo |
|10. | Ubicar el filtro "All tags" y validar que ya no existe el tag borrado |



|Path al script de la prueba automatizada en Cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/dannaprueba.cy.js|

|Path al script de la prueba automatizada en Kraken | 
|---------|
|/pruebas-automatizadas-sw/kraken/features/my_thirddc.feature|

|Responsable | 
|---------|
|Danna M Coral Lozada |