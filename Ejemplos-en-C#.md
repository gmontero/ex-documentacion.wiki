![https://apidoc.bsalelab.com/](https://i.imgur.com/L54YXTi.png)
[https://apidoc.bsalelab.com/[https://i.imgur.com/L54YXTi.png|alt=APIDOC]]
[API DOC](https://apidoc.bsalelab.com/)
## Enviar un GET

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Net;
using System.IO;
using Newtonsoft.Json;


namespace get_bsale_api
{
    class Program
    {
        static void Main(string[] args)
        {
            {
                Console.WriteLine("Haciendo una petición al servio de clientes....");

                //se define la url del método de la api.
                string url = "https://api.bsale.cl/v1/clients.json";
                string token = "tu token de acceso";

                //Se configura la petición.
                HttpWebRequest peticion;
                peticion = WebRequest.Create(url) as HttpWebRequest;
                peticion.Headers.Add("access_token", token);
                peticion.ContentType = "application/json; charset=utf-8";
                peticion.Method = "GET";

                // Respuesta
                try
                {
                    HttpWebResponse respuesta = peticion.GetResponse() as HttpWebResponse;
                    //Si la peticion fue correcta
                    if ((int)respuesta.StatusCode == 200)
                    {
                        var reader = new StreamReader(respuesta.GetResponseStream());
                        string s = reader.ReadToEnd();
                        var arr = JsonConvert.DeserializeObject(s);
                        Console.WriteLine(arr.ToString());
                        Console.ReadLine();
                    }
                    else
                    {
                        Console.WriteLine("error");
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine(ex.Message);
                }

            }
        }
    }
}
```

## Enviar un POST

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Net;
using System.IO;
using System.Dynamic;
using Newtonsoft.Json;

namespace http_post_console_csharp
{
    class Program
    {
        static void Main(string[] args)
        {
            //Se define la estructura JSON de forma dinámica.
            dynamic documento = new ExpandoObject();
            documento.documentTypeId = 5;
            documento.emissionDate = "1431475200";
            documento.expirationDate = "1434153600";
            documento.declareSii = 0;

            dynamic cliente = new ExpandoObject();
            cliente.code = "1-9";
            cliente.city = "Puerto Varas";
            cliente.company = "Compañia chilena de software Imaginex";
            cliente.municipality = "Puerto Varas";
            cliente.activity = "Producción de software";
            cliente.address = "O'higgins 154";

            dynamic detalles = new List<dynamic>();
            detalles.Add(new ExpandoObject());
            detalles[0].comment = "Pantalon niño rojo";
            detalles[0].netUnitValue = 1000;
            detalles[0].quantity = 1;
            detalles[0].taxId = "[1]";
            detalles[0].discount = 0;

            documento.client = cliente;
            documento.details = detalles;

            //Se serializa el objeto a JSON
            string json_data = JsonConvert.SerializeObject(documento);
            Console.WriteLine(json_data);

            //Se define la url del método de la api.
            string url = "https://api.bsale.cl/v1/documents.json";
            string token = "tu token de acceso";
                       
            //Se configura la petición.
            HttpWebRequest peticion;
            peticion = WebRequest.Create(url) as HttpWebRequest;
            peticion.Headers.Add("access_token", token);
            peticion.ContentType = "application/json; charset=utf-8";
            peticion.Method = "POST";

            //Body de la petición
            using (var streamWriter = new StreamWriter(peticion.GetRequestStream()))
            {
                streamWriter.Write(json_data);
                streamWriter.Flush();
                streamWriter.Close();
            }

            try
            {
                // Respuesta
                HttpWebResponse respuesta = peticion.GetResponse() as HttpWebResponse;
                //Si la peticion fue correcta
                if ((int)respuesta.StatusCode == 201)
                {
                    var reader = new StreamReader(respuesta.GetResponseStream());
                    string s = reader.ReadToEnd();
                    var arr = JsonConvert.DeserializeObject(s);
                    Console.WriteLine(arr.ToString());
                    Console.ReadLine();
                }
                else
                {
                    Console.WriteLine("error");
                    Console.ReadLine();
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                Console.ReadLine();
            }
        }
    }
}
```