![Diseño Arquitectura](https://github.com/user-attachments/assets/707a8f5d-aa16-4227-8949-f7f61cd6f739)

Se usarán dos capas principales, una capa de UI y otra de Data:

**1. UI Layer**

Dentro de esta capa se encuentra la Activity principal de la aplicación, la cual llamará al Composable principal de la aplicación y será el punto de entrada a la misma. El resto de los componentes visuales, tanto pantallas como componentes, serán implementados a través de Composables. Por último, la lógica de la aplicación y la comunicación con la capa de Data se realizará a través de ViewModels.

**2. Data Layer**

Dentro de esta capa se encuentran los diferentes Repositories de la aplicación. Se tendra uno por cada fuente de datos. La responsabilidad de cada Repository será consumir ServiceAdapters que se comuniquen con los servicios de back-end. En un futuro, si se requiere la integración con bases de datos locales (SQLite), los Repositories serán los encargados de mediar entre las diferentes fuentes de datos, tanto remotas como locales. 

# Diagrama de contexto
![image](https://github.com/user-attachments/assets/dbdc03e2-eaf5-4343-b1f7-9dd91f35f4ff)

# Arquitectura de referencia
![image](https://github.com/user-attachments/assets/1dc3b360-19ea-4a74-adeb-fb8410d71a13)

# Diagrama de componentes
![image](https://github.com/user-attachments/assets/680c28b8-6d20-4764-95d6-a2b29c0eec1b)


# Diagrama de paquetes
![image](https://github.com/user-attachments/assets/99b2fe5a-ca80-46fd-9e97-4a51ce9ee13d)


# Diagrama de clases
