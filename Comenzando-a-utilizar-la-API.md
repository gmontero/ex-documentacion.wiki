## Seguridad

Para autenticar una petición se utiliza un **token de acceso**, el cual deberá acompañar cada llamada en la cabecera de la petición. Dado que que la API se encuentra en estado "Beta", el token deberá ser solicitado al equipo de Bsale (support@imaginex.cl).

Es importante notar que este **token** es único para cada empresa/usuario.

## Enviar un Request

Las peticiones son HTTP REST por lo que se debe especificar el método que se va a utilizar, junto al método se debe enviar en la cabecera de la petición el token de acceso que permite la autentificación en la API.

* GET, para obtener información de un recurso.
* POST, para crear un recurso.
* PUT, para modificar un recurso.
* DELETE, para eliminar un recurso.

Un ejemplo de petición utilizando [cURL] seria:

```sh
curl -i -H "access_token: tutokendeacceso" -X GET https://api.bsale.cl/v1/clients.json
```
[cURL]:http://curl.haxx.se/