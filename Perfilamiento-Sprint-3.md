# Perfilamiento general

El perfilamiento de la aplicación se realiza de la siguiente manera:

1. Se inicia la aplicación.
2. Se selecciona la opción "View Live Telemetry" la cual permite observar las métricas de CPU y memoria.

![image](https://github.com/user-attachments/assets/4c0932f8-de8c-49ac-8329-a868e518061f)

3. El profiler task se inicia al proceso de la aplicación ya iniciado.
4. Se recorren los flujos de la aplicación así:

- Se escribe el filtro "América" en la pantalla de álbumes
- Se limpia el filtro
- Se entra al detalle del álbum "Buscando América"
- Se presiona el botón de volver
- Se selecciona la pantalla coleccionistas
- Se escribe el filtro "Monsalve"
- Se limpia el filtro
- Se selecciona la pantalla artistas
- Se escribe el filtro "Blades"
- Se limpia el filtro

Se realiza el perfilamiento sobre tres dispositivos:

1. Xiaomi Redmi Note 8 (2021)
2. Xiaomi Redmi Note 10s
3. Motorola G34

Adicionalmente se selecciona la siguiente opción para tener los datos completos de perfilamiento:

![image](https://github.com/user-attachments/assets/df476f2d-5135-4023-8a30-6d32e91ab700)

## Perfilamiento 1 (Xiaomi Redmi Note 8 2021)

![image](https://github.com/user-attachments/assets/023ff7e4-554a-4d7a-b4fc-ad3660f7fd6d)

En primera instancia se observa que el uso de CPU nunca supera el 50% (a pesar de correr la aplicación con un dispositivo de gama baja), pero sí tiene picos en los que se acerca a este valor y luego baja rápidamente. Otra cosa que se puede advertir es que luego de cada tap o interacción con la aplicación (representado por los círculos en la parte superior de la imagen) sube ligeramente el uso de CPU dado que se están ejecutando métodos de lógica o se están renderizando cambios en la pantalla.

Por otro lado, en cuanto a uso de memoria se observa que el uso total es de 117.7 MB. Inicialmente se observa un pico en el uso de memoria el cual luego disminuye. Se advierte que en todo el flujo se tiene un sólo llamado para garbage collection. Por último, la aplicación comienza usando 64 MB de memoria y termina utilizando 117.7 MB, lo cual es esperado ya que con cada petición que se realiza al back-end se almacenan los datos de cada respuesta.

## Perfilamiento 2 (Xiaomi Redmi Note 10s)

![image](https://github.com/user-attachments/assets/95c54ce0-852d-4825-9f2e-f683fdc4f026)

En este dispositivo se puede ver que el uso de CPU es menor a comparación del dispositivo anterior, ya que este celular cuenta con mejores características incluyendo velocidad del procesador. Nuevamente se repite el patrón en el que el uso de CPU aumenta seguido de cada interacción del usuario con la aplicación.

En cuanto al uso de memoria para las gráficas se usaron 50.1 MB, lo cual es más del doble de lo usado por el dispositivo anterior. Esto es posiblemente debido a que este celular cuenta con una mayor resolución de pantalla, por lo que se tiene que alocar más memoria para las gráficas. De la misma forma al navegar por los flujos de la aplicación se va incrementando el uso de memoria para almacenar los datos necesarios para renderizar cada pantalla. Se comienza con aproximadamente 100 MB y se terminan usando 213 MB.

## Perfilamiento 3 (Motorola G34)

![image](https://github.com/user-attachments/assets/de260566-0da6-4312-98a5-b22d884f3e1a)

En este dispositivo el uso de CPU es ligeramente menor al anterior, dado que cuenta con las mejoras características entre todos los dispositivos. De la misma forma el uso del procesador nunca supera el 50% ya que la aplicación no tiene flujos que lo utilicen de forma intensiva como una vista con mapas o parecidos. 

El cambio de uso de memoria en este celular no es tan drástico como en los anteriores dispositivos, pues se comienza utilizando 126 MB y se terminan usando 167.6 MB. El uso en cuanto a gráficas aquí, sin embargo, es menor al anterior celular a pesar de contar con la misma resolución. A lo largo de toda la gráfica se observa un uso más o menos estable pero que incrementa ligeramente según se recorren los flujos de la aplicación. Aquí no se tiene ningún evento de garbage collection a diferencia de los anteriores dispositivos.

# Perfilamiento HU4 y HU6

Para perfilar las historias 4 y 6 se realiza el mismo procedimiento pero el recorrido de la aplicación se hace así:

- Se presiona el tab para ir al listado de coleccionistas
- Se presiona el primer coleccionista de la lista
- En el detalle de coleccionista se presiona el botón atrás para volver
- Se presional el tab para ir al listado de artistas
- Se presiona el primer artista
- Se presiona el botón atrás en el detalle de artista para volver

### Perfilamiento 1 (Xiaomi Redmi Note 8 2021)

![image](https://github.com/user-attachments/assets/665d895e-032b-4e24-9368-6a1989887eb7)

En este perfilamiento nuevamente se observa que el uso de CPU nunca supera el 50%, dado que las tareas que se realizan en estas historias no son intensivas. De la misma forma se observa el patrón en el que incrementa la memoria al navegar por cada una de las funcionalidades de la aplicación ya que se están almacenando los datos devueltos por el BE en RAM. El uso de memoria tampoco es intensivo, dado que no se superan los 100 MB de uso. Con los eventos de presionado se observa que luego de ser lanzados se incrementa ligeramente el uso de CPU, puesto que se están haciendo diferentes tareas como las peticiones al BE y la carga de imágenes en caché. Por último, en cuanto al uso de multi-threading se evidencia trabajo en un thread diferente al principal en donde se realizan las peticiones a fin de no bloquear el thread principal. Este trabajo comienza a ser ejecutado luego de que el usuario cambia de tab o ingresa a las pantallas de detalle ya que en esos momentos se realizan las peticiones.

### Perfilamiento 2 (Xiaomi Redmi Note 10s)

![image](https://github.com/user-attachments/assets/70925795-0489-4b20-be4b-8f28202cfda2)

Se observa el mismo comportamiento que en el anterior perfilamiento, pero a diferencia se consume más memoria RAM, que en su mayor parte es memoria dedicada a gráficos. En cuanto a CPU, se observa un uso sustancialmente menor dado que el dispositivo es de mayor capacidades.

### Perfilamiento 3 (Motorola G34)

![image](https://github.com/user-attachments/assets/871700a9-d1ef-44cb-bef8-2d28d01c08f9)

Se evidencia el mismo comportamiento, pero en este dispositivo se evidencia un uso de RAM que no supera los 50 MB siendo el más bajo de los 3 celulares. Por otra parte también se observa un uso bajo de CPU, ya que está bastante alejado del 50% en toda la ejecución.

# Conclusiones

Entre todos los dispositivos el mayor uso de CPU se tiene al comienzo del flujo, lo cual corresponde a las historias de usuario relacionadas con álbumes y su detalle, por lo que se podría investigar si es posible aplicar optimizaciónes aquí. Sin embargo, esto se puede deber a que es el flujo más intensivo ya que se tiene la mayor cantidad de elementos gráficos a comparación del resto de pantallas.

En cuanto a uso de memoria, se puede concluir que por ahora se está teniendo un buen uso de memoria dado que no se advierten patrones como Jigsaw los cuales podrían indicar la presencia de memory leaks dentro de la aplicación, ya que se tienen muy pocos eventos de garbage collection a lo largo del uso.
