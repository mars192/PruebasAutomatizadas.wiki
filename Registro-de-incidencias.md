## Incidencias encontradas
| Identificador | Nombre de la incidencia | Funcionalidad asociada | Escenario en el que se evidenció | Estrategias de generación de datos/Estrategia de pruebas con las que se evidenció el error |
|-----------|-----------|-----------|-----------|-----------|
| ABP-1 | El sistema no muestra error de formato en correo con formato inválido | F02_SignUp | E1-Suscribirse al sitio con correo incorrecto | * a-priori |
| ABP-2 | El sistema no restringe la cantidad de caracteres cuando se crea una vista | F03_Views | E2-Crear vista con nombre largo | * Aleatorio<br>* Pseudo aleatorio |
| ABP-3 | El botón de editar vista queda oculto luego de crear una vista con nombre muy largo | F03_Views | E2-Crear vista con nombre largo | * Aleatorio<br>* Pseudo aleatorio |
| ABP-4 | El sistema no valida correctamente el correo | F02_SignUp | E3-Suscribirse al sitio con correo incorrecto | * Manual |
| ABP-5 | El sistema no permite la suscripción al sitio | F02_SignUp | E4-Suscribirse al sitio con correo correcto | * Manual |
| ABP-6 | El sistema no valida el idioma ingresado | F04_Language | E2-Cambiar el idioma de publicación con idioma incorrecto	 | * Manual |
| ABP-7 | El sistema no permite acceder al sitio con contraseña | F05_SecureSite | E2-Acceder al sitio con contraseña correcta	 | * Manual |
| ABP-8 | La imagen de una página no se visualiza correctamente | F06_Pages | E2-Incluir imagen característica a una página | * Manual |
| ABP-9 | No se visualizan los tags internos creados en la pestaña correspondiente | F01_InternalTags | E9-Crear tag interno con datos completos	 | * Manual |
| ABP-10 | El sistema no permite la previsualización del tag creado | F01_InternalTags | E10-Consultar tag creado	 | * Manual |

## Sistema de registro de incidencias

* Enlace: [Ghost-Pruebas-Automatizadas (ABP)](https://pruebas-automatizadas-uniandes.atlassian.net/jira/servicedesk/projects/ABP/queues)
* Datos de ingreso
  * Correo: ma.rodriguezs123456@uniandes.edu.co
  * Contraseña: Alejandro.123