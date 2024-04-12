## **1. Descripción general:**
La autenticación en nuestra API se basa en el protocolo OAuth 2. OAuth 2 es un protocolo estándar de la industria que permite a las aplicaciones obtener acceso limitado a los recursos en un servidor en nombre del propietario de esos recursos, sin necesidad de compartir sus credenciales.

## **2. Métodos de autenticación compatibles:**
Nuestra API admite el flujo de Client Credentials de OAuth 2. Este flujo se utiliza cuando la aplicación cliente necesita acceder a recursos propios, en lugar de acceder a recursos en nombre de un usuario final.

## **3. Cómo obtener credenciales de autenticación:**
Los clientes pueden obtener credenciales de autenticación enviando una solicitud al endpoint /oauth2/v4/client_credentials/get_token con el siguiente cuerpo:

`{
  "clientId": "string",
  "clientSecret": "string",
  "userId": "string",
  "userPassword": "string"
}
`

El clientId y el clientSecret serán proporcionados directamente al cliente por nuestra plataforma. Los usuarios deben utilizar sus credenciales existentes (user id y user password) que se les asignaron durante el proceso de registro como administradores.

## **4. Proceso de autenticación:**
Para autenticarse utilizando el flujo de Client Credentials de OAuth 2, los clientes deben seguir estos pasos:

Obtener el clientId y el clientSecret de nuestra plataforma.
Incluir el clientId, el clientSecret, el userId y el userPassword en el cuerpo de la solicitud al endpoint [oauth2/v4/client_credentials/get_token](https://obus.prixuserp.cl).
El servidor validará las credenciales y responderá con un token de acceso si la autenticación es exitosa.

## **5. Consideraciones de seguridad:**
Proteger las credenciales: Asegúrate de que tanto las credenciales del cliente como las del usuario se manejen de forma segura y se almacenen de manera adecuada en el lado del cliente.
Uso de HTTPS: Siempre utiliza conexiones HTTPS para todas las solicitudes a fin de cifrar la comunicación entre el cliente y el servidor y proteger las credenciales durante la transmisión.