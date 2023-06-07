# Documentación de la API de Integración Multiclinica

¡Bienvenido a la documentación de la API de integración de Multiclinica! Esta API le permitirá integrar sus servicios a nuestro sistema de atención clínica online con Multiclinica de manera sencilla y eficiente. A continuación, encontrará información detallada sobre cómo utilizar esta API para llevar a cabo diversas operaciones.

# Requisitos del Cliente de Integración

Antes de comenzar a utilizar la API de integración, es necesario que tu cliente cumpla con los siguientes requisitos:

1. **Llave pública encriptada**: Debes poseer una llave pública encriptada para asegurar la comunicación segura entre tu cliente y el servidor de autenticación. Esta llave le será entregada directamente y se aconseja su almacenamiento en entornos seguros.

> El formato de la llave debe contar con el siguiente formato:

> ```text
> -----BEGIN PUBLIC KEY-----[CONTENIDO_DE_SU_LLAVE_ENCRIPTADA]-----END PUBLIC KEY-----
> ```

2. **Identificador público de cliente**: Debes contar con un identificador público único que identifique de manera exclusiva a tu cliente de integración.

3. **Identificador de clínica asignada**: Se requiere un identificador de clínica asignada específico para tu cliente, el cual se utilizará para vincular correctamente los datos y acciones realizadas en Multiclinica.

4. **Código de país**: Es necesario contar con un código de país válido que corresponda a la ubicación de su clínica o sistema de atención.

> Los códigos de país admitidos actualmente son:
> - ES
> - CL
> - BR
> - CO

## Autenticación

Para comenzar a utilizar la API de integración, deberá autenticarse en nuestro servidor de autorización MIT Sessioner. La autenticación se realiza mediante un mecanismo basado en tokens. Para obtener un token de acceso válido, siga los siguientes pasos:

1. Prepare su llave encriptada y datos de integración descritos en la sección de requisitos.
2. Realice una solicitud HTTP POST al punto de entrada de autenticación proporcionando sus credenciales.
3. Si las credenciales son correctas, recibirá un token de acceso válido en la respuesta.
4. Incluya este token en los encabezados de todas tus solicitudes a la API de Multiclínica como `"Authorization: Bearer {su_token}"`.

Referencias:

- [Especificación de autenticación MIT](https://github.com/AtrysGlobal/integrations-sdk/wiki/Get-Session-Token).


## MIT Rule Engine

Una vez autenticado correctamente, tendrá acceso MIT Rule Engine, la cual te permitirá serializar los datos de sus usuarios para que sean registrados en Multiclinica. A través de esta herramienta, podrás "mapear" los datos de tus pacientes y enviarlos a nuestra plataforma. Estos datos serán utilizados para agilizar el proceso de registro y mantener actualizada la información de tus pacientes en Multiclínica.

Referencias:

- [Especificación de Rule Engine](https://github.com/AtrysGlobal/integrations-sdk/wiki/Serialize-User-Data).

## Configuraciones de cabeceras HTTP

En cuanto a la comunicación con la API Multiclínica deberá especificar (adicionalmente a la cabecera de autorización) las siguientes cabeceras en cada petición HTTP a la API:

- **Setup:** Código de país asignado (ES,BR,CL o CO)
- **locale:** Código de idioma (es_ES, pt_BR, es_CL o es_CO)
- **Atrys-Product:** Con el valor explícito "SDK"

Podrá encontrar ejemplos completos en los archivos de especificación.

## Obtener Tokens de Sesión (Inicio de sesión)

Una vez autenticado, podrás obtener tokens de sesión para tus usuarios registrados. Estos tokens serán necesarios para realizar acciones en nombre de los pacientes. Para obtener un token de sesión, deberá realizar una solicitud HTTP POST al punto de entrada correspondiente, proporcionando la información necesaria, como el ID del usuario y el ID de su clínica asignada. 

Recibirá un token de sesión válido en la respuesta, el cual podrá incluir en solicitudes a realizar en nombre del paciente.

Referencias:

- [Especificación de Inicio de sesion para pacientes de integración](https://github.com/AtrysGlobal/integrations-sdk/wiki/Integration-Patient-Login).


## Reservar y Consolidar Consultas

Con la API de Multiclinica, podrá reservar y consolidar consultas de atención médica en nombre de los pacientes. Esto te permitirá gestionar las citas y programar los horarios de atención de manera eficiente. Utilice los puntos de entrada adecuados para enviar los detalles de la consulta, como el ID del paciente, la fecha y hora de la cita, y cualquier otra información relevante.

Referencias:

- [Especificación de reserva de consulta inmediata](https://github.com/AtrysGlobal/integrations-sdk/wiki/Reserve-Immediate-Appointment).
- [Especificación de consolidación de consulta inmediata](https://github.com/AtrysGlobal/integrations-sdk/wiki/Consolidate-Immediate-Appointment).

## Generar Links SSO

Por último, a través de nuestra API, tendrás la posibilidad de generar enlaces SSO (Single Sign-On) para que sus usuarios puedan acceder fácilmente a Multiclinica sin necesidad de autenticarse nuevamente. Estos enlaces simplifican la experiencia de inicio de sesión y permiten una transición fluida entre su sistema y Multiclinica.

Referencias:

- [Especificación de generación de links SSO](https://github.com/AtrysGlobal/integrations-sdk/wiki/Generate-SSO-Link).
