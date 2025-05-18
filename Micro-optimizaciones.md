## Android LINT

Se corre la herramienta LINT sobre el proyecto y se obtienen los siguientes resultados:

![image](https://github.com/user-attachments/assets/d444abd1-d3f6-4f36-948b-7d544181fbfc)

En cuanto a performance la herramienta indica que existen diferentes archivos que no son utilizados:

![image](https://github.com/user-attachments/assets/55fa0476-935d-4488-b52d-7353bca1b4d6)

Se advierte que es el archivo XML en donde se encuentra la definición de colores de la aplicación. Este archivo no es usado dado que la aplicación utiliza los colores definidos en un archivo de Kotlin (`com.example.vinilos.ui.theme.Color.kt`), pues la aplicación está implementada con Jetpack Compose. Se procede a eliminar este archivo.

Por el lado de Kotlin se observan las siguientes advertencias:

![image](https://github.com/user-attachments/assets/7c647e16-ed34-4c01-8998-553089e628af)

Se indica que existen imports de librerías en algunos archivos Kotlin, por lo que se procede a eliminarlos.

Luego de aplicar estas optimizaciones se corre LINT nuevamente y se obtienen los siguientes resultados:

![image](https://github.com/user-attachments/assets/74afb345-2f4a-4f43-91c2-33cc47b36f6a)

Se advierte que ya no existen más optimizaciones de performance por aplicar. Las advertencias restantes sugieren cambios en el nombramiento de dependencias y variables, por lo que no influyen en el rendimiento de la aplicación.

Ejemplo de librerías importadas y que no se usan:

<img src="https://github.com/user-attachments/assets/981d3e05-3e20-4ac1-a732-ec7f36cc857e" width="50%">


## Optimizaciones de Código

En tres pantallas diferentes se tiene la funcionalidad de filtrar a partir del nombre. Para ello los viewmodels implementan una función usando los métodos de las librerías de colecciones a fin de tener implementaciones más eficientes:

![image](https://github.com/user-attachments/assets/30c0279c-dfbf-4715-a67d-760e3e5281a6)
