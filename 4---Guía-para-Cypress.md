<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Guía para Cypress](#gu%C3%ADa-para-cypress)
  - [Características](#caracter%C3%ADsticas)
  - [Preparación del entorno](#preparaci%C3%B3n-del-entorno)
    - [Iniciar Cypress](#iniciar-cypress)
    - [Ejecutar las pruebas](#ejecutar-las-pruebas)
    - [Antes del git push](#antes-del-git-push)
  - [Desarrollando la primera prueba](#desarrollando-la-primera-prueba)
  - [Buenas prácticas](#buenas-pr%C3%A1cticas)
- [Elementos que hemos utilizado](#elementos-que-hemos-utilizado)
  - [Aserciones](#aserciones)
    - [Should](#should)
    - [Contain](#contain)
  - [Activando eventos](#activando-eventos)
    - [input](#input)
  - [Trabajando con nuestros componentes](#trabajando-con-nuestros-componentes)
    - [plex-text](#plex-text)
    - [plex-int](#plex-int)
    - [plex-phone](#plex-phone)
    - [plex-button](#plex-button)
    - [plex-select](#plex-select)
    - [plex-bool](#plex-bool)
    - [plex-info](#plex-info)
  - [Problemas encontrados](#problemas-encontrados)
    - [Identificar elementos](#identificar-elementos)
    - [No se actualizó componente](#no-se-actualiz%C3%B3-componente)
    - [Borrar contenido de un input](#borrar-contenido-de-un-input)
    - [Todavía no pudimos resolver](#todav%C3%ADa-no-pudimos-resolver)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Guía para Cypress
El objetivo de esta guía es resumir la [`documentación oficial`](https://docs.cypress.io/guides/overview/why-cypress.html) para facilitarnos su aprendizaje. De todas formas se sugiere que la lean porque hay más para aprender, en esta guía se cubre lo básico. 

Cypress es una herramienta de testing automatizado que nos permite ahorrar tiempo para realizar las pruebas de regresión. 

Para realizar estas pruebas es necesario asegurar que el sistema, incluida la base de datos, se encuentre en cierto estado para poder interactuar y verificar que el sistema se comporte como se espera. Estas verificaciones se hacen a través de las asersiones.

## Características
- Se puede leer el test de forma secuencial, en un lenguaje de alto nivel. Personas sin conocimientos en programación, pero con un poco de HTML, podrían entender la prueba.
- Espera a que se cargue completamente una página para continuar con el siguiente comando. Así se evitan errores debido a que no se encuentre un componente.
- Los comandos se pueden encadenar. La mayoría de los comandos devuelve algo, aunque sea el DOM sobre el que se trabaja, por lo que se puede encadenar los comandos con punto como en muchos lenguajes de programación.
- Al terminar las pruebas, se muestra el historial de los comandos ejecutados junto con una captura de pantalla que muestra cómo afectó al sistema. 

## Preparación del entorno

Clonar el [`proyecto de testing`](https://github.com/andes/andes-test-integracion).

Dentro de la carpeta descargada, instalar Cypress con el siguiente comando:
```javascript
npm install cypress --save-dev
```
### Iniciar Cypress
Ejecutando este comando dentro de la carpeta del proyecto, se abrirá una ventana con un listado de pruebas disponibles, separadas en carpetas de acuerdo a la organización del proyecto.
```javascript
npx cypress open
```

### Ejecutar las pruebas
Para realizar las pruebas, tanto la app como la api deben estar ejecutándose. La base de datos debe tener todos los datos necesarios para realizar la prueba. Por ejemplo, se quiere probar la búsqueda de un profesional, entonces a Cypress se le indicará que ingrese ciertos valores en los filtros de búsqueda y, de los resultados, que seleccione el profesional deseado. Si el profesional no se encuentra, Cypress lanzará un error. Es por esto que la base de datos debe tener los datos necesarios para la prueba, en este caso el profesional que se desea seleccionar de los resultados.
Del listado que se muestra en la ventana de Cypress, luego de iniciarlo, se debe seleccionar las pruebas que se desean correr y se irán ejecutando una por una hasta terminar.

### Antes del git push
Para asegurar que se puedan ejecutar bien las pruebas, se debe incluir en el proyecto un archivo con los documentos necesarios. Indicar en el pull request la colección donde se deben agregar los objetos.

## Desarrollando la primera prueba
Se debe tener acceso al enlace donde se ejecuta la funcionalidad a probar. Probablemente se necesite ingresar con un usuario y contraseña. Es por esto que las pruebas van dentro de:
```javascript
context('Aliasing', () => {
    let token
    before(() => {
        cy.login('38906735', 'asd').then(t => {
            token = t;
        })
    })
    // se indica la URL que se debe visitar en el beforeEach()
    // cada una de las pruebas
})
```

Para indicar dónde se deben correr cada una de las pruebas del archivo `.spec.js`, se utiliza el método `beforeEach()` de la librería [`Mocha`](https://mochajs.org/#hooks) que viene incluido en Cypress. Este método se ejecuta antes de cada prueba.
```javascript

 beforeEach(() => {
        cy.viewport(1280, 720)
        cy.goto('/rup', token);
    })
```

Por último van las pruebas. Es muy probable que por pantalla se desee realizar varias pruebas para abarcar múltiples caminos de ejecución. Cada una de las pruebas va dentro de un método `it`:
```javascript
it('Nombre de la prueba', () => {
    ...
 });
```
## Buenas prácticas
Dado el siguiente HTML
```HTML
<table class="table table-striped">
    <tbody>
        <tr>
            <td>
                <span *ngIf="item.paciente.activo" class="badge badge-success">Activo</span>
                <span *ngIf="!item.paciente.activo" class="badge badge-danger">Inactivo</span>
            </td>
        </tr>
    </tbody>
</table>
```
Se sugiere anidar los elementos dentro de un `get`
```javascript
cy.get('tbody tr span[class="badge badge-success"]');
```
en lugar de realizar un `find` después de un `get`, obteniendo el mismo resultado.
```javascript
cy.get('tbody').find('tr').find('span[class="badge badge-success"]');
```
# Elementos que hemos utilizado

## Aserciones 
Cada uno de las siguientes aserciones puede usarse negado anteponiendo `not`. Validan que el sistema tenga cierto estado. De no ser así, la prueba se detiene detallando el error en la consola.

### Should
Se utiliza sobre un DOM para especificar que  debe cumplir con alguna condición.

```javascript
cy.get().should (condición, valor);
 ```

Donde `condición` puede ser `have.value`, `have.text`, `have.prop`, `have.attr`, `have.class`,  `contain`, etc.

`valor` es el valor que se espera tenga el DOM. En algunos casos se puede omitir. Por ejemplo, en `should('be.empty');`

### Contain
Es igual al `should('contain', value)` solo que se aplica directamente sobre `cy`.

```javascript
cy.contains('¡El profesional se creó con éxito!');
```

Útil para verificar si se ha podido guardar exitosamente un formulario. Cambiando el mensaje y el type se verifica que sea el mensaje de éxito o fracaso esperado.

## Activando eventos
Hay eventos de teclado que deben activarse manualmente. El único que utilizamos, todavía, es el input, pero hay otros: `keydown`, `keypress`, `textInput` y `keyup`.

### input
Esta palabra se debe agregar dentro del get, luego del elemento sobre el que se quiere trabajar. Así se puede acceder al contenido del elemento, tanto para modificarlo como para leerlo y validar su contenido.


## Trabajando con PLEX
Existen diferentes comandos para trabajar con los componentes Plex([archivo de atajos](https://github.com/andes/andes-test-integracion/blob/master/cypress/support/plex.js)), para lograr que el test sea más _fácil de leer_ y conseguir una _consistencia_ entre diferentes test.

A modo de ejemplo, se trabajará con este código HTML que carece de sentido como página. Se pretende explicar los ejemplos un poco mejor que en la [`documentación oficial`](https://docs.cypress.io/guides/overview/why-cypress.html).

```HTML
<plex-layout main="8">
    <plex-layout-main>
        <div class="col-md-12">
          <form #formulario="ngForm">
            <div class="row">
              <div class="col-md-4">
                <plex-text label="Nombre" [(ngModel)]="profesional.nombre" name="profesional.nombre" 
                 [readonly]="validado" [required]="true"></plex-text>
              </div>
              <div class="col-md-4">
                <plex-text label="Apellido" [(ngModel)]="profesional.apellido" name="profesional.apellido"
                 [readonly]="validado" [required]="true"></plex-text>
              </div>
              <div class="col-md-4">
                <plex-int label="Número de Documento" [(ngModel)]="profesional.documento" 
                 name="profesional.documento" [readonly]="validado" [required]="true"></plex-int>
              </div>
            </div>
            <div class="row">
              <div class="col-md-3">
                <plex-select [data]="sexos" [(ngModel)]="profesional.sexo" name='sexo' 
                 placeholder="Seleccione..." label="Sexo" [readonly]="validado" [required]="true"></plex-select>
              </div>
              <div class="col-md-3">
                <plex-bool [(ngModel)]="noPoseeContacto" label="No posee ningún tipo de contacto" 
                 name="noPoseeContacto" (change)="limpiarContacto()"></plex-bool>
              </div>
            </div>
         </div>
    </plex-layout-main>
</plex-layout>
```

### plex-text

El comando `plexText` permite seleccionar el elemento `plex-text`. El primer argumento se utiliza para poder determinar que elemento se quiere seleccionar. Se hace a través de los atributos HTML. Este elemento es encadenable con otros comandos de cypres. Ejemplos:  

```javascript
cy.plexText('label="Nombre"').type('María Patricia');

cy.plexText('label="Nombre"', 'María Patricia'); // Atajo rápido

cy.get('div.header).plexText('label="Nombre"').should('have.value', 'María'); 
```

Tambíen existe el comando `plexTextArea` para poder manejar cajas de observaciones. 

### plex-int

El comando `plexInt` permite seleccionar el elemento `plex-int`. Tiene exactamente las mismas habilidades que el `plexText`, es decir, que se encadenable con otros comandos de cypress.

```javascript
cy.plexInt('label="Documento"').type('34934567');

cy.plexText('name="documento"', '34934567'); // Atajo rápido

cy.get('div.header).plexInt('label="documento"').should('have.value', '3493453332'); 
```

### plex-phone

El comando `plexPhone` permite seleccionar el elemento `plex-phone`. 
```javascript
cy.plexPhone('label="Telefono"').type('34934567');

cy.plexPhone('name="telefono"', '34934567'); // Atajo rápido

cy.get('div.header).plexPhone('label="documento"').should('have.value', '3493453332'); 
```

### plex-datetime

El comando `plexDatetime` permite seleccionar el elemento `plex-datetime`. 
```javascript
cy.plexDatetime('label="Fecha de Nacimiento"').type('01/01/2000');

cy.plexDatetime('name="fechaNacimiento"', '01/01/2000'); // Atajo rápido

cy.get('div.header).plexDatetime('label="Fecha de Nacimiento"').should('have.value', '01/01/2000'); 

```
### plex-button
Para trabajar con botones tenemos dos comandos: `plexButton` y `plexButtonIcon`. El botón se selecciona por el texto que tiene dentro. Y existe la variante para los botones que contienen iconos.

```javascript

cy.plexButton('Actualizar').click();

cy.plexButtonIcon('phone-plus').click();
```

### plex-select

Para el elemento `plex-select` existen dos comandos, uno para escribir en el input y seleccionar la _primera_ opción, y otro comando para seleccionar una opción por ID.

* `plexSelect`: Recibe como primer parámetro el selector(igual que los elementos anteriores) y como segundo parámetro el ID del elemento a seleccionar.

* `plexSelectType`: Recibe como primer parámetro el selector(igual que los elementos anteriores) y como segundo parámetro el texto a escribir en el input.

```javascript
// Elige la opción con ID
cy.plexSelect('label="Tipo"', 'fijo');  

// Selec anidado
cy.get('fieldset').contains('Datos de contacto').plexSelect('label="Tipo"', 'email');

// Selecciona la opción vía texto
cy.plexSelectType('name="sexo"', 'Masculino'); 

// Chequear que este seleccionada la opción
cy.plexSelectType('name="sexo"').contains('Masculino'); 

```

### plex-bool 

Para seleccionar un elemento `plex-bool`, se utiliza el comando `plexBool`. Recibe como primer parámetro el selector del elemento y como segundo parámetro (opcional) el estado al que pasara el bool.

```javascript

cy.plexBool('name="viveProvActual"', true);

cy.plexBool('name="viveProvActual"', true).should('be.checked');

```

### plex-info

Para las alertas con confirmaciones, se utiliza el comando `swal`.

```javascript
cy.swal('confirm');

cy.swal('cancel');
```

## Problemas encontrados
### Identificar elementos
 Si se tiene varios elementos del mismo tipo que no pueden identificarse unívocamente porque tienen el mismo label, name, etc., se debe aprovechar del contexto donde se encuentran estos elementos.
``` HTML
<plex-layout main="8">
    <plex-main>
        <plex-text label="Nombre" [(ngModel)]="profesional.nombre" name="profesional.nombre"></plex-text>
    </plex-layout-main>
    <plex-layout-sidebar>
        <plex-text label="Nombre" [(ngModel)]="profesional.nombre" name="profesional.nombre"></plex-text>
    </plex-layout-sidebar>
</plex-layout>
```
En este caso si quisiéramos obtener el primer `plex-text` utilizamos el comando `.first()`.
```javascript
cy.get('plex-text[label="Nombre"] input').first();
```
Para obtener el segundo `plex-text` se anida el `get`.
```javascript
cy.get('plex-layout-sidebar plex-text[label="Nombre"] input');
```

### No se actualizó componente
Hay veces que se interactúa con un componente y luego otros componentes reaccionan y Cypress continúa con la prueba sin esperar que los componentes reaccionen. Por ejemplo, cuando se registra un profesional, existe un botón que permite validarlo por Renaper. Este es un proceso que lleva unos segundos, que una vez terminado hay unas acciones. Si se encontró en Renaper, completa algunos datos del formulario. En caso contrario se muestra un cartel indicando la situación. Entonces hay que utilizar el comando `wait()` para indicar a Cypress que debe esperar la cantidad de milisegundos ingresada como parámetro antes de continuar con la ejecución de comandos.

```typescript
// Aquí se realiza la prueba de que sí se puede validar por Renaper
cy.get('plex-layout-sidebar plex-button[label="Validar con servicios de Renaper"]').click();
cy.wait(10000); // espera de 10 segundos
// después de validar, se cargan estos campos. Confirmo que se hayan cargado los datos correctos
cy.get('plex-text[label="Nombre"] input').should('have.value', 'Pedro Rodrigo'); 
cy.get('plex-text[label="Apellido"] input').should('have.value', 'Gutierrez');
cy.get('plex-datetime[label="Fecha de nacimiento"] input').should('have.value', '05/03/1991');

// Aquí se realiza la prueba de que no se puede validar por Renaper
cy.get('plex-layout-sidebar plex-button[label="Validar con servicios de Renaper"]').click();
cy.wait(10000); // espera de 10 segundos
cy.contains('El profesional no se encontró en RENAPER'); // se levanta un plex-info lanzado en el component.ts
cy.get('button[class="swal2-confirm btn btn-warning"]').contains('Aceptar').click(); // click en el botón Aceptar de color naranja

// Esta sería otra opción para utilizar el operador wait. Con esto se espera a que la API devuelva los resultados. Así se evita depender del rendimiento del sistema. No se desperdicia tiempo al poner mas segundos de los necesarios ni fracasa la prueba porque la API demora más del tiempo especificado
cy.route('**/api/modules//fuentesAutenticas/renaper**').as('renaper'); // establece una ruta y le asigna un alias. Los ** actúan como puntos suspensivos. Puede haber algo antes o algo después, lo que importa es si matchea como aparece acá, le asigna el alias "renaper"
cy.get('plex-layout-sidebar plex-button[label="Validar con servicios de Renaper"]').click(); // realizo el evento que dispara la consulta a la API
cy.wait('@renaper').then(function(xhr) { // 
            // se ejecuta solo si se ejecutó una consulta a "renaper"
        });
```

### Borrar contenido de un input
Cuando se desea escribir sobre un componente, el `type()` concatena a lo que ya tiene. Si este componente tiene cargado algo ya y se necesita reemplazarlo por otro valor, se debe utilizar los [`argumentos`](https://docs.cypress.io/api/commands/type.html#Arguments) `{selectall}` y `{backspace}` para seleccionar todo el contenido y borrarlo.

```javascript
// suponiendo que tengo un filtro de fecha que está cargado con el día de hoy por defecto y quiero cambiarlo a 10/10/2018
cy.get('plex-datetime[name="fechaDesde"] input').type('{selectall}{backspace}10/10/2018');
// O podría guardar la fecha en una variable
 let proximaSemana = Cypress.moment().add(7, 'days').format('DD/MM/YYYY');
cy.get('plex-datetime[name="fechaDesde"] input').type('{selectall}{backspace}' + proximaSemana);
```
### Todavía no pudimos resolver
- Verificar que los componentes estén deshabilitados. Cypress no da soporte a esta propiedad (v3.4.0).
