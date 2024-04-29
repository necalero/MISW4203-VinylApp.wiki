> Sección libre para contenido de iteración.

## Link APK
[APK Link](https://drive.google.com/file/d/1JaxgIUviK2f2i1FtQjYJAGERS4LNow5G/view?usp=sharing)

## Diagramas de arquitectura

### Diagrama de componentes

![Modelo de componentes Vinilos Iteración 1](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/8bc3c1c5-d25d-44d6-b931-160412a24e04)

### Diagrama de clases

![class-diagram](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/c8f8d920-37d5-4493-b93e-d7268325d9b2)

### Diagrama de paquetes
![diagrama drawio](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/c86142ff-b110-4537-b506-680767a70a60)



![apcake2024 drawio](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/b8f3efd7-1d33-4cf1-bbc2-64cefbe17e1c)


## Estrategia de Pruebas
Puede acceder al documento de la estrategia de pruebas en [este enlace](https://uniandes-my.sharepoint.com/:w:/g/personal/ne_calero_uniandes_edu_co/ESDuKFGrZxhMuCmuLGrS2vsBMoOtrgc2PFoDIV5hfwzBLg?e=VIuJnd).

### Resultado pruebas E2E

Las pruebas E2E de listado de artistas como de Detalle de Listado de artistas fueron exitosas como se ve a continuación:

![Captura de pantalla 2024-04-28 a la(s) 12 52 41](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/37e4e36e-9ec7-4f82-a94c-14c796414bfa)


### Pruebas unitarias

En las pruebas unitarias realizadas en VinylApiTest2, se pueden observar varias conclusiones:

1. Mocking Retrofit y el servidor web:  Se utiliza MockWebServer de OkHttp para simular un servidor web que proporciona respuestas falsas para las solicitudes HTTP realizadas por Retrofit. Esto permite probar el comportamiento de la API sin depender de un servidor real, lo que hace que las pruebas sean más predecibles y consistentes.

2. Uso de coroutines: Se utiliza runBlocking para ejecutar las pruebas de forma síncrona mientras se espera una respuesta de la red. Esto permite que las pruebas sean más concisas y fáciles de entender, ya que se pueden escribir de manera secuencial, como si fueran código real.

3. Asertaciones sobre los datos de los álbumes: Se verifican las propiedades de los álbumes obtenidos de la respuesta de la API, como el ID, el nombre, el género, el sello discográfico y la fecha de lanzamiento. Estas aserciones aseguran que los datos devueltos por la API sean los esperados y que no hayan sido modificados durante el proceso de solicitud y respuesta.

4. Verificación de la respuesta HTTP: Se verifica que la respuesta de la API tenga un código de estado HTTP 200, lo que indica que la solicitud se procesó correctamente. Esto garantiza que la API esté disponible y pueda manejar las solicitudes entrantes de manera adecuada.

<img width="1243" alt="image" src="https://github.com/necalero/MISW4203-VinylApp/assets/94814368/f56116a4-9968-48e1-a618-28e1b719e5c0">

