### Repositorios
| Nombre | Ubicación (url/directorio) | Propósito |
|-------------------------|--------------------------------|--------------------------------| 
| MISW-4203 | https://github.com/DavidMS73/MISW-4203 | Gestionar los cambios y avances del código del proyecto de móviles del curso | 
| Repositorio local de desarrollo | /ruta/al/repositorio/MISW-4203 | Gestionar los cambios y avances del código que se hagan localmente en el proyecto de móviles |

### Ramas
| Nombre rama | Propósito |
|---------------|------------------|
| main | Contiene la versión funcional y desplegada más reciente del código del proyecto. |
| dev | Almacenar la versión con las funcionalidades más recientes del código  del proyecto, aún no desplegadas en producción y donde se van a ir integrando estas nuevas funcionalidades. Contiene la historia detallada del producto. |
| release/{id} | Se crea a partir de la rama dev una vez se han desarrollado todas las historias correspondientes al sprint. {id} se cambia por el número del sprint.|
| hotfix/{change-title} | Se crean a partir de la rama main cuando se quiera realizar una corrección de una historia. La crea el desarrollador encargado de la historia. {change-title} se cambia por el título de la corrección respectiva. |
| {functionality} | Se crean a partir de la rama dev cuando se inicia el desarrollo de una historia. La crea el desarrollador encargado de la historia. functionality corresponde a un nombre corto de la funcionalidad. |
| fix/{change-title} | Se crean a partir de la rama dev cuando se quiere hacer un fix de una funcionalidad previamente desarrollada pero que tiene un error en la forma que se desarrolló (criterio de aceptación no cumplido). {change-title} se cambia por el título general del fix. |

### Acuerdos

| Acción | Quién | Cuándo | Dónde |
|--------|-------|--------|-------|
| Descargar cambios (pull) desde repositorio remoto. | Integrante del equipo de desarrollo. | Al finalizar el desarrollo de una funcionalidad y antes de integrarla a la rama dev. | Rama {functionality} local. |
| Solucionar conflictos. | Integrante del equipo de desarrollo | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local. | Rama {functionality} local |
| Subir cambios (push) a repositorio remoto | Integrante del equipo de desarrollo. | Al tener cambios listos que puedan ser subidos a la rema remota se debe hacer commit y push. | Rama {functionality} remota.|
| Integración a la rama dev | Integrante del equipo de desarrollo. | Al terminar la funcionalidad de una HU y una vez todos los tests ejecutados en local ejecuten correctamente. | De la rama {functionality} a dev. |
| Integración a la rama dev (caso fix) | Integrante del equipo de desarrollo. | Al terminar el fix deseado y garantizando que todos los tests ejecutados en local ejecuten correctamente. | De la rama fix/{change-title} a dev. |
| Integración a la rama main | Integrante del equipo de desarrollo. | Al terminar todas las HUs del sprint y garantizando que todos los tests ejecuten correctamente y que funcione el front. | De la rama release a main. |
| Integración a la rama main (caso hotfix) | Integrante del equipo de desarrollo. | Al terminar la corrección del problema encontrado y garantizando que todos los tests ejecuten correctamente y que funcione el front. | De la rama hotfix/{change-title} a main. |

