![Diseño Arquitectura](https://github.com/user-attachments/assets/707a8f5d-aa16-4227-8949-f7f61cd6f739)

Se usarán dos capas principales, una capa de UI y otra de Data:

**1. UI Layer**

Dentro de esta capa se encuentra la Activity principal de la aplicación, la cual llamará al Composable principal de la aplicación y será el punto de entrada a la misma. El resto de los componentes visuales, tanto pantallas como componentes, serán implementados a través de Composables. Por último, la lógica de la aplicación y la comunicación con la capa de Data se realizará a través de ViewModels.

**2. Data Layer**

Dentro de esta capa se encuentran los diferentes Repositories de la aplicación. Se tendra uno por cada fuente de datos. La responsabilidad de cada Repository será consumir ServiceAdapters que se comuniquen con los servicios de back-end. En un futuro, si se requiere la integración con bases de datos locales (SQLite), los Repositories serán los encargados de mediar entre las diferentes fuentes de datos, tanto remotas como locales. 
