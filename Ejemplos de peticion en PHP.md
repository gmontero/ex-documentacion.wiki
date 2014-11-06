## Enviar un GET

```php
        <?php
            $url='https://api.bsale.cl/v1/clients.json';
            $access_token='tu token de acceso';


            // Inicializa cURL
            $session = curl_init($url);


            // Indica a cURL que retorne data
            curl_setopt($session, CURLOPT_RETURNTRANSFER, true);

            // Setea cabeceras
            $headers = array(
                'access_token: ' . $access_token,
                'Accept: application/json',
                'Content-Type: application/json'
            );
            curl_setopt($session, CURLOPT_HTTPHEADER, $headers);

            // Execute cURL on the session handle
            $response = curl_exec($session);
            $code = curl_getinfo($session, CURLINFO_HTTP_CODE);

            // Cierra la sesion cURL
            curl_close($session);

            //Esto es sólo para poder visualizar lo que se está retornando
            print_r($response);
        ?>
```

## Enviar un POST

```php
        <?php
            $url='https://api.bsale.cl/v1/clients.json';
            $access_token='tu token de acceso';

            $estructura_json = array(
                        'firstName' => 'Carlos',
                        'lastName' => 'Rojas',
                        'code' =>  '1-9'
            );

            // Parsea a JSON
            $data =  json_encode( $estructura_json );

            // Inicializa cURL
            $session = curl_init($url);


            // Indica a cURL que retorne data
            curl_setopt($session, CURLOPT_RETURNTRANSFER, true);

            // Activa SSL
            curl_setopt($handle, CURLOPT_SSL_VERIFYHOST, true);

            // Setea cabeceras
            $headers = array(
                'access_token: ' . $access_token,
                'Accept: application/json',
                'Content-Type: application/json'
            );
            curl_setopt($session, CURLOPT_HTTPHEADER, $headers);

            // Indica que se va ser una peticion POST
            curl_setopt($session, CURLOPT_POST, true);

            // Agrega parametros
            curl_setopt($session, CURLOPT_POSTFIELDS, $data);

            // Executa cURL
            $response = curl_exec($session);
            $code = curl_getinfo($session, CURLINFO_HTTP_CODE);

            // Cierra la sesion cURL
            curl_close($session);

            //Esto es sólo para poder visualizar lo que se está retornando
            print_r($response);
        ?>
```