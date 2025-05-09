## Caché de imágenes

Se realiza configuración tanto de memoria como de disco para un performance óptimo.

1. Caché de memoria: utiliza la RAM para almacenar imágenes y se borra cada vez que se borra la RAM. Al utilizar la RAM para almacenar imágenes, proporciona un acceso rápido a las imágenes que se muestran con frecuencia.

2. Caché de disco: almacena imágenes aunque el acceso desde el disco puede ser ligeramente más lento que desde la caché de memoria, proporciona persistencia y es crucial para optimizar el uso del almacenamiento en la aplicación.

### Configuraciones realizadas

1. respectCacheHeaders: guarda siempre las imágenes en caché en el disco (si ya están descargadas) y las sigue mostrando desde ahí hasta que tenga que eliminarlas para liberar espacio.
2. memoryCache (RAM) - maxSizePercent: utilice el 25% de la memoria de la aplicación para el almacenamiento en caché.
3. diskCache (Disco) - maxSizeBytes: utilice máximo 10MB para el caché en disco.

<img src="https://github.com/user-attachments/assets/32bfd390-b42e-42b6-8536-ef65cba8244d" width="700">

Las llaves para la el caché en memoria y en disco corresponderá a la URL de la aplicación.

<img src="https://github.com/user-attachments/assets/b0612657-7c50-4209-8d56-2ed5bb4e9596" width="700">

