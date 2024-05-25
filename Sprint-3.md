

### Reunión Semana 7
Para ver la reunión de la semana 7 haz [click aquí](https://youtu.be/pE_sCOAF47U)

### Reunión Semana 8
Para ver la reunión de la semana 8 haz [click aquí](https://youtu.be/PNuij5faN2M)

## Diagramas de arquitectura
Los diagramas actualizados se ven a continuación:

### Diagrama de componentes

![Modelo de componentes Vinilos Iteración 1](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/8bc3c1c5-d25d-44d6-b931-160412a24e04)

### Diagrama de clases

![class-diagram](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/c8f8d920-37d5-4493-b93e-d7268325d9b2)

### Diagrama de paquetes
![diagrama drawio](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/c86142ff-b110-4537-b506-680767a70a60)


# Accesibilidad

## Analisis utilizando Accesibility Scanner

Para realizar el primer analisis de accesibilidad se utiliza la aplicación _Prueba de Accesibilidad_ de Google. Al ejecutar una grabación sobre todos los flujos posibles de la aplicación, se obtiene el siguiente analisis:

![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/634da9a9-98dd-4db8-a85e-0c9762a9007d)

Como se puede observar, solo se obtiene una sugerencia mediante este metodo. La sugerencia indica que se debe cambiar el contraste de uno de los elementos en la lista de albumes:

![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/6dec3b00-e4d5-4275-ad88-d802385b5497)

Sin embargo, esta sugerencia es omitida debido a que la diferencia de contraste encontrada es dentro de la misma caratula del album, por lo que no depende de la aplicación.

## Analisis utilizando TalkBack para probar la lectura de la pantalla
Al utilizar la herramienta TalkBack, se hacen los siguientes hallazgos:
1. **Número en lista de coleccionistas se lee incorrectamente**
   - **Descripción del Problema:** Cuando se navega por la lista de coleccionistas, los números asociados a cada coleccionista no se leen correctamente por TalkBack.
   - **Impacto:** Los usuarios pueden tener dificultades para comprender la información presentada, lo que afecta la usabilidad de la aplicación.
   - **Recomendación:** Asegurarse de que los números sean anunciados correctamente en su totalidad y no de forma fragmentada.
   - **Evidencia:**  
     ![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/24ca3d32-8012-400b-9f6a-6ffd41de25c8)

     *Figura 1: Número en lista de coleccionistas leído Tres mil quinientos dos millones cuatrocientos cincuenta y siete mil ochocientos noventa y seis.*


2. **Se requiere un botón para navegar a la pantalla anterior de manera más fácil**
   - **Descripción del Problema:** No hay un botón claro y accesible para regresar a la pantalla anterior.
   - **Impacto:** Los usuarios pueden tener dificultades para navegar de manera eficiente por la aplicación al utilizar TalkBack.
   - **Recomendación:** Añadir un botón de "Regresar" que sea fácilmente localizable y utilizable con TalkBack.
   - **Evidencia:**  
     ![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/3e5138b3-aaa7-49de-8188-f7f2c0638470)

     *Figura 2: Se requiere un botón de "Regresar" para una navegación más fácil*


3. **Lectura de álbumes en la lista de álbumes**
   - **Descripción del Problema:** Los álbumes en la lista se leen correctamente y como elementos activables, pero no se menciona que son álbumes antes de leer el nombre.
   - **Impacto:** La información puede no ser clara inmediatamente para los usuarios.
   - **Recomendación:** Modificar la lectura de TalkBack para que indique el tipo de elemento antes del nombre, por ejemplo, "Álbum YHLQMDLG" en lugar de solo "YHLQMDLG".
   - **Evidencia:**  
     ![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/f37b147f-dfb7-4f44-90d4-51c672216529)

4. **Lectura de fechas en el detalle del artista**
   - **Descripción del Problema:** La fecha en el detalle del artista se lee de manera demasiado específica, dígito por dígito, en lugar de como una fecha completa.
   - **Impacto:** Esto puede dificultar la comprensión de las fechas para los usuarios.
   - **Recomendación:** Configurar TalkBack para que lea las fechas como una sola entidad, utilizando un formato de fecha estándar y claro.
   - **Evidencia:**  
     ![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/bfba08a5-c0ac-4783-9c67-e456cca17d25)



## Analisis utilizando un analizador estático 
Al utilizar el analizador estático de código para encontrar los puntos de mejora para accesibilidad, se halla que todos los puntos de mejora están relacionados a imagenes sin _ContentDescription_:

![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/ac0400bb-eb8a-40c8-8985-9443f3b8da0a)

Al observar uno de los puntos de mejora detalladamente, se ve que no hay el atributo _ContentDescription_:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/3faff8ae-c870-44fd-b839-f757bde5bb76)


Esto sucede en todos los puntos de mejora encontrados.

## Conclusiones de accesibilidad
Se trabajarán todos los puntos de mejora encontrados sobre la rama _accesibility_.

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



# Estrategia de pruebas

## Pruebas de reconocimiento (Monkey)

Primero se hicieron los Monkey test poniendo en el flag -v el valor de 100 y el resultado es el que se ve a continuación:

```
adb shell monkey -p com.vinyl.app -v 100
  bash arg: -p
  bash arg: com.vinyl.app
  bash arg: -v
  bash arg: 100
args: [-p, com.vinyl.app, -v, 100]
 arg: "-p"
 arg: "com.vinyl.app"
 arg: "-v"
 arg: "100"
data="com.vinyl.app"
:Monkey: seed=1716575702765 count=100
:AllowPackage: com.vinyl.app
:IncludeCategory: android.intent.category.LAUNCHER
:IncludeCategory: android.intent.category.MONKEY
// Event percentages:
//   0: 15.0%
//   1: 10.0%
//   2: 2.0%
//   3: 15.0%
//   4: -0.0%
//   5: -0.0%
//   6: 25.0%
//   7: 15.0%
//   8: 2.0%
//   9: 2.0%
//   10: 1.0%
//   11: 13.0%
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Trackball (ACTION_MOVE): 0:(0.0,4.0)
:Sending Touch (ACTION_DOWN): 0:(637.0,23.0)
:Sending Touch (ACTION_UP): 0:(617.1328,19.362305)
    // Allowing start of Intent { cmp=com.vinyl.app/.activities.MusicianListActivity } in package com.vinyl.app
:Sending Trackball (ACTION_MOVE): 0:(-3.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(-5.0,-1.0)
:Sending Trackball (ACTION_MOVE): 0:(-1.0,1.0)
:Sending Touch (ACTION_DOWN): 0:(168.0,579.0)
:Sending Touch (ACTION_UP): 0:(142.9707,567.4824)
:Sending Touch (ACTION_DOWN): 0:(182.0,334.0)
:Sending Touch (ACTION_UP): 0:(178.89941,329.85352)
    // Allowing start of Intent { cmp=com.vinyl.app/.activities.MusicianDetailActivity } in package com.vinyl.app
:Sending Trackball (ACTION_MOVE): 0:(0.0,-3.0)
:Sending Trackball (ACTION_MOVE): 0:(-1.0,3.0)
Events injected: 100
:Sending rotation degree=0, persist=false
:Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0
## Network stats: elapsed time=8543ms (0ms mobile, 0ms wifi, 8543ms not connected)
// Monkey finished
```

Se vio con esto que los movimiento eran muy pocos, por lo que se puso luego -v 1000. De la siguiente manera:

```
adb shell monkey -p com.vinyl.app -v 1000
  bash arg: -p
  bash arg: com.vinyl.app
  bash arg: -v
  bash arg: 1000
args: [-p, com.vinyl.app, -v, 1000]
 arg: "-p"
 arg: "com.vinyl.app"
 arg: "-v"
 arg: "1000"
data="com.vinyl.app"
:Monkey: seed=1716718989109 count=1000
:AllowPackage: com.vinyl.app
:IncludeCategory: android.intent.category.LAUNCHER
:IncludeCategory: android.intent.category.MONKEY
// Event percentages:
//   0: 15.0%
//   1: 10.0%
//   2: 2.0%
//   3: 15.0%
//   4: -0.0%
//   5: -0.0%
//   6: 25.0%
//   7: 15.0%
//   8: 2.0%
//   9: 2.0%
//   10: 1.0%
//   11: 13.0%
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Touch (ACTION_DOWN): 0:(124.0,784.0)
:Sending Touch (ACTION_UP): 0:(35.648438,763.98926)
:Sending Trackball (ACTION_MOVE): 0:(2.0,-1.0)
:Sending Touch (ACTION_DOWN): 0:(367.0,882.0)
:Sending Touch (ACTION_UP): 0:(363.09668,887.03125)
:Sending Trackball (ACTION_MOVE): 0:(-2.0,2.0)
:Sending Touch (ACTION_DOWN): 0:(184.0,995.0)
:Sending Touch (ACTION_UP): 0:(191.61328,1022.041)
:Sending Touch (ACTION_DOWN): 0:(891.0,2007.0)
:Sending Touch (ACTION_UP): 0:(887.4717,2000.7344)
:Sending Touch (ACTION_DOWN): 0:(640.0,266.0)
:Sending Touch (ACTION_UP): 0:(641.2363,271.0879)
:Sending Touch (ACTION_DOWN): 0:(629.0,2058.0)
:Sending Touch (ACTION_UP): 0:(644.5498,2082.997)
:Sending Trackball (ACTION_MOVE): 0:(0.0,-4.0)
    // Rejecting start of Intent { cmp=com.google.android.apps.nexuslauncher/com.android.launcher3.proxy.ProxyActivityStarter } in package com.google.android.apps.nexuslauncher
:Sending Touch (ACTION_DOWN): 0:(536.0,721.0)
:Sending Touch (ACTION_UP): 0:(537.9453,731.0801)
:Sending Trackball (ACTION_MOVE): 0:(2.0,-1.0)
    //[calendar_time:2024-05-23 20:40:11.145  system_uptime:1924523]
    // Sending event #100
:Sending Touch (ACTION_DOWN): 0:(731.0,685.0)
:Sending Touch (ACTION_UP): 0:(725.00586,678.00195)
:Sending Touch (ACTION_DOWN): 0:(622.0,1676.0)
:Sending Touch (ACTION_UP): 0:(658.19727,1617.3975)
:Sending Touch (ACTION_DOWN): 0:(645.0,1480.0)
:Sending Touch (ACTION_UP): 0:(657.501,1476.5967)
:Sending Touch (ACTION_DOWN): 0:(645.0,1472.0)
:Sending Touch (ACTION_UP): 0:(678.14844,1494.835)
:Sending Touch (ACTION_DOWN): 0:(24.0,1155.0)
:Sending Touch (ACTION_UP): 0:(4.5283203,1150.1943)
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Touch (ACTION_DOWN): 0:(907.0,351.0)
:Sending Touch (ACTION_UP): 0:(904.8008,343.46387)
:Sending Touch (ACTION_DOWN): 0:(902.0,1531.0)
:Sending Touch (ACTION_UP): 0:(903.0537,1529.418)
:Sending Touch (ACTION_DOWN): 0:(988.0,632.0)
:Sending Touch (ACTION_UP): 0:(980.2461,632.501)
:Sending Touch (ACTION_DOWN): 0:(292.0,1080.0)
:Sending Touch (ACTION_UP): 0:(264.14844,1084.3828)
    // Allowing start of Intent { cmp=com.vinyl.app/.activities.AlbumDetailActivity } in package com.vinyl.app
:Sending Trackball (ACTION_MOVE): 0:(2.0,-3.0)
:Sending Touch (ACTION_DOWN): 0:(756.0,548.0)
:Sending Touch (ACTION_UP): 0:(770.4346,541.69727)
:Sending Touch (ACTION_DOWN): 0:(831.0,1917.0)
:Sending Touch (ACTION_UP): 0:(825.52734,1919.8018)
:Sending Trackball (ACTION_MOVE): 0:(4.0,2.0)
:Sending Touch (ACTION_DOWN): 0:(1079.0,1907.0)
:Sending Touch (ACTION_UP): 0:(1063.8193,1936.9727)
:Sending Trackball (ACTION_MOVE): 0:(0.0,4.0)
    //[calendar_time:2024-05-23 20:40:16.951  system_uptime:1930246]
    // Sending event #200
:Sending Touch (ACTION_DOWN): 0:(766.0,618.0)
:Sending Touch (ACTION_UP): 0:(770.95215,617.5537)
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
    // Rejecting start of Intent { act=android.intent.action.CALL_BUTTON cmp=com.google.android.dialer/com.android.dialer.main.impl.MainActivity } in package com.google.android.dialer
:Sending Touch (ACTION_DOWN): 0:(71.0,2051.0)
:Sending Touch (ACTION_UP): 0:(56.591797,2044.0938)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,0.0)
:Sending Touch (ACTION_DOWN): 0:(416.0,873.0)
:Sending Touch (ACTION_UP): 0:(420.07617,860.0713)
:Sending Trackball (ACTION_MOVE): 0:(-2.0,1.0)
:Sending Touch (ACTION_DOWN): 0:(668.0,1215.0)
:Sending Touch (ACTION_UP): 0:(738.43945,1229.3955)
:Sending Touch (ACTION_DOWN): 0:(1007.0,1895.0)
:Sending Touch (ACTION_UP): 0:(1005.74805,1902.9756)
:Sending Touch (ACTION_DOWN): 0:(615.0,1786.0)
:Sending Touch (ACTION_UP): 0:(602.958,1783.1992)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(-1.0,0.0)
:Sending Touch (ACTION_DOWN): 0:(284.0,1203.0)
:Sending Touch (ACTION_UP): 0:(280.93555,1203.3945)
:Sending Touch (ACTION_DOWN): 0:(683.0,580.0)
:Sending Touch (ACTION_UP): 0:(681.6963,562.6924)
    //[calendar_time:2024-05-23 20:40:17.316  system_uptime:1930611]
    // Sending event #300
    //[calendar_time:2024-05-23 20:40:17.316  system_uptime:1930611]
    // Sending event #300
:Sending Trackball (ACTION_MOVE): 0:(-1.0,-3.0)
:Sending Touch (ACTION_DOWN): 0:(982.0,1367.0)
:Sending Touch (ACTION_UP): 0:(992.94727,1353.4082)
:Sending Touch (ACTION_DOWN): 0:(1031.0,197.0)
:Sending Touch (ACTION_UP): 0:(1032.4043,186.03613)
:Sending Touch (ACTION_DOWN): 0:(1038.0,1050.0)
:Sending Touch (ACTION_UP): 0:(1044.2246,1044.5186)
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Touch (ACTION_DOWN): 0:(524.0,971.0)
:Sending Touch (ACTION_UP): 0:(533.6074,975.9785)
:Sending Trackball (ACTION_MOVE): 0:(-4.0,-1.0)
:Sending Touch (ACTION_DOWN): 0:(661.0,1923.0)
:Sending Touch (ACTION_UP): 0:(660.88184,1929.1787)
:Sending Touch (ACTION_DOWN): 0:(1003.0,193.0)
:Sending Touch (ACTION_UP): 0:(1040.7773,143.25)
:Sending Trackball (ACTION_MOVE): 0:(-2.0,-1.0)
:Sending Touch (ACTION_DOWN): 0:(650.0,177.0)
:Sending Touch (ACTION_UP): 0:(661.9873,181.01367)
:Sending Touch (ACTION_DOWN): 0:(854.0,369.0)
:Sending Touch (ACTION_UP): 0:(840.1992,359.24902)
:Sending Touch (ACTION_DOWN): 0:(515.0,2110.0)
:Sending Touch (ACTION_UP): 0:(507.5088,2100.332)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,-4.0)
    //[calendar_time:2024-05-23 20:40:17.757  system_uptime:1931052]
    // Sending event #400
:Sending Touch (ACTION_DOWN): 0:(460.0,1507.0)
:Sending Touch (ACTION_UP): 0:(452.88184,1526.5576)
:Sending Touch (ACTION_DOWN): 0:(994.0,1572.0)
:Sending Touch (ACTION_UP): 0:(989.60156,1567.0332)
:Sending Touch (ACTION_DOWN): 0:(294.0,1386.0)
:Sending Touch (ACTION_UP): 0:(227.60156,1365.9873)
:Sending Touch (ACTION_DOWN): 0:(532.0,1422.0)
:Sending Touch (ACTION_UP): 0:(524.71875,1345.5293)
:Sending Touch (ACTION_DOWN): 0:(441.0,718.0)
:Sending Touch (ACTION_UP): 0:(434.93164,681.63574)
:Sending Touch (ACTION_DOWN): 0:(855.0,1900.0)
:Sending Touch (ACTION_UP): 0:(870.92285,1899.8398)
:Sending Touch (ACTION_DOWN): 0:(104.0,1944.0)
:Sending Touch (ACTION_UP): 0:(55.25,1820.2979)
:Sending Touch (ACTION_DOWN): 0:(196.0,1451.0)
:Sending Touch (ACTION_UP): 0:(198.2373,1458.3164)
:Sending Touch (ACTION_DOWN): 0:(814.0,387.0)
:Sending Touch (ACTION_UP): 0:(822.0176,388.3662)
:Sending Touch (ACTION_DOWN): 0:(263.0,2119.0)
:Sending Touch (ACTION_UP): 0:(253.15137,2122.0625)
:Sending Touch (ACTION_DOWN): 0:(487.0,701.0)
:Sending Touch (ACTION_UP): 0:(551.48145,744.8506)
:Sending Touch (ACTION_DOWN): 0:(621.0,94.0)
:Sending Touch (ACTION_UP): 0:(634.8428,90.228516)
:Sending Trackball (ACTION_MOVE): 0:(2.0,4.0)
    //[calendar_time:2024-05-23 20:40:17.856  system_uptime:1931151]
    // Sending event #500
    //[calendar_time:2024-05-23 20:40:17.856  system_uptime:1931151]
    // Sending event #500
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.HOME] cmp=com.google.android.apps.nexuslauncher/.NexusLauncherActivity } in package com.google.android.apps.nexuslauncher
:Sending Trackball (ACTION_MOVE): 0:(0.0,1.0)
    // Injection Failed
:Sending Trackball (ACTION_UP): 0:(0.0,0.0)
:Sending Touch (ACTION_DOWN): 0:(318.0,1752.0)
:Sending Touch (ACTION_UP): 0:(305.71094,1751.3691)
:Sending Touch (ACTION_DOWN): 0:(681.0,135.0)
:Sending Touch (ACTION_UP): 0:(673.4961,146.61914)
:Sending Touch (ACTION_DOWN): 0:(338.0,1679.0)
:Sending Touch (ACTION_UP): 0:(326.19238,1670.3564)
:Sending Trackball (ACTION_MOVE): 0:(4.0,1.0)
    // Rejecting start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.google.android.apps.messaging/.ui.ConversationListActivity } in package com.google.android.apps.messaging
:Sending Touch (ACTION_DOWN): 0:(794.0,838.0)
:Sending Touch (ACTION_UP): 0:(810.8076,839.1006)
:Sending Touch (ACTION_DOWN): 0:(454.0,63.0)
:Sending Touch (ACTION_UP): 0:(539.4619,126.92578)
:Sending Touch (ACTION_DOWN): 0:(1074.0,1887.0)
:Sending Touch (ACTION_UP): 0:(1068.1191,1877.9688)
:Sending Touch (ACTION_DOWN): 0:(879.0,1620.0)
:Sending Touch (ACTION_UP): 0:(878.75195,1600.0264)
:Sending Touch (ACTION_DOWN): 0:(74.0,59.0)
:Sending Touch (ACTION_UP): 0:(59.868164,57.145508)
:Sending Trackball (ACTION_MOVE): 0:(1.0,3.0)
    //[calendar_time:2024-05-23 20:40:20.869  system_uptime:1934192]
    // Sending event #600
:Sending Touch (ACTION_DOWN): 0:(816.0,265.0)
:Sending Touch (ACTION_UP): 0:(811.93945,279.9414)
:Sending Touch (ACTION_DOWN): 0:(425.0,1699.0)
:Sending Touch (ACTION_UP): 0:(458.32324,1667.0068)
:Sending Touch (ACTION_DOWN): 0:(482.0,1216.0)
:Sending Touch (ACTION_UP): 0:(496.47656,1222.8047)
    // Rejecting start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.google.android.googlequicksearchbox/.SearchActivity } in package com.google.android.googlequicksearchbox
:Sending Trackball (ACTION_MOVE): 0:(-2.0,3.0)
:Sending Touch (ACTION_DOWN): 0:(693.0,174.0)
:Sending Touch (ACTION_UP): 0:(690.79297,178.41016)
:Sending Touch (ACTION_DOWN): 0:(113.0,979.0)
:Sending Touch (ACTION_UP): 0:(129.72754,977.77344)
:Sending Trackball (ACTION_MOVE): 0:(2.0,0.0)
:Sending Trackball (ACTION_MOVE): 0:(-5.0,-3.0)
:Sending Touch (ACTION_DOWN): 0:(935.0,925.0)
:Sending Touch (ACTION_UP): 0:(944.8428,922.8096)
    // Rejecting start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.google.android.apps.messaging/.ui.ConversationListActivity } in package com.google.android.apps.messaging
:Sending Trackball (ACTION_MOVE): 0:(-5.0,0.0)
    // Rejecting start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.google.android.apps.messaging/.ui.ConversationListActivity } in package com.google.android.apps.messaging
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Touch (ACTION_DOWN): 0:(821.0,1742.0)
:Sending Touch (ACTION_UP): 0:(837.7451,1760.1084)
:Sending Touch (ACTION_DOWN): 0:(1050.0,505.0)
:Sending Touch (ACTION_UP): 0:(1033.9541,499.71973)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,1.0)
    //[calendar_time:2024-05-23 20:40:25.033  system_uptime:1938328]
    // Sending event #700
:Sending Trackball (ACTION_MOVE): 0:(-3.0,-4.0)
:Sending Trackball (ACTION_MOVE): 0:(3.0,-4.0)
:Sending Touch (ACTION_DOWN): 0:(880.0,1116.0)
:Sending Touch (ACTION_UP): 0:(881.9053,1115.8154)
:Sending Touch (ACTION_DOWN): 0:(903.0,1487.0)
:Sending Touch (ACTION_UP): 0:(904.2783,1491.9199)
:Sending Touch (ACTION_DOWN): 0:(1001.0,1139.0)
:Sending Touch (ACTION_UP): 0:(999.2051,1139.7256)
:Sending Touch (ACTION_DOWN): 0:(553.0,85.0)
:Sending Touch (ACTION_UP): 0:(448.4287,15.774414)
:Sending Touch (ACTION_DOWN): 0:(459.0,204.0)
:Sending Touch (ACTION_UP): 0:(455.5664,193.67773)
:Sending Trackball (ACTION_MOVE): 0:(-2.0,-5.0)
:Sending Touch (ACTION_DOWN): 0:(362.0,729.0)
:Sending Touch (ACTION_UP): 0:(376.13184,687.81445)
:Sending Touch (ACTION_DOWN): 0:(355.0,640.0)
:Sending Touch (ACTION_UP): 0:(350.71875,630.58496)
:Sending Trackball (ACTION_MOVE): 0:(1.0,-2.0)
    //[calendar_time:2024-05-23 20:40:25.442  system_uptime:1938738]
    // Sending event #800
:Sending Trackball (ACTION_UP): 0:(0.0,0.0)
:Sending Touch (ACTION_DOWN): 0:(734.0,1675.0)
:Sending Touch (ACTION_UP): 0:(744.2529,1711.0684)
:Sending Touch (ACTION_DOWN): 0:(461.0,1996.0)
:Sending Touch (ACTION_UP): 0:(460.21875,1992.3291)
:Sending Touch (ACTION_DOWN): 0:(369.0,1363.0)
:Sending Touch (ACTION_UP): 0:(342.10645,1424.1631)
:Sending Touch (ACTION_DOWN): 0:(789.0,285.0)
:Sending Touch (ACTION_UP): 0:(783.22754,300.81934)
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.vinyl.app/.activities.MainActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.vinyl.app/.activities.MainActivity } in package com.vinyl.app
:Sending Touch (ACTION_DOWN): 0:(169.0,1985.0)
:Sending Touch (ACTION_UP): 0:(156.01465,1984.3594)
:Sending Touch (ACTION_DOWN): 0:(910.0,746.0)
:Sending Touch (ACTION_UP): 0:(913.91797,671.9502)
:Sending Touch (ACTION_DOWN): 0:(514.0,1496.0)
:Sending Touch (ACTION_UP): 0:(493.36328,1512.04)
:Sending Touch (ACTION_DOWN): 0:(505.0,21.0)
:Sending Touch (ACTION_UP): 0:(456.2461,77.262695)
:Sending Touch (ACTION_DOWN): 0:(728.0,1801.0)
:Sending Touch (ACTION_UP): 0:(727.8994,1803.2305)
:Sending Trackball (ACTION_MOVE): 0:(-5.0,1.0)
:Sending Touch (ACTION_DOWN): 0:(778.0,1931.0)
:Sending Touch (ACTION_UP): 0:(800.09766,1968.9766)
:Sending Trackball (ACTION_MOVE): 0:(-1.0,-3.0)
    //[calendar_time:2024-05-23 20:40:25.812  system_uptime:1939107]
    // Sending event #900
:Sending Trackball (ACTION_MOVE): 0:(0.0,-3.0)
:Sending Trackball (ACTION_UP): 0:(0.0,0.0)
:Sending Trackball (ACTION_MOVE): 0:(2.0,0.0)
:Sending Trackball (ACTION_UP): 0:(0.0,0.0)
:Sending Touch (ACTION_DOWN): 0:(728.0,495.0)
:Sending Touch (ACTION_UP): 0:(707.0137,494.77734)
:Sending Touch (ACTION_DOWN): 0:(25.0,564.0)
:Sending Touch (ACTION_UP): 0:(30.882812,563.3076)
:Sending Trackball (ACTION_MOVE): 0:(2.0,-3.0)
:Sending Touch (ACTION_DOWN): 0:(584.0,369.0)
:Sending Touch (ACTION_UP): 0:(596.15137,359.78906)
:Sending Touch (ACTION_DOWN): 0:(111.0,189.0)
:Sending Touch (ACTION_UP): 0:(121.538086,203.6709)
:Sending Touch (ACTION_DOWN): 0:(817.0,343.0)
:Sending Touch (ACTION_UP): 0:(800.0762,309.2295)
:Sending Trackball (ACTION_MOVE): 0:(-3.0,-5.0)
:Sending Trackball (ACTION_MOVE): 0:(3.0,-1.0)
Events injected: 1000
:Sending rotation degree=0, persist=false
:Dropped: keys=0 pointers=1 trackballs=0 flips=0 rotations=0
## Network stats: elapsed time=24299ms (0ms mobile, 0ms wifi, 24299ms not connected)
// Monkey finished
```

## Prueba de exploración sistemática al principio del sprint

Se realizó primero la prueba de exploración sistemática antes de implementar las HU del sprint 3.

Se obtuvieron los siguientes resultados:

### Archivo de registro

[Archivo de registro](https://ff5911491c891a3e91236329ea6b8af99e1fff885beb695b2c68177-apidata.googleusercontent.com/download/storage/v1/b/test-lab-qp7wnffx0d55z-itt1v3mx393wc/o/web-build_20240523_wuu7%2Fredfin-30-en_US-portrait%2Flogcat?jk=ASOpP9g88XbVealinEf0DOAfq35I2eSkIZ39Lq9vXRoivdVN3DL4NSJ0nWyLU4wvGH_xl0ShN9UWqaAHM2FSyn7ndctsNgSs5S1_UqlqtBrojTOiTQdrGuBluOhP5whBg2iPUY6oVigU461oBtcUa_VSkLE0triCbBBKNkdlXmzEPCYGOITZ5mWQRBPOcbt2ZG6J1Tu18sgz_h4n4eshM2LB9bDYx97f-1aQxgQIM49829NXIt46OESsZq5JuTdxG7yYE9PP-S6PYmQDHZNiebZSWkhwrDJZV4Nrq3s6yNDogN8PtDvLLE86Jk5T5O7yYmR5NZHUlado7PBmBWLAVME4mIfcOCIRPhZmxCKYtSy5rst5j5_vpDaZfPwEOqGkXD_sZK-vcyLtXjszAorY_UX-Znfw_gIzd1_TuFeNP_PNMDiEr82bIF0z1TFlXP4EbcZajaQh0cPM6ni_AtoKVxD0lPbu5-eqdQFhGSEY-H2Ldd1OJCIJo3tt8WEwRK7nquhK6scU0mnT18L2j1Iaa_Nc0UsRUqFrHlVvv56PTb-6azbbxtzkeslvwkZarFhoVMxoVGOX3l905A5XDVNSxPF0wai1vObPN_07hUvZNVOShb-GJUdgPzPGTtdmWiUvfwdxUmXngTo1Mv3f6qAqV6Unp5CaBvBzaE0JDmJKYb6QcHIYEiP8vlxF8IhMBpCYWog5S3G0nZhOfJXI82B-Sa2wLaW1NRtg0ZpomVkY80Iba8w2Ki-wcV89Y-Pmyy-Jdn_WIo4JvZyL7tg9gmP4IO5zaqO2IcC37L8I41kcTS8LrYYhsiROuljbukYB853e2GaQ1ydeocZrrotqH-SnzqDMak8__14Kw7P-Q9grh6Bl5HaGJBBpk3vnYaABgFn64KESjZcifYGRKQPWr6moTbsPgyXKh56RVL4XHFmYhtHhVgwtZw645KfBBEm3gs2qnKgtm3kLWbpFvilWRUXD38wNCvfUoLAea1Y0U0Os8EMjc7xp9b-BXZk7VAaRJDKXjcI_gPqOLMuoTxYQGdz_7cVG-VemgB3KepgzrSB0tz_dRR5VJYejsrv3KBUNu1S7JoPS2wN1FL0DIpKwRodC8sSXvjUhTAKsNft8U5ZHR69Ig_JYthpkhHV0tIC443UF4B_0kz-olvVBIFMc3b1GCuk5gRLiSY68L2EbFjmE-w3mPFfWQxpJhwsobETd8baak9Cn7UPDf4WBN-RoCA&isca=1)

### ROBO

![web-build_20240523_wuu7-redfin-30-en_US-portrait-artifacts-output-sitemap](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/94a1d1aa-1f79-49d7-8031-d5e60378d1d0)

![Captura de pantalla 2024-05-23 a la(s) 21 39 20](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/f6ab6087-2701-431a-ac18-a5122fdda3c7)

### Problemas de la prueba

![Captura de pantalla 2024-05-23 a la(s) 21 39 48](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/1156fbe7-9797-437a-b8f2-7448f96c9a3d)

### Capturas de pantalla

![Captura de pantalla 2024-05-23 a la(s) 21 40 27](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/2077881e-d86d-4147-a865-241d24454059)

### Video

https://github.com/necalero/MISW4203-VinylApp/assets/142345624/54b81f19-5909-41e5-a03d-685ce0ee28a6

### Rendimiento

![Captura de pantalla 2024-05-23 a la(s) 21 42 08](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/bb1b5e22-8c00-43dd-8151-a964ae6bfc89)

![Captura de pantalla 2024-05-23 a la(s) 21 43 21](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/8521d252-2b49-4fac-a51f-698e664a1b93)

### Accesibilidad

![Captura de pantalla 2024-05-23 a la(s) 21 44 00](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/d627e47e-ff6e-4eca-a2a8-096580087269)

![Captura de pantalla 2024-05-23 a la(s) 21 44 55](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/268eae5d-d195-4994-a8b3-9423ab179196)

![Captura de pantalla 2024-05-23 a la(s) 21 45 29](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/60841a3a-4496-4e2c-a1e5-83eed643f810)

![Captura de pantalla 2024-05-23 a la(s) 21 45 48](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/6a33a037-9608-4086-aa89-62b989568972)

![Captura de pantalla 2024-05-23 a la(s) 21 46 01](https://github.com/necalero/MISW4203-VinylApp/assets/142345624/0c3a4fbd-ff86-494c-81a8-9665a779bdb6)


## Prueba de exploración sistemática al final del sprint (con todas las HU)

---

# Micro-optimizaciones
Luego de ejecutar la herramienta de inspección de código de Android Studio, se encuentran las siguientes oportunidades de optimización:

![Captura de pantalla 2024-05-25 a la(s) 6 10 51 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/b3a4a73f-4d86-478e-85b0-b3e2a21fc2a5)


Se procede a eliminar los recursos que no están siendo utilizados, así como remover anidaciones innecesarias, esto debido a que pueden consumir recursos del dispositivo y hacer que el performance de la aplicación no sea el esperado


Especificamente para la entrega presente se encontraron que habian 6 warning por codigo que no se estaba utilizando, por lo cual se procedio a modificar inicialmente:  

ic_dashboar.xml :  
![Captura de pantalla 2024-05-25 a la(s) 6 12 16 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/d2df1985-7a7b-4efb-91b9-9120fc52d0b2)

* El cual era un icono que inicialmente iba a ser usado en el MainActivity, pero a causa de cambios de la interfaz necesarios, fue eliminado y no se estaba utilizando el recurso. 

ic_notifications.xml: 

![Captura de pantalla 2024-05-25 a la(s) 6 12 31 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/a54aff2b-a6ad-46cc-b15e-635f84dd1eef)

Strings.xml: 
![Captura de pantalla 2024-05-25 a la(s) 6 14 13 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/1cd11056-1197-464d-94b0-4bf527fd72a7)

![Captura de pantalla 2024-05-25 a la(s) 6 15 51 p m](https://github.com/necalero/MISW4203-VinylApp/assets/94814368/4da1465c-4246-4f44-bd4e-6115b8d8823d)


* Se eliminaron los strings que a lo largo del codigo no se utilizaban. 

En especifico también se hicieron las siguientes modificaciones:

- Se remueve una declaración redundante en el fragmento de lista de coleccionistas:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/25966911-39b9-4d1b-b6ba-a68976501c8a)

- Se remueve una declaración redundante en el fragmento de lista de músicos:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/9da8c4f1-8dd7-4e95-b169-00e6be2f1fb6)

- Se remueve anidación innecesaria en el fragmento que representa el item de coleccionistas:
![image](https://github.com/necalero/MISW4203-VinylApp/assets/53950535/3dcb95ae-b778-453d-b3ac-ca42f1e1aad0)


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




