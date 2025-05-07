## Android LINT

Se corre la herramienta LINT sobre el proyecto y se obtienen los siguientes resultados:

![image](https://github.com/user-attachments/assets/d444abd1-d3f6-4f36-948b-7d544181fbfc)

En cuanto a performance la herramienta indica que existen diferentes archivos que no son utilizados:

![image](https://github.com/user-attachments/assets/55fa0476-935d-4488-b52d-7353bca1b4d6)

Se advierte que es el archivo XML en donde se encuentra la definición de colores de la aplicación. Este archivo no es usado dado que la aplicación utiliza los colores definidos en un archivo de Kotlin (`com.example.vinilos.ui.theme.Color.kt`), pues la aplicación está implementada con Jetpack Compose.

Por el lado de Kotlin se observan las siguientes advertencias:

![image](https://github.com/user-attachments/assets/7c647e16-ed34-4c01-8998-553089e628af)

Se indica que existen imports de librerías en algunos archivos Kotlin, por lo que se procede a eliminarlos.
