|Paso | Escenario de Prueba: Creación y validación de un nuevo tag |
|--|-------|
|1.| Abrir el navegador e ingresar a la URL del panel de administración de Ghost: [https://ghost-aaej.onrender.com/ghost/#/signin](https://ghost-aaej.onrender.com/ghost/#/signin). Esta es la página de inicio de sesión de Ghost.|
|2.| Ingresar las credenciales válidas en los campos de "Email address" y "Password". Estas credenciales deben ser previamente creadas y tener acceso al sistema.|
|3. | Hacer clic en el botón "Sign in" para iniciar sesión en la plataforma. Esto enviará la información ingresada y verificará la autenticidad de las credenciales.|
|4. | Verificar que se redirige correctamente al usuario al dashboard de Ghost ubicado en la URL [https://ghost-aaej.onrender.com/ghost/#/dashboard](https://ghost-aaej.onrender.com/ghost/#/dashboard). Este es el panel de control principal de Ghost, donde se gestionan los contenidos del blog.|
|5. | En la barra de navegación lateral, ubicar “Tag” y hacer click en “New tag” |
|6. | En New tag, ingresar nombre del tag|
|7. | En new tag,  ingresar la descripcion del tag.|
|8. | En new tag, hacer click en guardar |
|9. | En la barra de navegación lateral, ubicar “Posts” y seleccionarlo (simbolo más)|
|10. | En new post, agregar título |
|11. | En new post, agregar descripción|
|12. | En new post, ir a Settings y asignar el tag creado |
|13. | Pulicar el post|
|14. | Continuar y revisión final del post|
|15. | Publicar de una vez el post|
|16. | Ubicar  "Back to editor" y seleccionarlo|
|17. | Ubicar el botón de Post y seleccionarlo|


|Path al script de la prueba automatizada en Cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/dannaprueba.cy.js|

|Path al script de la prueba automatizada en Kraken | 
|---------|
|/pruebas-automatizadas-sw/kraken/features/my_seconddc.features|

|Responsable | 
|---------|
|Danna M Coral Lozada |