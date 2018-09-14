<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Guía para utilización de GIT](#gu%C3%ADa-para-utilizaci%C3%B3n-de-git)
    - [Comandos frecuentes](#comandos-frecuentes)
        - [Actualización periódica con master](#actualizaci%C3%B3n-peri%C3%B3dica-con-master)
        - [Estado actual](#estado-actual)
        - [Manejo de ramas](#manejo-de-ramas)
        - [Operaciones especiales (ESCRIBIR)](#operaciones-especiales-escribir)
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

### Operaciones especiales (ESCRIBIR)
```
git cherrry [branch-name] // xxxxx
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
