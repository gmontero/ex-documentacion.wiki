![https://apidoc.bsalelab.com/](https://i.imgur.com/L54YXTi.png)
[**### Clic aquí para ir!**](https://apichile.bsalelab.com/)

## Enviar un GET

```ruby
require 'net/http'
require 'openssl'
require 'json'

url = 'https://api.bsale.cl/v1/clients.json'
uri = URI.parse(url)
http = Net::HTTP.new(uri.host, uri.port)

# Activa SSL
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Get.new(uri.request_uri)

# Configura cabeceras
request['Content-Type'] = 'application/json'
request['access_token'] = 'tu token de acceso'
response = http.request(request)
respuesta = JSON.parse(response.body)

#Esto es sólo para poder visualizar lo que se está retornando
puts respuesta
```

## Enviar un POST

```ruby
require 'net/http'
require 'openssl'
require 'json'

url = 'https://api.bsale.cl/v1/clients.json'

estructura_json = {
    :firstName => 'Carlos',
    :lastName => 'Rojas',
    :code =>  '1-9'
}

uri = URI.parse(url)
http = Net::HTTP.new(uri.host, uri.port)

# Activa SSL
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(uri.request_uri)

# Configura cabeceras
request['Content-Type'] = 'application/json'
request['access_token'] = 'tu token de acceso'

#Parametros
request.body = estructura_json.to_json

response = http.request(request)
respuesta = JSON.parse(response.body)

#Esto es sólo para poder visualizar lo que se está retornando
puts respuesta
```