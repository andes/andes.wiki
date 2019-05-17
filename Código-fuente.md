<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Organización general](#organizaci%C3%B3n-general)
- [API (https://github.com/andes/api)](#api-httpsgithubcomandesapi)
- [APP (https://github.com/andes/app)](#app-httpsgithubcomandesapp)
- [Routing (https://github.com/andes/app)](#routing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

El código fuente de las aplicaciones y componentes está en sus respectivos [proyectos](https://github.com/andes).
Para mejor organización y navegación, el código sigue el esquema de la [arquitectura de ANDES](Arquitectura).

### Organización general

    .
    ├── apps                        # Aplicaciones
    │    ├── citas                  # Turnos & Agendas
    │    ├── mobileApp              # Aplicaciones móvil
    │    ├── rup                    # Registro Universal de Prestaciones
    │    └── ...                  
    ├── connect                     # Capa de interoperabilidad
    │    ├── cda                    # HL7's CDA
    │    ├── fhir                   # APIs FHIR
    │    └── webhooks               # Eventos
    ├── core                        # Componentes del núcleo de ANDES
    │    ├── auth                   # Autenticación y Autorización
    │    ├── huds                   # Historia de salud
    │    ├── mitos                  # Terminología & mapeos
    │    ├── mpi                    # Master Patient Index
    │    └── tm                     # Tablas maestras (organizaciones, profesionales, ...)
    ├── shared                      # Componentes compartidos entre las aplicaciones
    │    ├── log                    # Utilidades de logging
    │    ├── status                 # Monitor de estado
    │    └── ...                  
    └── ...

### API (https://github.com/andes/api)
Cada modulo va a estar separado por recursos y dentro de este se van a agregar los siguientes archivos:

    .
    ├── core                        
    │    ├── mpi
    │    │   ├── pacientes
    │    │   |   ├── pacientes.controler.ts
    │    │   |   ├── pacientes.controler.spec.ts
    │    │   |   ├── pacientes.routes.ts
    │    │   |   ├── pacientes.routes.spec.ts
    │    │   |   ├── pacientes.schema.ts
    │    │   |   ├── pacientes.schema.spec.ts
    │    │   |   ├── pacientes.interfaces.ts
    │    │   |   └── ...
    │    │   └── ...                 
    │    └── ...                   
    └── ...

Cada archivo va acompañado con sus test unitarios correspondientes. 


Componentes como RUP, por su complejidad, están subdivididos en subcomponentes

    .
    ├── apps                        
    │    ├── rup                    # Registro Universal de Prestaciones
    │    │   ├── ambulatorio        # Módulo ambulatorio
    │    │   │   ├── controllers       
    │    │   │   ├── jobs              
    │    │   │   ├── routes           
    │    │   │   └── schemas    
    │    │   ├── internacion        # Módulo de internación
    │    │   │   └── ...  
    │    │   └── laboratorio        # Módulo de laboratorio
    │    │   │   └── ...  
    │    │   └── shared             # Componentes compartidos
    │    │       └── ...                 
    │    └── ...                   
    └── ...

### APP (https://github.com/andes/app)
Cada componente tiene 7 directorios que organizan los archivos.

    .
    ├── core                        
    │    ├── mpi
    │    │   ├── assets             # Images & SCSS
    │    │   ├── components         # Componentes
    │    │   ├── controllers        # Controladores y funciones compartidas
    │    │   ├── directives         # Directivas
    │    │   ├── interfaces         # Interfaces
    │    │   ├── pipes              # Pipes
    │    │   └── services           # Servicios
    │    └── ...                 
    ├── shared
    │    ├── assets           
    │    ├── components       
    │    ├── controllers       
    │    ├── directives        
    │    ├── interfaces       
    │    ├── pipes            
    │    └── services          
    └── ...                 

#### App routing 
El routing en la aplicación debe seguir el mismo esquema que el código fuente:

```javascript
{ path: 'apps/rup/internacion/cama', component: CamaCreateUpdateComponent, canActivate: [RoutingGuard] },
{ path: 'apps/rup/internacion/mapaCamas', component: MapaDeCamasComponent, canActivate: [RoutingGuard] },
...
```