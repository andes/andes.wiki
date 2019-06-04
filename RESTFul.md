# Guía de desarrollo de una API REST 

> The key principles of REST involve separating your API into **logical** resources. 
> These resources are manipulated using HTTP requests where the method (GET, POST, PUT, PATCH, DELETE) 
> has specific meaning.

La clave principal de REST consiste en separar nuestra API en `recursos lógicos` que son manipulados mediante consultas HTTP donde cada método tiene un significado específico. 

Estos recursos no siempre deben mapear uno a uno con nuestra base de datos. Una colección de mongo puede contener varios recursos lógicos o un recurso puede directamente no existir en la base de datos. 

El principio REST define los siguientes métodos **básicos** para manejar operaciones CRUD(ABM):

| METHOD | PATH           | ACTION                                |
|--------|----------------|---------------------------------------|
| GET    | /resources     | Devuelve una lista de elementos       |
| GET    | /resources/:id | Obtiene un elemento específico        |
| POST   | /resources     | Crea un nuevo elemento                |
| PATCH  | /resources/:id | Modifica un elemento de forma parcial |
| PUT    | /resources/:id | Modifica un elemento en su totalidad  |
| DELETE | /resources/:id | Borra un elemento                     |

Es obligatorio usar el nombre del recurso en plural (ej: /pacientes, /agendas).

## Subrecursos

Cuando trabajamos con "relaciones" o subdocumentos dentro de un recurso que son _dependientes_ sí o sí del padre podemos anidar las rutas de las siguiente manera:

| METHOD | PATH                             | ACTION                                |
|--------|----------------------------------|---------------------------------------|
| GET    | /resources/:id/subresources      | Devuelve una lista de subelementos    |
| GET    | /resources/:id/subresources/:id  | Obtiene un subelemento del padre      |
| POST   | /resources/:id/subresources      | Crea un nuevo subelemento             |
| PATCH  | /resources/:id/subresources/:id  | Modifica un elemento de forma parcial |
| PUT    | /resources/:id/subresources/:id  | Modifica un elemento en su totalidad  |
| DELETE | /resources/:id/subresources/:id  | Borra un elemento                     |

Ejemplos: 
```
* POST  /pacientes/1/contactos    - Agrega un nuevo contacto al paciente #1
* PATCH /pacientes/1/contactos/56 - Modifica el contacto con id #56 del paciente #1
* GET   /prestaciones/4/estados  - Devuelve el historial de estados de una prestación
```
**Nota**: Dependiendo de la situación en los métodos GET, los subdocumentos se pueden devolver directamente al consultar por el documento padre. 

### Operaciones especiales

En muchas ocasiones hay operaciones que no se ajustan a los principios REST. Existen distintos métodos para solventar dichas situaciones:

+ Una acción compleja puede ser mapeada a un campo del recurso y accionada mediante un PATCH al cambiar su valor. 
+ Tratar una acción como un subrecurso. Por ejemplo, GITHUB deja marcar como favorito un gist mediante  `PUT /gists/:id/star` y desmarcar con `DELETE /gists/:id/star`
+ Algunas veces es muy complejo mapear una acción especifica al estandar REST, por ejemplo una búsqueda multi-recurso. En esos casos, es correcto crear un Endpoint necesario y dejar bien **documentado**.

### Parámetros especiales en GET

Los métodos GET deben implementar los siguientes parámetros especiales:

* **skip**: Cantidad de elementos al saltear (útil para paginar).
* **limit**: Cantidad de elementos a devolver por la API (útil para paginar).
* **fields**: Campos del recurso a devolver. Ejemplo= `fields=+nombre +apellido` o `fields=-fechaNacimiento -sexo` 
* **search**: En algunos recursos cuando se quiere hacer una búsqueda por texto en múltiples campos, utilizar el parámetro search. Ejemplo: `GET /pacientes?search=jua pere`.

### Filtros
Dependiendo del campo a filtrar y del tipo de dato, se establecen las siguientes formas de búsqueda según el tipo:

* **Boolean**: Utilizar las palabras claves __true_ y _false_.
* **Number**: El filtro se hacer por igualdad.
* **String:**:  El filtro será por igualdad, a menos que se anteponga el símbolo ^ para las búsquedas parciales o por expresiones regulares.

Ejemplo: `GET /pacientes?nombre=^uan`.

* **Array**: Los filtros de un campo de tipo array se realizarán de la siguiente manera: `campo=key|value`. Donde la `key` y el `value` se mapearan internamente a un par de campos del array. El `valor` puede ser opcional.

Ejemplo: En el recurso paciente, para filtrar por identificadores, la `key` es _entidad_ y el `value` es _valor_:

```
GET /pacientes?identificadores=ANDES|123
```

Busca todos los pacientes que tengan como identificador ANDES con el valor 123. 





Fuente: https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api