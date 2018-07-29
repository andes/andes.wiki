![ANDES](https://github.com/andes/andes.github.io/raw/master/images/logo.png)

## Arquitectura

![Arquitectura](https://github.com/andes/andes.github.io/raw/master/images/arquitectura.v2018.png)

1. **Core**: componentes básicos del núcleo de ANDES
2. **Apps**: aplicaciones básicas que implementan las herramientas administrativas y asistenciales más usadas en el ámbito de la salud.
3. **Interoperabilidad**: capa segura de comunicación HL7/FHIR entre las aplicaciones y el core

### Core

| Componente  | Descripción | Docs |
| ------------- | ------------- | ------------- |
| MPI  | Master Patient Index  | *Próximamente* |
| HUDS  | Historia de Salud  | *Próximamente* |
| TM  | Tablas Maestras | *Próximamente* |
| TERM  | Servidor de terminología | *Próximamente* |

### Apps nativas

| Componente  | Descripción | Docs |
| ------------- | ------------- | ------------- |
| CITAS  | Agendas & Turnos | *Próximamente* |
| RUP  | Registro Universal de Prestaciones  | *Próximamente* |
| Mobile App | Aplicación móvil para acceso de pacientes y profesionales | *Próximamente* |

## Código fuente
El código fuente de las aplicaciones y componentes está en sus respectivos [proyectos](https://github.com/andes)
Para mejor organización y navegación, el código está organizado de la siguiente manera:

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
    │    ├── huds                   # Historia de salud
    │    ├── mitos                  # Terminología & mapeos
    │    ├── mpi                    # Master Patient Index
    │    └── tm                     # Tablas maetras (organizaciones, profesionales, ...)
    ├── shared                      # Conponentes compartidos entre las aplicaciones
    │    ├── auth                   # Autenticación y Autorización
    │    ├── log                    # Utilidades de logging
    │    ├── status                 # Monitor de estado
    │    └── ...                  
    └── ...

