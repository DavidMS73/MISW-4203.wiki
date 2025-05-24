# Estrategia de pruebas

[EstrategiaPruebasVinilosSprint3.pdf](https://github.com/user-attachments/files/20427900/EstrategiaPruebasVinilosSprint3.pdf)

# Resultados

## Pruebas automatizadas de instrumentación y E2E

> Aclaración: para el desarrollo de las pruebas E2E se usó directamente Jetpack Compose UI Testing al obtener la aprobación de los profesores y monitores para realizar las pruebas E2E de este modo.

### HU01

Para todos los siguientes casos de prueba se mockea la respuesta del back con 4 álbumes.

**Caso de prueba 1**:
Un usuario entra a la pantalla de álbumes, se mockea la respuesta del back, se verifica que la información del título se muestra correctamente.

**Caso de prueba 2**:
Un usuario entra a la pantalla de álbumes, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un álbum que exista, se verifica que con el filtro se muestre el título del álbum correctamente.

**Caso de prueba 3**:
Un usuario entra a la pantalla de álbumes, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un álbum que no exista, se verifica que con el filtro no se muestre un álbum.

**Caso de prueba 4**:
Un usuario entra a la pantalla de álbumes, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un álbum que exista, se verifica que con el filtro se muestre un álbum, se usa el botón de limpiar el campo de texto, se verifica que todos los álbumes se muestran.

**Evidencia**

![image](https://github.com/user-attachments/assets/e1a7c965-a361-487f-802e-fb02e7398dad)

### HU02

Para todos los siguientes casos de prueba se mockea la respuesta del back con 1 álbum.

**Caso de prueba 1**:
Un usuario entra a la pantalla del detalle del álbum, se mockea la respuesta del back, se verifica que la información del título, nombre, fecha de lanzamiento, genero y descripcion se muestra correctamente.

**Caso de prueba 2**:
Un usuario entra a la pantalla del detalle del álbum, se mockea la respuesta del back, se verifica que la informacion de la fecha de lanzamiento esta correctamente formateada ya que viene del back con un formato no amigable al usuario final.

**Evidencia**

![image](https://github.com/user-attachments/assets/e5460a9c-dca9-4087-abb3-37b801648981)

### HU03

Para todos los siguientes casos de prueba se mockea la respuesta del back con 3 artistas.

**Caso de prueba 1**:
Un usuario entra a la pantalla de artistas, se mockea la respuesta del back, se verifica que la información del nombre se muestra correctamente.

**Caso de prueba 2**:
Un usuario entra a la pantalla de artistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un artista que exista, se verifica que con el filtro se muestre el nombre del artista correctamente.

**Caso de prueba 3**:
Un usuario entra a la pantalla de artistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un artista que no exista, se verifica que con el filtro no se muestre ningún artista.

**Caso de prueba 4**:
Un usuario entra a la pantalla de artistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un artista que exista, se verifica que con el filtro se muestre un artista, se usa el botón de limpiar el campo de texto, se verifica que todos los artistas se muestran.

![image](https://github.com/user-attachments/assets/5eb3dfdf-9692-42cf-aee2-392d0eae0d4a)

### HU04

Para todos los siguientes casos se mockea la respuesta con 1 artista.

**Caso de prueba 1**:
Un usuario entra al detalle de un artista, se mockea la respuesta del back y se verifica que el nombre del artista se renderize en pantalla`

**Caso de prueba 2**:
Un usuario entra al detalle de un artista, se mockea la respuesta del back y se verifica que los albumes asociados al mismo se muestren en pantalla.

**Caso de prueba 3**:
Un usuario entra al detalle de un artista, se mockea la respuesta del back y se verifica que la foto del artista se muestre en el placeholder definido.

![image](https://github.com/user-attachments/assets/4cf7b5fe-8b4c-4b82-bd36-ac25508c38fd)


### HU05

Para todos los siguientes casos se mockea la respuesta con 2 coleccionistas.

**Caso de prueba 1**:
Un usuario entra a la pantalla de coleccionistas, se mockea la respuesta del back, se verifica que la información del nombre se muestra correctamente.

**Caso de prueba 2**:
Un usuario entra a la pantalla de coleccionistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un coleccionista que exista, se verifica que con el filtro se muestre el nombre del coleccionista correctamente.

**Caso de prueba 3**:
Un usuario entra a la pantalla de coleccionistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un coleccionista que no exista, se verifica que con el filtro no se muestre ningún coleccionista.

**Caso de prueba 4**:
Un usuario entra a la pantalla de coleccionistas, se mockea la respuesta del back, se usa el buscador de la parte superior de la pantalla, se pone una palabra en el buscador de un coleccionista que exista, se verifica que con el filtro se muestre un coleccionista, se usa el botón de limpiar el campo de texto, se verifica que todos los coleccionistas se muestran.

![image](https://github.com/user-attachments/assets/b353aa9e-9fe5-4d5e-b8dc-eb536d9b71ad)

### HU06

Para todos los siguientes casos se mockea la respuesta con 1 coleccionista.

**Caso de prueba 1**: El usuario entra al detalle de un coleccionista, se mockea la respuesta del back y se verifica que el nombre se renderice en la pantalla.

**Caso de prueba 2**: El usuario entra al detalle de un coleccionista, se mockea la respuesta del back y se verifica que el teléfono esté formateado correctamente.

**Caso de prueba 3**: El usuario entra al detalle de un coleccionista, se mockea la respuesta del back y se verifica que el correo esté formateado correctamente.

![image](https://github.com/user-attachments/assets/ae5e0dcf-273a-41fa-8b53-5300681cb03d)

## Resultados perfilamiento

[Perfilamiento](https://github.com/DavidMS73/MISW-4203/wiki/Perfilamiento-Sprint-3)

## Revisión de accesibilidad
[Accesibilidad](https://github.com/DavidMS73/MISW-4203/wiki/Revisi%C3%B3n-Accesibilidad)

## Pruebas manuales

[Inventario de pruebas](https://docs.google.com/spreadsheets/d/1dCyfE4ejVeGsYg6yeeam80qjuNR5rNRg99cCEI_pbas/edit?usp=sharing)

## Ripper (usando Firebase Studio Test Lab)

El diagrama generado por Firebase es muy grande para mostrarlo en esta pantalla, sugerimos visualizarlo por medio de [Miro](https://miro.com/app/board/uXjVIFZFpac=/?moveToWidget=3458764628912682192&cot=14)

En la primera ejecucion, con el APK entregado en Sprint 2, los resultados fueron los siguientes
![image](https://github.com/user-attachments/assets/62640afa-5524-402f-b068-af95de779e3b)

Se mencionan los siguientes problemas

![image](https://github.com/user-attachments/assets/700348ad-a8ea-4b07-b635-e17a28ddfd0a)
![image](https://github.com/user-attachments/assets/10ba7686-6107-4602-85d3-8b157b971353)

Despues de incluir las historias de usuario del sprint 3, se realizan los ajustes sugeridos, se vuelve a ejecutar el Ripper en TestLab y evidenciamos la mejora en el reporte generado

## Segunda ejecucion del Ripper

El diagrama generado por Firebase es muy grande para mostrarlo en esta pantalla, sugerimos visualizarlo por medio de
[Miro](https://miro.com/app/board/uXjVIFZFpac=/?moveToWidget=3458764629562488545&cot=14)

En la segunda ejecucion, con el APK entregado en Sprint 3, los resultados fueron los siguientes
![image](https://github.com/user-attachments/assets/477c7ddc-47cb-4339-9c91-8756d3eeddd9)



## Monkey

Los videos de cada ejecución se encuentran en [videos monkey](https://drive.google.com/drive/folders/1o9n8jDGHModtv8KMgopj-q3umfPY1IoY?usp=sharing).

### Ejecución 1

* Seed: 1747856435711
* Count: 100

<img width="800" alt="SS video 1-1" src="https://github.com/user-attachments/assets/6fa70064-e59d-4633-9e1f-b922c6699ffe" />

<img width="800" alt="SS video 1-2" src="https://github.com/user-attachments/assets/d6e18e0d-3fff-4b98-bd24-29de0b1add3c" />

### Ejecución 2

* Seed: 1748008014251
* Count: 100

<img width="800" alt="SS video 2-1" src="https://github.com/user-attachments/assets/a471099b-2b9b-4cf8-8329-72db3b1d0380" />

<img width="800" alt="SS video 2-2" src="https://github.com/user-attachments/assets/ad21d466-626e-437b-a4e1-3fc25a616a46" />

### Ejecución 3

* Seed: 3247
* Count: 1000
* Throttle: 300

[Log de ejecución](https://github.com/user-attachments/files/20426421/log_video_3.txt)

### Ejecución 4

* Seed: 562482345
* Count: 10000
* Throttle: 300

[Log de ejecución](https://github.com/user-attachments/files/20427844/log_video_4.txt)

El tiempo de ejecución de esta prueba fue 12 min.

### Ejecución 5

* Seed: 23445243
* Count: 20000
* Throttle: 300

De esta ejecución no se sube video ya que duró 25 min en su ejecución y es un archivo muy grande.

<img width="200" alt="ejecucion-5" src="https://github.com/user-attachments/assets/7f07baa3-debf-4971-aa46-1bc848c3fa88" />

[Log de ejecución](https://github.com/user-attachments/files/20427949/log_video_5.txt)

### Resultado

En todas las pruebas aleatorias con el monkey dejadas como resultado en la wiki y otras realizadas no se encuentra ningún problema ni ningún bug, todas son satisfactorias. Se realizaron las pruebas con varias semillas, sin semilla predefinida, con throttle, sin throttle, y todas son correctas.

## Issues

[Issue #1](https://github.com/DavidMS73/MISW-4203/issues/54)

[Issue #2](https://github.com/DavidMS73/MISW-4203/issues/55)

[Issue #3](https://github.com/DavidMS73/MISW-4203/issues/63)

Por parte de las pruebas aleatorias con monkeys no se genera ningún issue adicional debido a que todas fueron satisfactorias.