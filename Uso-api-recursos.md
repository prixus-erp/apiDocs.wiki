# **Inicio: Autenticación en la API de Recursos**
Para acceder a los recursos en la API de Recursos en panama.prixuserp.cl, primero debes obtener un token de acceso válido utilizando el protocolo OAuth 2. Una vez que tengas el token de acceso, podrás utilizarlo para autorizar tus solicitudes a los endpoints de la API.

## **1. Obtener credenciales de autenticación:****
Para obtener un token de acceso, sigue estos pasos:

Cliente: Se te proporcionarán un clientId y un clientSecret por parte de la plataforma. Estas credenciales deben mantenerse seguras y privadas.

Usuario: Utiliza tus credenciales existentes de usuario (user id y user password) asignadas durante el registro como administrador en la plataforma.

## **2. Solicitar un token de acceso:**
Envía una solicitud POST al endpoint /oauth2/v4/client_credentials/get_token con las siguientes credenciales en el cuerpo de la solicitud:

`{`
  `"clientId": "tu_clientId",`
  `"clientSecret": "tu_clientSecret",`
  `"userId": "tu_userId",`
  `"userPassword": "tu_userPassword"`
`}`

Reemplaza "tu_clientId", "tu_clientSecret", "tu_userId" y "tu_userPassword" con tus propias credenciales proporcionadas por la plataforma.

## **3. Obtener y utilizar el token de acceso:**
Si la autenticación es exitosa, recibirás un token de acceso en la respuesta de la solicitud. Este token debe incluirse en el encabezado de autorización (Authorization) en todas tus solicitudes a los endpoints protegidos de la API, utilizando el esquema "Bearer".

Ejemplo de encabezado de autorización:

`Authorization: Bearer tu_token_de_acceso`

Una vez que hayas obtenido y configurado correctamente tu token de acceso, estarás listo para realizar solicitudes a los endpoints de la API de Recursos.
