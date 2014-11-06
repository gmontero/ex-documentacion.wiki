## Enviar un GET

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package testbsale;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.MalformedURLException;
import org.apache.http.HttpResponse;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.DefaultHttpClient;

/**
 *
 * @author carlos
 */
public class Testbsale {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {

        String error;
        try {
            // Url base de la API
            String url = "https://api.bsale.cl/v1/clients.json";

            // Inicia el cliente
            DefaultHttpClient httpClient = new DefaultHttpClient();
            HttpGet request = new HttpGet(url);

            // Configura cabeceras
            request.setHeader("access_token", "tu token de acceso");
            request.setHeader("Accept-Type", "application/json");
            request.setHeader("Content-Type", "application/json");

            HttpResponse response = httpClient.execute(request);

            BufferedReader br = new BufferedReader(
                    new InputStreamReader((response.getEntity().getContent())));

            //Esto es sólo para poder visualizar lo que se está retornando
            String output;
            System.out.println("Respuesta de Bsale: \n");
            while ((output = br.readLine()) != null) {
                System.out.println(output);
            }

            httpClient.getConnectionManager().shutdown();

        } catch (MalformedURLException e) {

            e.printStackTrace();

        } catch (IOException e) {

            e.printStackTrace();
        }
    }

}

```