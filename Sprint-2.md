## Link APK
[APK](https://drive.google.com/file/d/10DRTZ6Pa8yz80St7bahi6ZeI8qARL9rI/view?usp=sharing)

### [Reunión Semana 5](https://youtu.be/YyTvcwGKZNg)
### [Reunión Semana 6](https://youtu.be/d5KeVw2-kcs)

# Micro-optimizaciones
Luego de ejecutar la herramienta de inspección de código de Android Studio, se encuentran las siguientes oportunidades de optimización:

![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/8bca027f-6b86-4971-9811-aecd4672d6d2)

Se procede a eliminar los recursos que no están siendo utilizados, así como remover anidaciones innecesarias.

En especifico:
- Se remueve una declaración redundante en el fragmento de lista de coleccionistas:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/25966911-39b9-4d1b-b6ba-a68976501c8a)

- Se remueve una declaración redundante en el fragmento de lista de músicos:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/9da8c4f1-8dd7-4e95-b169-00e6be2f1fb6)

- Se remueve anidación innecesaria en el fragmento que representa el item de coleccionistas:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/3dcb95ae-b778-453d-b3ac-ca42f1e1aad0)

- Se remueven los colores no usados:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/503329df-3619-4d1d-b7a2-4b07b8ffad34)

- Se remueve el recurso no utilizado 'R.layout.content_main'
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/b4a2ead9-f4ec-4a13-9f51-b7d71d051747)

- Se remueve el menu no utilizado 'R.menu.menu_main'
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/9504d776-625d-4cf7-b78f-8fd0b5937d87)

Tras haber realizado modificaciones dentro del codigo nuevamente se procede a inspeccionar el codigo con Lint y se obtienen los siguientes resultados:  

![Captura de pantalla 2024-05-12 a la(s) 6 51 25 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/59cec07b-673f-45af-890b-c062fb97c48b)

Dentro del package recursos se encontraban diferentes archivos dimens.xml que no estaban siendo utilizados dentro del codigo y que causaban que la construccion de la aplicación fuera más lenta. 
* Los recursos fueron eliminados del paquete: 
![Captura de pantalla 2024-05-12 a la(s) 6 51 31 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/0019168c-8b30-4b2d-a185-f96b98178ee7)


Dentro del procesamiento de los datos recibidos desde el servidor tambien se decidio hacer modificaciones de tal manera que se lograra optimizar el codigo: 

Codigo original: 

![Captura de pantalla 2024-05-12 a la(s) 7 07 59 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/4bc45f0e-96e2-4c19-b7d0-bd2d719b8e14)

* Se  cambio el registro de errores en el método onFailure() a un nivel de registro más alto (Log.e() ) para que los errores sean más notables y fáciles de identificar en los registros.
* Uso de elvis operator (?:): se uso el elvis operator para proporcionar un valor predeterminado en caso de que response.body() sea nulo.

![Captura de pantalla 2024-05-12 a la(s) 7 12 21 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/f53ccd1c-433f-4c1e-b4e1-ea525f87bd3d)

Se uso "also" para realizar operaciones adicionales en la lista de álbumes: En lugar de asignar la lista de álbumes directamente y luego realizar operaciones adicionales, se uso la función also para realizar estas operaciones mientras mantienes la fluidez del código.

Codigo original: 
![Captura de pantalla 2024-05-12 a la(s) 3 55 58 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/314f2f74-4255-4e40-b884-0d16e7524c44)

Optimizado: 
![Captura de pantalla 2024-05-12 a la(s) 7 16 04 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/28198e37-0f4b-4f6e-8133-345d299f913b)





> Para ver la lista completa de micro opitmizaciones, consulte la rama 'micro-opts'

# Buenas prácticas para consumo de memoria

Se procede a utiliza CacheManager implementando un nuevo archivo llamado CacheManager. Este se encarga de agregar a Cache los datos que se obtienen de la red.

![Captura de pantalla 2024-05-12 a la(s) 17 40 01](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/53b09175-a76b-42e6-aadd-7231bb858c10)

Luego se procede a cambiar los ViewModels, que es donde se hace la obtención de los datos de la red, para que obtengan datos de la red solamente si estos datos no están en caché.

![Captura de pantalla 2024-05-12 a la(s) 17 41 41](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/4adc67d8-7a91-49f7-a6bd-c8a33d0bf787)

De esta forma se realiza una buena práctica aprovechando el uso de memoria para que sea más rápido el cargue de los diferentes ítems.

# Buenas prácticas para evitar ANR's
Se cambió el manejo de peticiones a servicios externos para hacerlo por medio de coroutines. 
Para poder lograrlo se siguío el siguiente paso a paso:
1. Cambiar la interface del API para recibir el valor con un suspend
`    @GET("musicians")
    suspend fun getMusicians(): List<Musician>
`
2. Crear un enum para manejar los cambios de estados de la UI dependiendo de la respuestas del API
`    enum class LoadState {
        Loading, Success, Error
    }
`
3. Cambiar la forma de consumir el API para que maneje un consumo asíncrono
`    fun getMusicians() {
        viewModelScope.launch {
            try {
                _musiciansLoadState.value = LoadState.Loading
                val musicians = RetrofitInstance.api.getMusicians()
                _musiciansLiveData.value = musicians
                _musiciansLoadState.value = LoadState.Success
            } catch (e: IOException) {
                _musiciansLoadState.value = LoadState.Error
            } catch (e: HttpException) {
                _musiciansLoadState.value = LoadState.Error
            }
        }
    }
`

Al modificar la clase MusicianViewModel para utilizar funciones suspendidas de Retrofit y coroutines dentro de viewModelScope, se consiguen múltiples beneficios que mejoran tanto la arquitectura como la experiencia de usuario de la aplicación. Este cambio permite que las operaciones de red se ejecuten de manera asíncrona fuera del hilo principal, evitando bloqueos y ANRs, lo que resulta en una interfaz más fluida y responsiva. Al usar viewModelScope, se garantiza que todas las tareas asíncronas se cancelen automáticamente cuando el ViewModel se destruye, lo que ayuda a prevenir fugas de memoria. Además, el manejo de estados de carga y errores es más directo y seguro, permitiendo una gestión más clara y reactiva de la UI, y reduciendo el riesgo de inconsistencias en los datos. Este enfoque simplifica el código al eliminar la necesidad de manejar Call<T> directamente, y facilita la implementación de patrones de diseño robustos y mantenibles.




## Reflexión Estimación Sprint 1

Durante el proceso de planificación del proyecto, realizamos una estimación para el sprint 1 en base a la información y los recursos disponibles en ese momento. Decidimos abordar dos historias de usuario en ese sprint, lo que nos permitió concentrarnos en desarrollar y perfeccionar un conjunto inicial de funcionalidades de nuestra aplicación.

Al finalizar el sprint 1, observamos que logramos completar satisfactoriamente las historias de usuario planificadas dentro del tiempo estimado. Esto nos proporcionó una base sólida para avanzar al sprint 2 con una comprensión más clara de nuestros procesos de trabajo y de los desafíos específicos del proyecto.

Al revisar retrospectivamente nuestra estimación para el sprint 1, consideramos que fue adecuada y beneficiosa para el progreso general del proyecto. Nos permitió establecer una base sólida para el desarrollo futuro, lo que ha facilitado la implementación de tres historias de usuario en el sprint 2. Esta experiencia valida nuestra capacidad para estimar eficazmente las tareas del proyecto y nos proporciona confianza para abordar futuros sprints con un enfoque similar.

En resumen, la estimación realizada para el sprint 1 fue fundamental para iniciar nuestro proyecto con el pie derecho y nos ha permitido avanzar de manera constante y eficiente en el desarrollo de nuestra aplicación.


# Perfilamiento de la app
El perfilamiento de una aplicación en Android Studio es una práctica importante para identificar y analizar el rendimiento de la aplicación, incluyendo el uso de memoria y CPU.

* El perfilamiento nos ayudo  a identificar áreas de la aplicación que pueden estar causando un rendimiento deficiente, como una alta utilización de la CPU o un uso excesivo de memoria. Esto puede ser especialmente útil durante el desarrollo para optimizar la aplicación y mejorar la experiencia del usuario.

* El perfilamiento permite identificar cómo se están utilizando los recursos del dispositivo, como la memoria y la CPU, para que puedan ser utilizados de manera más eficiente. Esto puede ayudar a reducir el consumo de batería y mejorar la estabilidad general de la aplicación.

### Uso de memoria 

Un uso de memoria de 48 MB puede considerarse razonable dependiendo del tipo de aplicación y el contexto en el que se está ejecutando. Es importante monitorear el uso de memoria para asegurarse de que la aplicación no esté causando problemas de rendimiento debido a fugas de memoria o asignaciones excesivas de memoria.

<img width="1257" alt="Captura de pantalla 2024-05-12 a la(s) 7 43 32 p m" src="https://github.com/necalero/MISW4203-VinylApp/assets/94814368/7f0fd95a-b900-4e43-8767-bc36433711f2">

### Uso de CPU 
<img width="1240" alt="Captura de pantalla 2024-05-12 a la(s) 7 42 57 p m" src="https://github.com/necalero/MISW4203-VinylApp/assets/94814368/b91ebf38-6f28-4555-b2b6-479c804d3683">

El mayor consumo de CPU se dio durante el building de la aplicación, el consumo maximo fue del 45% de la CPU, lo cual puede significar que se pueden buscar opciones de mejoras durante esta etapa, para optimizar el proceso de construcción para reducir el uso de CPU y mejorar la eficiencia del desarrollo. 



