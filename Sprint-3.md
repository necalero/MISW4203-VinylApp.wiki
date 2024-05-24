### Reunión Semana 7
Para ver la reunión de la semana 7 haz [click aquí](https://youtu.be/pE_sCOAF47U)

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



# Pruebas de reconocimiento (Monkey)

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