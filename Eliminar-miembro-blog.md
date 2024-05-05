|# | Autor | Check|
|--|-------|------|
|12| Juan | 1.Ingresar a https://ghost-aaej.onrender.com/ghost/#/signin.|
|||2. Ingresar en el formulario Email address y Password válidos y pulsar el botón Sign in.
|||3.Una vez el sistema valida las credenciales se nos presenta la página https://ghost-aaej.onrender.com/ghost/#/dashboard que ubica el dashboard de ghost.
|||4. Una vez ubicados en el dashboard se presenta el menú lateral izquierdo donde se encuentra la opción “Members” hacemos clic. 
|||5.Validamos que luego de hacer clic nos encontremos en la página de “Members” de Ghost. 
|||6.Validamos el total de miembros hasta el momento antes de adicionar el siguiente miembro al blog. 
|||7.Si el total de miembros es cero se ejecuta el caso de uso de “Adicionar un miembro a un blog” y continua el flujo normal paso 8. 
|||9.Si el total de miembros no es cero obtiene el primer elemento de la lista de miembros. ç
|||10.Pulsa en el botón del Piñón ubicado en la parte superior derecha. 
|||11.En el menú desplegable pulsar en la opción “Delete member”. 
|||12.Se despliega una ventana modal para confirmar la eliminación con el nombre “Delete member account” una pequeña descripción del elemento a eliminar y dos botones “Cancel” y “Delete member”. 
|||13.Pulsamos el botón “Delete memeber” Verificamos que se haya el iminado el miembro del blog, comparando el total inicial –1. Pulsamos en el menú miembros y verificamos que el elemento no se encuentre en la lista de miembros. |  

|Path al script de la prueba automatizada en cypress | 
|---------|
|/pruebas-automatizadas-sw/cypress/e2e/esc-eliminacion-miembros-blog-ghost.cy.js|

|Responsable | 
|---------|
|Juan Gonzalo Castaño Rios|


