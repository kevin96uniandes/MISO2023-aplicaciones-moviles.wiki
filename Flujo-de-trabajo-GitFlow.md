Repositorio


| Nombre | Ubicación | Propósito |
| --- | --- | --- |
| MISW4201-202314-Backend-Grupo04 | https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo04 | Proyecto del curso procesos de desarrollo ágil (repositorio backend)|

Ramas

| Nombre rama | Propósito |
| --- | --- |
| main | Tendrá la versión estable de la aplicación |
| develop | Tendrá la versión candidata de la aplicación |
| hotfix/\<\<nombre\_rama\>\> | Aplicar corrección de errores sobre la rama master |
| bugfix/\<\<nombre\_rama\>\> | Aplicar corrección de errores sobre la rama develop |
| feature/\<\<nombre\_rama\>\> | Crear funcionalidades en la aplicación |
| release/\<\<version\_app\>\> | Será la que tendrá la versión que será desplegada como candidata |

Acuerdos

| Acción | Quién | Cuándo | Dónde |
| --- | --- | --- | --- |
| Crear rama main | @rcallea | Al momento de crear el repositorio | Sobre el repositorio |
| Crear rama develop | @jaromerog12 | Se crea a partir de la rama master al momento de crear el repositorio | Sobre el repositorio |
| Crear ramas tipo hotfix | Todos | Se crean a partir de la rama master cuando se detecta un error en la rama master, su función es corregir dicho bug | Sobre el repositorio |
| Crear ramas tipo bugfix | Todos | Se crean a partir de la rama develop cuando se detecta un error en la rama develop, su función es corregir dicho bug | Sobre el repositorio|
| Crear ramas tipo feature | Todos | Se crean a partir de la rama develop y se crean cada vez que se vaya a trabajar sobre una HU | Sobre el repositorio|
| Crear ramas tipo release | Todos | Se crean a partir de la rama develop y su función es construir la aplicación y desplegarla en un ambiente pre o productivo. Esta será la versión candidata | Sobre el repositorio|
| Eliminar ramas | Ninguno | Las ramas no podrán ser eliminadas del repositorio por temas de auditoría y trazabilidad | Sobre el repositorio|
| Renombrar ramas | Todos | Las ramas podrán ser renombradas siempre y cuando el nombre no tenga un enfoque a la funcionalidad | Sobre el repositorio|
| Mezclar tipo release con master | Todos | Solo se podrá mezclar cuando la versión candidata haya sido monitoreada desplegada en los ambientes y no se detecte error alguno. Se requiere de pull request para que se ejecute el CI. No requiere revisión del PR por parte del equipo | Sobre el repositorio|
| Mezclar ramas tipo hotfix con master | Todos | Solo se podrá mezclar mediante un pull request, el cual debe ser revisado y aprobado por el equipo y haber pasado el CI | Sobre el repositorio|
| Mezclar ramas tipo bugfix con develop | Todos | Solo se podrá mezclar mediante un pull request, el cual debe ser revisado y aprobado por el equipo y haber pasado el CI | Sobre el repositorio|
| Mezclar ramas tipo feature con develop | Todos | Solo se podrá mezclar mediante un pull request, el cual debe ser revisado y aprobado por el equipo y haber pasado el CI | Sobre el repositorio|

Diagrama


![flujo de trabajo proyecto](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo04/assets/123959005/299ef0d1-970e-4baf-adf1-f354099815bb)
