
_**Nota:** Este documento asume que se comprenden los conocimientos básicos de git  [conceptos básicos del sistema de control de versiones de git](https://help.github.com/articles/good-resources-for-learning-git-and-github/)._

### Branching

Para organizar los branches en los repositorios de Andes usamos una variante simplificada del modelo de git flow.  ***(para más información acerca de GitHub flow [here](https://guides.github.com/introduction/flow/))***.


Usaremos los siguientes branches:

Branches   | Descripción     
---------- | -----------------------------------------
`master`   | versión estable en producción.  Los cambios en el branch ingresan a través de las                 | ramas de releases.
`develop`  | versión de desarrollo.  Ingresa funcionalidad que aún no tiene fecha de publicación.
`releases` | No se considera un versión estable. Contiene funcionalidad que se publicará en un lapso de tiempo corto.


Para nuevas funcionalidades se recomienda crear un branch de feature `feature/nombre` de esta forma se puede testear de forma aislada.

### Merge de archivos específicos

A medida que un proyecto crece en funcionalidades y cantidad de desarrolladores, se incrementan también los branches que existen abiertos al mismo tiempo.
Un problema que se presenta es que tenemos en algunos branches nuevas funcionalidades y ajustes que se fueron realizando sobre este mismo branch.
Lo que se puede hacer en estos casos es separa que archivos queremos mergear.

git branch
*v2.6.0-release

git checkout prestamos-demo modules/prestamosCarpetas/controller/prestamosController.ts modules/prestamosCarpetas/routes/prestamos.ts  modules/prestamosCarpetas/schemas/prestamo.ts


git commit -m 'merge préstamos de carpetas'

También podemos utilizar para mergear determinados commits
git cherry-pick








