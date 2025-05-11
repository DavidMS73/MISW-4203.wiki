Dentro de los viewModels se lanzan corrutinas al momento de hacer peticiones dado que son operaciones que pueden tomar más de 1 segundo y si se realizan sobre el hilo principal pueden causar bloqueos sobre la UI y generar ANRs. El siguiente bloque de código es un ejemplo de la implementación para lanzar corrutinas:

![image](https://github.com/user-attachments/assets/9234a671-e7fe-4836-b4eb-38d4545479f5)

La corrutina se lanza en la línea 35 con el scope del viewModel, lo que quiere decir que cualquier corrutina lanzada dentro de este contexto se cancela automáticamente cuando el viewModel es limpiado. La petición se realiza en la línea 37, en donde por detrás Retrofit hace el llamado al API mediante una función suspendida. Cuando se define una función suspendida en Retrofit ésta se ejecuta en un hilo de background, evitando así que este trabajo corra sobre el hilo principal y también el jank que puede conllevar a ANRs.

Esta implementación se propaga a todos los lugares de la app en donde se hacen llamados a la API.
