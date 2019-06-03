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

Utilizar una única forma de implementar filtros en una query. Para las búsquedas parciales o por expresiones regulares en campos tipo _string_, se deberá anteponer el símbolo ^. Ejemplo: `GET /pacientes?nombre=^uan`.  En caso que no exista dicho símbolo, el filtro será por igualdad.  Para los campos de tipo _Array_, los filtros se realizarán por entidad y valor.

identificadores = entidad1 | valor1. 
Ejemplo: `GET /pacientes?identificadores=ANDES|123`.







Fuente: https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api