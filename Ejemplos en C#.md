## Enviar un GET

```csharp
using System;
using System.Net;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.IO;
using Newtonsoft.Json;

namespace cliente_api
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            //se define la url del método de la api.
            string url_servicio = "https://api.bsale.cl/v1/clients.json";
            string token = "tu token de acceso";

            //Se configura la peticion.
            HttpWebRequest peticion;
            peticion = WebRequest.Create(url_servicio) as HttpWebRequest;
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
                    resultado.Text = arr.ToString();
                }
                else {
                    MessageBox.Show("error");
                }
            }
            catch (Exception ex) {
                MessageBox.Show(ex.Message);
            }

        }
    }
}

```