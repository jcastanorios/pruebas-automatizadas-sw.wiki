|Paso | Escenario de Prueba: editing draft pages |
|--|-------|
|1.| Abrir el navegador e ingresar a la URL del panel de administración de Ghost: [https://ghost-aaej.onrender.com/ghost/#/signin](https://ghost-aaej.onrender.com/ghost/#/signin). Esta es la página de inicio de sesión de Ghost.|
|2.| Ingresar las credenciales válidas en los campos de "Email address" y "Password". Estas credenciales deben ser previamente creadas y tener acceso al sistema.|
|3. | Hacer clic en el botón "Sign in" para iniciar sesión en la plataforma. Esto enviará la información ingresada y verificará la autenticidad de las credenciales.|
|4. | Verificar que se redirige correctamente al usuario al dashboard de Ghost ubicado en la URL [https://ghost-aaej.onrender.com/ghost/#/dashboard](https://ghost-aaej.onrender.com/ghost/#/dashboard). Este es el panel de control principal de Ghost, donde se gestionan los contenidos del blog.|
|5. | En la barra de navegación lateral, ubicar “Pages” |
|6.| En Pages ubicar y hacer click en “New pages” |
|7. | En new pages, agregar título al page |
|8. | En new pages, agregar descripción al page.|
|9. | Ubicar link "Pages" y retornar a listado principal de pages|
|10. | Validar en listado de pages que exista el page creado y seleccionarlo |
|11. | Publicar el page|
|12. | Validar que se muestra el mensaje "Boom, It´s out there." que confirma que el post ha sido publicado. |
|13. | Ubicar  "Back to editor" y seleccionarlo. |
|14. | Ubicar  "Unpublish" y seleccionarlo. |
|15. | Hacer click sobre el botón "Publish and revert to private draft." |
|16. | Validar que muestra el label "Draft - Saved"|
|17. | Ubicar en la lista de de drafts el título ingresado en el paso 7. |



|Path al script de la prueba automatizada en Cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/dannaprueba.cy.js|

|Path al script de la prueba automatizada en Kraken | 
|---------|
|/pruebas-automatizadas-sw/kraken/features/my_fourthdc.feature|

|Responsable | 
|---------|
|Danna M Coral Lozada |