|Paso | Escenario de Prueba: Crear un tag, asignarle a un page y validar los cambios en Page |
|--|-------|
|1. | Iniciar sesión con las credenciales válidas en  [https://ghost-aaej.onrender.com/ghost/#/signin](https://ghost-aaej.onrender.com/ghost/#/signin)|
|2. |En la barra de navegación lateral, ubicar “Tag” y hacer click en “New tag” |
|3. |Ingresar name: “Rojo” |
|4. |Ingresar Description: “Nuevo tag de prueba” |
|5. |Escoger color #7a0000 |
|6. |Hacer click en save |
|7. |En la barra de navegación lateral, ubicar “Posts” y seleccionarlo |
|8. |Agregar título |
|9. |Asignarle el Tag creado |
|10. |click en panel lateral de settings |
|11. |Seleccionar el tag y asignarlo |
|12. |click en panel lateral de settings 1
|13. |Ubicar el botón “Publish” y seleccionarlo |
|14. |Ubicar el botón “Continue, final review” y seleccionarlo |
|15. |Ubicar el botón “Publish post, right now” |
|16. |Ubicar el botón “Back to editor” y seleccionarlo |
|17. |Ubicar el botón Post y seleccionarlo |
|18. |Validar que se muestra el post publicado |

|Path al script de la prueba automatizada en Cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/wlm_escenario20_cypress.cy|

|Path al script de la prueba automatizada en Kraken | 
|---------|
|/pruebas-automatizadas-sw/kraken/features/wlm_escenario20.feature|
|/pruebas-automatizadas-sw/kraken/features/web/step_definitions/wlm_escenario20_step|

|Responsable | 
|---------|
|Wilder López |