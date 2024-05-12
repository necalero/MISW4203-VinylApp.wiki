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

> Para ver la lista complete de micro opitmizaciones, consulte la rama 'micro-opts'
