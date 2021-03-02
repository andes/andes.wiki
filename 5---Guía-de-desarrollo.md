<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Guía de desarrollo](#gu%C3%ADa-de-desarrollo)
    - [Actualización periódica con master](#actualizaci%C3%B3n-peri%C3%B3dica-con-master)
    - [Lint](#lint)
  - [General](#general)
        - [Arrow functions](#arrow-functions)
        - [Imports](#imports)
        - [Nombre de variables](#nombre-de-variables)
        - [Strings](#strings)
        - [Comentario de código](#comentario-de-c%C3%B3digo)
  - [Express](#express)
        - [Nombre de rutas](#nombres-de-rutas)
        - [No usar comodines en las rutas](#no-usar-comodines-en-las-rutas)
        - [Usar nombres adecuados](#usar-nombres-adecuados)
        - [Uso de middleware](#uso-de-middleware)
  - [Mongoose](#mongoose)
        - [Importar solo los elementos necesarios.](#importar-solo-los-elementos-necesarios)
        - [Nombres de schemas y modelos](#nombres-de-schemas-y-modelos)
        - [Interfaces](#interfaces)
  - [Async vs Promises](#async-vs-promises)
          - [Iteraciones for](#iteraciones-for)
          - [Concurrencia](#concurrencia)
          - [new Promise()](#new-promise)
        - [Callbacks](#callbacks)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Guía de desarrollo

### Actualización periódica con master

Cada vez que se realice una publicación en producción, actualizar la rama en la que trabajamos:

```
git pull origin master
```

### Lint

Antes de cada commit o al final del desarrollo lintear el código con el siguiente comando: 

```javascript
npm run lint -- --fix 
```

En VSCode se puede agregar la extensión [TSLINT](https://marketplace.visualstudio.com/items?itemName=eg2.tslint) y cambiar la configuración para que se corrijan algunos errores al guardar el archivo. 

```javascript
"tslint.autoFixOnSave": true
```
## General

##### Arrow functions
Usar [`arrow functions`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) en rutas, callback, promises y demás parte del código. 

```javascript
router.get('/home', (req, res, next) => {
    doSomething();    
});
```

En casos particulares no es posible usar las `arrow functions` porque se pierde la referencia a `this`. Por ejemplo, en los hooks de mongoose:

```javascript
PacienteAppSchema.pre('save', function (next) {
    this.nombre = 'Ejemplo'
});
```

##### Imports

Importar solo los elementos requeridos. Desalentar la importación general de un modulo:

```javascript
import * as users from '../schemas/user';

...

users.User.find();

```

Reemplazar por: 

```javascript
import { User } users from '../schemas/user';

...

User.find();
```

(*) Excepto en los casos que se importen muchos elementos.
 
##### Nombre de variables

Usar nombres descriptivos de variables. Evitar el uso de nombres como `data`. User el nombre en plural cuando hablamos de un array de objetos.

```javascript
let data = await User.find({ }); // Wrong
let users = await User.find({ }); // Okey

let response = await request.get(url); // Okey

let user  = await User.find({ }); // Wrong
let user  = await User.findOne({ }); // Okey
```

Agregar el tipo de variable en el caso que no pueda ser inferido.

```javascript
router.post('/login', (req, res, next) => {
    let email: String = req.body.email;
    let password: String = req.body.password;
    ...
});
```

##### Strings

Usar [`Template Literals`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) para concatenar strings.

```javascript
const nombre = 'Mi nombre es: "' + nombre + '"';  // Wrong
const nombre = `Mi nombre es: "${nombre}"`;  // Okey
```

##### Comentario de código

Escribir un breve comentario de cada función y rutas desarrolladas. Se recomienda la extensión de VSCode [Document This](https://marketplace.visualstudio.com/items?itemName=joelday.docthis).

```javascript

/**
 *  Generan un token JWT apartir de una cuenta de usuario
 *  @param {object} user Usuario a registrar
 *  @param {object} profesional Objecto profesional relacionado con la cuenta de usuario
 *  @param {array} permisos Listado de permisos
 */
function generateToken(user, profesional, permisos) {
    ...
}

```

## Express

#### Nombres de rutas
Los nombres de las rutas deben estar escritas en **kebab-case**

```
/api/modules/recurso-general/recurso-especifico
```

##### No usar comodines en las rutas

El uso de comodines en la rutas puede traer problemas al cambiar el orden de las rutas o al agregar una nueva antes que esta.

```javascript
router.get('/recurso/:id*?', (req, res, next) => {
    if (req.params.id) {
        doSomething(req.params.id);
    } else {
        doSomethingElse();
    }
});
```

Reemplazar por: 

```javascript
router.get('/recurso/:id', (req, res, next) => {
    
    doSomething(req.params.id);
    
});

router.get('/recurso', (req, res, next) => {
    
    doSomethingElse();

});
```

##### Usar nombres adecuados
Seguir el estilo RESTFull siempre que sea posible. Respetar los metodos HTTP (GET, POST, PUT, PATCH) y el nombre del recurso. 


```javascript
router.get('/paciente', (req, res, next) => {});
router.get('/paciente/:id', (req, res, next) => {});
router.post('/paciente', (req, res, next) => {});
router.patch('/paciente/:id', (req, res, next) => {});
```

Cuando se quiere actualizar solo una parte del recurso se puede granularizar las rutas de esta forma:

```javascript
router.get('/prestacion/:id/estado', (req, res, next) => {}); // Historial de estados
router.post('/prestacion/:id/estado', (req, res, next) => {}); // Cambia a un estado nuevo
router.delete('/prestacion/:id/estado/:id', (req, res, next) => {}); // Deshace una modificación.
```

Ejemplo más concreto: 

```javascript
router.patch('/prestaciones/:id', (req, res, next) => {
    let prestacion = await Prestacion.findById(req.params.id);
    switch (req.body.op) {
        case 'paciente':
            if (req.body.paciente) {
                prestacion.paciente = req.body.paciente;
            }
            break;

    ...
});

// Ruta más detallada: 
router.patch('/prestaciones/:id/paciente', (req, res, next) => {
    let prestacion = await Prestacion.findById(req.params.id);
    
    prestacion.paciente = req.body.paciente;
    
    ...
});

```

##### Uso de middleware

```javascript
import { Auth } from '../../../auth/auth.class';
import { Router } from 'express';
let router = Router();


// Forma rápida de proteger varias rutas
router.use('/prestacion', Auth.authenticate());

// Chequeo general de un permiso.
router.use('/prestacion', (req, res, next) => {
    if (!Auth.check('prestacion:estado:?')) {
        return next(403);
    }
    return next();
});

router.get('/prestacion/:id/estado', (req, res, next) => {}); // Historial de estados
router.post('/prestacion/:id/estado', (req, res, next) => {}); // Cambia a un estado nuevo
router.delete('/prestacion/:id/estado/:id', (req, res, next) => {}); // Deshace una modificación.

export = router;
```

## Mongoose 

##### Importar solo los elementos necesarios.

```javascript
import { mode, Model, Document, Types, SchemaTypes } from 'mongoose';

```

##### Nombres de schemas y modelos

- Los nombres de schemas y modelos deben arrancar en mayúscula.
- El schema debe terminar con la palabra `Schema`.
- Las collecciones tienen que estar en plural y los modelos en singular.

```javascript
import { mode, Model, Document, Types, SchemaTypes } from 'mongoose';

export let UserSchema = new Schema({
    ...
});

export User = model('users', UserSchema, 'users');

```

##### Interfaces

Como un agregado al modelo, se puede agregar su interfaz.

```javascript
import { mode, Model, Document, Types, SchemaTypes } from 'mongoose';

export interface IUser extends Document {
    nombre: String;
    apellido: String;
    codigo: SchemaTypes.ObjectId;
}

export let UsersSchema = new Schema({
    nombre: String,
    apellido: {
        type: String,
        required: true
    },
    codigo: SchemaTypes.ObjectId
});

export User: Model<IUser> = model<IUser>('users', UsersSchema, 'users');

```

## Async vs Promises
Fomentar el uso de async/await en el desarrollo general de la aplicación.

```javascript
prestacionLegacy.find({ codigo: req.query.codigo }, function (err, data) {
    if (err) {
        return next(err);
    }
    res.json(data);
});
```

Reemplazar por: 

```javascript
try {
    let users = await User.find({ codigo: req.query.codigo });
} catch (e) {
    return next(err);
}
```

###### Iteraciones for
El uso de async/await dentro de un `for` provoca la serialización del for. Usar el paquete `async` o la función `Promise.all` para evitar este efecto.

Sugerencia de uso: 

```javascript
let users = await User.find({ ... });
let promises = users.map((user) => {
    return doStaff(user); // doStaff devuelve una promises
});
await Promise.all(promises);
```

###### Concurrencia

```javascript
try {
    const _users = User.find({ codigo: req.query.codigo });
    const _prestaciones = Prestaciones.find({ nombre: req.query.nombre });

    let [users, prestaciones] = await Promises.all([_users, _prestaciones]);

    ...

} catch (err) {
    return err;
}
```

###### new Promise()
Esta prohibido el uso de la sentencia `new Promise` excepto que un modulo **externo** no haya implementado promesas. Casi todos los modulos de `node` y los externos instalados desde `npm` ya implementan la metodología de promesas.

```javascript

// Funcionalidad encapsulada en una Promise.
function find() {
    new Promise((resolve, reject) => {
        User.find({ ... }).then((users) => {
    
            ...
    
            return resolve(users);
        })
    });
}

// Devolver directamente la promise del find.
function find() {
    return User.find({ ... }).then((users) => {

        ...

        return users;
    });
}


// Funcionalidad implementada con await.
async function find() {
    let users = await User.find({ ... });

    ...

    return users;
}


```

##### Callbacks

Si un modulo externo a Andes solo presenta su funcionalidad bajo el patrón de callbacks, encapsular la función en una `Promise` y luego continuar usando async/await. 

```javascript
async function soapClient(url, opciones) {
    return new Promise((resolve, reject) => {
        soap.createClient(url, opciones, (errCreate, client) => {
            if (errCreate) {
                return reject(errCreate);
            }
            return resolve(client); 
            
        });
    });
}

...

let cliente = await soapClient(...);

```
