![Diseño Arquitectura](https://github.com/user-attachments/assets/707a8f5d-aa16-4227-8949-f7f61cd6f739)

Se usarán dos capas principales, una capa de UI y otra de Data:

**1. UI Layer**

Dentro de esta capa se encuentra la Activity principal de la aplicación, la cual llamará al Composable principal de la aplicación y será el punto de entrada a la misma. El resto de los componentes visuales, tanto pantallas como componentes, serán implementados a través de Composables. Por último, la lógica de la aplicación y la comunicación con la capa de Data se realizará a través de ViewModels.

**2. Data Layer**

Dentro de esta capa se encuentran los diferentes Repositories de la aplicación. Se tendra uno por cada fuente de datos. La responsabilidad de cada Repository será consumir ServiceAdapters que se comuniquen con los servicios de back-end. En un futuro, si se requiere la integración con bases de datos locales (SQLite), los Repositories serán los encargados de mediar entre las diferentes fuentes de datos, tanto remotas como locales. 

# Diagrama de contexto
![image](https://github.com/user-attachments/assets/dbdc03e2-eaf5-4343-b1f7-9dd91f35f4ff)
> El sistema está compuesto por una aplicación móvil desarrollada en Kotlin que interactúa con una API REST alojada en la nube. Esta API actúa como un intermediario entre la app y la base de datos, procesando peticiones, validando datos y gestionando la lógica de negocio. El flujo básico es:
> - App móvil (cliente): consume servicios expuestos por la API.
> - API REST (interfaz): procesa solicitudes HTTP y responde con datos en formato JSON.
> - Backend Cloud (servidor y base de datos): contiene la lógica del dominio, controladores, validaciones y almacenamiento persistente.


# Arquitectura de referencia
![image](https://github.com/user-attachments/assets/1dc3b360-19ea-4a74-adeb-fb8410d71a13)
> El proyecto sigue el patrón MVVM (Model-View-ViewModel), que separa la lógica de presentación, la lógica de negocio y la lógica de acceso a datos:
> - View (UI): Compuesta por pantallas construidas con Jetpack Compose. Observa cambios del ViewModel.
> - ViewModel: Expone estados (UiState) y gestiona la lógica de presentación. Se comunica con los repositorios para obtener datos.
> - Model (Repository + Data classes): Repositorios que acceden a la API REST y mapean las respuestas a modelos de dominio (Album, Artist, Collector).
> 
> Esto permite mantener un bajo acoplamiento, facilita las pruebas y mejora la mantenibilidad del código.


# Diagrama de componentes
![image](https://github.com/user-attachments/assets/680c28b8-6d20-4764-95d6-a2b29c0eec1b)
> Ilustra la estructura principal de la aplicación móvil, sus interacciones internas y su comunicación con el backend y la base de datos.
> - App móvil: organizada siguiendo el patrón arquitectónico MVVM. Se compone de:
> - Models: representan las entidades de negocio utilizadas en la aplicación.
> - Repositories: manejan las operaciones CRUD conectándose tanto a los modelos como a las fuentes de datos remotas.
> - Datasources: se encargan de realizar llamadas a la API REST del backend para obtener o enviar información.
> - ViewModels: actúan como intermediarios entre los datos (repositories) y las pantallas (screens), notificando cambios mediante mecanismos de observación.
> - Screens: representan la capa de presentación, mostrando la información al usuario y reaccionando a las actualizaciones de los ViewModels.
> - Backend API Vinilos: expone un conjunto de servicios RESTful que permiten realizar operaciones CRUD sobre los datos de la aplicación.
> - Base de Datos PostgreSQL: almacena de manera persistente la información relacionada con el dominio del sistema (vinilos, artistas, etc.), utilizada por el backend para responder a las peticiones.


# Diagrama de paquetes
![image](https://github.com/user-attachments/assets/9e98ab37-24ea-43d9-944d-f13a0f0f59f3)
> Representa la organización lógica del proyecto com.example.vinilos, separando claramente la capa de UI (interfaz de usuario) y la capa de Data (gestión de datos).
>
> Paquete ui: contiene todos los componentes relacionados con la presentación y la interacción del usuario.
> - models: modelos propios de la capa de UI, diferentes de los de datos.
> - navigation: gestiona la navegación entre pantallas.
> - screens: pantallas individuales que muestran la información al usuario.
> - state: manejo del estado de las pantallas o componentes.
> - theme: define los estilos visuales comunes en la aplicación.
> - viewmodels: intermediarios entre la capa de datos y las pantallas, siguiendo el patrón MVVM.
>
>Paquete data: maneja la obtención, almacenamiento y transformación de la información.
> - datasources: fuentes de datos externas como APIs o bases de datos locales.
> - entities: entidades del dominio que representan los objetos persistentes.
> - models: modelos de datos que reflejan la estructura de la información procesada.
> - repositories: gestionan las operaciones de negocio combinando datasources y models.


# Diagrama de clases

![image](https://github.com/user-attachments/assets/9cfdfd1d-f145-4330-9cb1-4c92e6207cb0)

> Este diagrama refleja la estructura de tipos que conforman la lógica de la aplicación. En este diagrama se puede evidenciar la arquitectura implementada tal y como se realizó en el proyecto. Haga click aqui en [Miro board](https://miro.com/app/board/uXjVIFZFpac=/?moveToWidget=3458764628671394811&cot=14) para ver a mas detalle el diagrama