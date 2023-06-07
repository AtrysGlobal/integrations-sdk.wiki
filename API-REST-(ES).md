# Documentación de la API de Integración Multiclinica

¡Bienvenido a la documentación de la API de integración de Multiclinica! Esta API le permitirá integrar sus servicios a nuestro sistema de atención clínica online con Multiclinica de manera sencilla y eficiente. A continuación, encontrará información detallada sobre cómo utilizar esta API para llevar a cabo diversas operaciones.

## Autenticación

Para comenzar a utilizar la API de integración, deberás autenticarse en nuestro servidor de autorización MIT Sessioner. La autenticación se realiza mediante un mecanismo basado en tokens. Para obtener un token de acceso válido, siga los siguientes pasos:

1. Prepare sus credenciales de integración descritos en los requisitos.
2. Realice una solicitud HTTP POST al punto de entrada de autenticación proporcionando tus credenciales.
3. Si las credenciales son correctas, recibirá un token de acceso válido en la respuesta.
4. Incluya este token en los encabezados de todas tus solicitudes a la API de Multiclinica como "Authorization: Bearer {tu_token}".

## MIT Rule Engine

Una vez autenticado correctamente, tendrá acceso MIT Rule Engine, la cual te permitirá serializar los datos de sus usuarios para que sean registrados en Multiclinica. A través de esta herramienta, podrás "mapear" los datos de tus pacientes y enviarlos a nuestra plataforma. Estos datos serán utilizados para agilizar el proceso de registro y mantener actualizada la información de tus pacientes en Multiclinica.

## Obtener Tokens de Sesión

Una vez autenticado, podrás obtener tokens de sesión para tus usuarios registrados. Estos tokens serán necesarios para realizar acciones en nombre de los pacientes. Para obtener un token de sesión, deberá realizar una solicitud HTTP POST al punto de entrada correspondiente, proporcionando la información necesaria, como el ID del usuario y el ID de su clínica asignada. 

Recibirá un token de sesión válido en la respuesta, el cual podrá incluir en solicitudes a realizar en nombre del paciente.


## Reservar y Consolidar Consultas

Con la API de Multiclinica, podrá reservar y consolidar consultas de atención médica en nombre de los pacientes. Esto te permitirá gestionar las citas y programar los horarios de atención de manera eficiente. Utilice los puntos de entrada adecuados para enviar los detalles de la consulta, como el ID del paciente, la fecha y hora de la cita, y cualquier otra información relevante.


## Generar Links SSO

Por último, a través de nuestra API, tendrás la posibilidad de generar enlaces SSO (Single Sign-On) para que sus usuarios puedan acceder fácilmente a Multiclinica sin necesidad de autenticarse nuevamente. Estos enlaces simplifican la experiencia de inicio de sesión y permiten una transición fluida entre su sistema y Multiclinica.
