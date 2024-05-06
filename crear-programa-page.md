|Paso | Escenario de Prueba: Crear y programar la publicación de una página |
|--|-------|
|1.| Abrir el navegador e ingresar a la URL del panel de administración de Ghost: [https://ghost-aaej.onrender.com/ghost/#/signin](https://ghost-aaej.onrender.com/ghost/#/signin). Esta es la página de inicio de sesión de Ghost.|
|2.| Ingresar las credenciales válidas en los campos de "Email address" y "Password". Estas credenciales deben ser previamente creadas y tener acceso al sistema.|
|3. | Hacer clic en el botón "Sign in" para iniciar sesión en la plataforma. Esto enviará la información ingresada y verificará la autenticidad de las credenciales.|
|4. | Verificar que se redirige correctamente al usuario al dashboard de Ghost ubicado en la URL [https://ghost-aaej.onrender.com/ghost/#/dashboard](https://ghost-aaej.onrender.com/ghost/#/dashboard). Este es el panel de control principal de Ghost, donde se gestionan los contenidos del blog.|
|5. | En el menú lateral izquierdo, seleccionar la opción "Page". Esto abrirá la sección donde se gestionan las páginas.|
|6. | Confirmar que se carga las páginas de Ghost. Esta página mostrará una lista de publicaciones existentes y proporcionará opciones para crear nuevas publicaciones.|
|7. | Hacer clic en el botón "New Page" para comenzar a crear una nueva publicación. Esto abrirá un formulario para ingresar los detalles de la nueva publicación.|
|8. | Utilizar la librería Faker para generar datos aleatorios: ingresar un título válido para el page, adjuntar una imagen relacionada y escribir una descripción detallada de la página. Esto asegura que cada prueba tenga datos únicos y realistas.|
|9. | Programar la publicación de la página comenzando por hacer click en el botón "Publish". Esto enviará la publicación a la página y la hará visible para los lectores.|
|10. | Continuar con la revisión final seleccionando la opción "Publish on Site" y "Schedule for later". |
|11. | Seleccionar una hora y fecha en la que será publicada la página.|
|12. | Seleccionar "Publish page, on #FechaSeleccionada". |
|13. | Navegar a la pestaña "Scheduled" en el dashboard para verificar que la página recientemente programada se encuentra publicado en la lista de pages scheduled.|


|Path al script de la prueba automatizada en Cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/page-ghost-cases.cy.js|

|Path al script de la prueba automatizada en Kraken | 
|---------|
|kraken/features/page_test.feature|
| kraken/features/web/step_definitions/step.js |
| kraken/features/web/support/pageCreatePublish.js |

|Responsable | 
|---------|
|Fabian M- Quintero C |