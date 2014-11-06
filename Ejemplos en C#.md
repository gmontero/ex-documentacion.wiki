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
                Console.WriteLine("Haciendo una peticion al servio de clientes....");

                //se define la url del método de la api.
                string url = "https://api.bsale.cl/v1/clients.json";
                string token = "tu token de acceso";

                //Se configura la peticion.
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