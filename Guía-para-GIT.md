<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Guía para utilización de GIT](#gu%C3%ADa-para-utilizaci%C3%B3n-de-git)
  - [Comandos frecuentes](#comandos-frecuentes)
    - [Actualización periódica con master](#actualizaci%C3%B3n-peri%C3%B3dica-con-master)
    - [Estado actual](#estado-actual)
    - [Manejo de ramas](#manejo-de-ramas)
    - [Operaciones especiales](#operaciones-especiales)
  - [Cómo realizar commits](#c%C3%B3mo-realizar-commits)
    - [Hacer commits pequeños](#hacer-commits-peque%C3%B1os)
    - [Usar estilo imperativo](#usar-estilo-imperativo)
    - [Ejemplos de mensajes de commits que deben evitarse](#ejemplos-de-mensajes-de-commits-que-deben-evitarse)
    - [Referencias especiales en GitHub](#referencias-especiales-en-github)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Guía para utilización de GIT

## Comandos frecuentes

### Actualización periódica con master
Cada vez que se realice una publicación en producción, actualizar la rama en la que trabajamos:

```
git pull master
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

## Cómo realizar commits

### Hacer commits pequeños
- La bitácora de commits deben contar una historia. 
- Los mensajes deben ser cortos y explicitar cuáles son los cambios realizados.
- Cada commit debe tener una única funcionalidad. Si, por ejemplo se corrigen dos bugs, deben realizarse dos commits separados.
- La funcionalidad debe estar completa.
- Cuando aplico el commit el código debe compilar

### Usar estilo imperativo
Escribir los mensajes en presente como si se le indicase a alguien una acción a seguir. No escribir en pasado.
Se puede utilizar la siguiente frase para ayudar a formular el mensaje:
> Si se aplica este commit, se _(commit message)_
> 
> Si se aplica este commit, se _resuelve el problema con iPhone_
> 
> Si se aplica este commit, se _actualiza funcionalidad de agendas_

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
  
### Referencias especiales en GitHub
- fix #123 // cierra automáticamente el issue #123
- close #345 // cierra automáticamente el issue #345
- merge #678 into master  // referencia el pull request #678
