<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Guía para utilización de GIT](#gu%C3%ADa-para-utilizaci%C3%B3n-de-git)
  - [Guía de estilos para el mensaje del commit](#gu%C3%ADa-de-estilos-para-el-mensaje-del-commit)
    - [Tipo](#tipo)
    - [Módulo o Ámbito](#m%C3%B3dulo-o-%C3%A1mbito)
    - [Asunto](#asunto)
    - [Cuerpo](#cuerpo)
    - [Pie](#pie)
    - [Ejemplos de mensajes de commits que deben evitarse](#ejemplos-de-mensajes-de-commits-que-deben-evitarse)
  - [Comandos frecuentes](#comandos-frecuentes)
    - [Actualización periódica con master](#actualizaci%C3%B3n-peri%C3%B3dica-con-master)
    - [Estado actual](#estado-actual)
    - [Manejo de ramas](#manejo-de-ramas)
    - [Operaciones especiales](#operaciones-especiales)
  - [Nociones generales](#nociones-generales)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Guía para utilización de GIT


## Guía de estilos para el mensaje del commit

Cada mensaje del commit consiste de un **título**, un **cuerpo** y un **pie**. El **título** tiene un formato especial que incluye **tipo**, **ámbito** o **módulo** y **asunto**.

```
<tipo>(<módulo>): <asunto>
<BLANK LINE>
<cuerpo>
<BLANK LINE>
<pie>
```

El **título** es obligatorio pero el **módulo** del **título** no.

### Tipo
Es uno de las siguientes opciones:
- feat: Agrega nueva funcionalidad
- fix: Resuelve un bug
- docs: Cambia o agrega **solamente** documentación.
- style: Cambia código sin alterar la semantica del mismo (linting)
- refactor: Refactorización de código que no arregla un bug o agrega una nueva funcionalidad.
- perf: Cambios de performance.
- test: Agrega o corrige **solamente** un tests.
- chore: Hace cambios en el proceso de compilado, linting, o agrega librerías nuevas. 

### Módulo o Ámbito
El ámbito o módulo donde el commit tiene afecto. Ejemplo: citas, mpi, package, circleci, rup, huds, etc. 

### Asunto
- La bitácora de commits deben contar una historia
- Los asuntos deben ser cortos y explicitar cuáles son los cambios realizados
- Usar estilo imperativo
- No terminar con un "."
- No debe arrancar con mayúscula.

### Cuerpo

El cuerpo debe estar escrito en estilo imperativo y debe contener información de porque se realizo el cambio y contraste con el viejo funcionamiento.

### Pie

El pie debe contener información sobre **Breaking Change** y también hacer uso de las [referencia especiales](https://help.github.com/articles/closing-issues-via-commit-messages/) de GIT.
- fix #123  
- fix andes/app#123 (para referenciar con un commit de la API un issue cargado en el repositorio de la app)
- close #345  
- merge #678 into master   

### Ejemplos de mensajes de commits que deben evitarse
- fixed a bug
- changed a few things
- removing method
- se arreglo lo sugerido
- little fix
- fixito
- commit
- commitcito
- update
 
## Comandos frecuentes

### Actualización periódica con master
Cada vez que se realice una publicación en producción, actualizar la rama en la que trabajamos:

```
git pull --rebase origin master
```

### Estado actual
```
git status // Enumera archivos nuevos o modificados 
```

### Manejo de ramas
```
git branch [branch-name] // Crea una nueva rama 

git checkout [branch-name] // Cambia de rama. Si hay archivos modificados, los pasa a la nueva rama

git merge [branch-name] // Combina el historial de la rama especificada con la rama actual
```

### Operaciones especiales 
En algunas situaciones, cuando estamos trabajando en diferentes ramas pueden presentarse
situaciones en donde solo queremos capturar un commit específico de una rama y pasarla a la otra,
ya que no queremos hacer un merge entre ambas porque estarían pasando otros cambios que no deseamos.
Para estos casos nos puede ayudar el comando ```cherry-pick```.

Supongamos que tenemos dos ramas A (master) y B (nuevafuncionalidad), y queremos pasar los un commit de la rama B a la rama A.

**1. Para ver los commits de la rama A realizo un git log**
```
$ git log --pretty=oneline

3cdd67fed7ce2265cb366787455da6fc34c022f5 C3A
c876d29ace62f329da3e5e2874f546fef79de9a8 C2A
1356af1f05d7630f1252618bfe5b5116c9c76654 C1A
```

**2. Cambiamos a la rama B para visualizar los commits**
```
$ git checkout nuevafuncionalidad
$ git log --pretty=oneline

e7e7b0a1a900b541cbb507d1a638cbe0c92c2697 C3B
0244a2f19abf4a38ac77b6c376512c0e0a86d9d4 C2B
c5d160eae85ebfd5631a716f39842a1f99ea947d C1B
```

Con esto se identifica el #ID del commit C2B para poder pasarlo a la rama A (master)
```
0244a2f19abf4a38ac77b6c376512c0e0a86d9d4 C2B
```

**3. Una vez teniendo el #ID del commit, cambiamos de rama a la A (master) para realizar un cherry-pick**

```
$ git checkout master
```

Al realizar un cherry-pick indicamos que solo el commit con el #ID va ser aplicado
 en la rama donde estamos actualmente, en este caso en la rama A (master). 
Para este ejemplo el commit es C2B. El formato del cherry-pick sería el siguiente: ```git cherry-pick #ID```

```
$ git cherry-pick 0244a2f19abf4a38ac77b6c376512c0e0a86d9d4

	[master adee66a] C2B
	1 file changed, 0 insertions(+), 0 deletions(-)
```

**4. Para terminar revisamos los commits y vemos que se aplicó correctamente**
   
```
$ git log --pretty=oneline
```


## Nociones generales

- Cada commit debe tener una única funcionalidad. Si, por ejemplo se corrigen dos bugs, deben realizarse dos commits separados.
- La funcionalidad debe estar completa.
- Cuando aplico el commit el código debe compilar