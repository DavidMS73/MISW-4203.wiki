# Test de accesibilidad

Se utiliza la aplicación de test de accesibilidad, y por cada una de las pantallas de la aplicación se toma una captura de pantalla para que se realice un análisis de la accesibilidad.

### Listado de álbumes

<p align="center">
    <img 
        src="https://github.com/user-attachments/assets/47dd9dcb-37a2-493e-8b5f-bd9272f2fb6e" 
        width="250px" 
    />
</p>

Aquí se sugiere:

- Incluir una etiqueta de accesibilidad en el ícono de la parte superior derecha.
- Incluir una etiqueta de accesibilidad en las imágenes de los álbumes.

### Listado de álbumes con filtro

<p align="center">
    <img 
        src="https://github.com/user-attachments/assets/06b773fe-f06f-4198-a70a-300b3dbd55d6" 
        width="250px" 
    />
</p>

Se hacen las mismas sugerencias, pero adicionalmente se sugiere agregando una etiqueta de accesibilidad en el botón para limpiar el contenido del filtro.

### Detalle de álbum

<p align="center">
    <img 
        src="https://github.com/user-attachments/assets/eabb287b-3dfd-46ca-b443-d0b4685c223b" 
        width="250px" 
    />
</p>

Se sugiere agregar la etiqueta al botón de volver.

### Listado de coleccionistas

<p align="center">
    <img 
        src="https://github.com/user-attachments/assets/f3d8b7a3-6a82-4fb6-be0c-a1f2acf0b2bc" 
        width="250px" 
    />
</p>

Se sugiere que cada elemento de coleccionista se agrande para que sea más fácil presionarlo.

### Observaciones

En el resto de las pantallas se tienen los mismos problemas ya detectados, como agregar etiquetas a los botones de atrás y al ícono para limpiar el filtro.
Por otro lado, se intenta hacer uso del Lint de Android, pero no se obtienen sugerencias de accesibilidad, probablemente debido a que esta herramienta aún no está optimizada completamente para Jetpack Compose.

![image](https://github.com/user-attachments/assets/2bf8b3d1-b161-43b5-bf6d-544897982e23)

# Mejoras de accesibilidad

En la barra superior de navegación se agregan etiquetas de accesibilidad a los íconos:

![image](https://github.com/user-attachments/assets/a694612f-b8fd-4ec9-9e14-86e13517ac48)

En el componente para las imágenes con título se agrega una etiqueta a la imágen:

![image](https://github.com/user-attachments/assets/7fcedc78-0f55-40db-8e4b-88edb2401b62)

En el componente para filtrar los listados se agrega una etiqueta para el botón de limpiar filtro:

![image](https://github.com/user-attachments/assets/e76bb54a-5416-464f-9a82-1b17167d7c83)

Se aumentó el tamaño para el componente de listado de coleccionista a fin de que sea más fácil de presionarlo.

![image](https://github.com/user-attachments/assets/6618a273-50ef-4d66-ae55-cf51dd0d756a)
