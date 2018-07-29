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
    ├── core                   # xxxx
    │    ├── x                    # xxxx
    │    ├── auth                   # xxxx
    │    ├── mpi                   # xxxx
    │    ├── tm                   # xxxx
    │    ├── mitos               # xxxx
    │    ├── huds          # xxxx
    │    ├── log                   # xxxx
    │    ├── status                   # xxxx
    │    └── x                   # xxxx
    ├── core                   # xxxx
    │    ├── x                    # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    └── x                   # xxxx
    ├── core                   # xxxx
    │    ├── x                    # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    └── x                   # xxxx
    ├── core                   # xxxx
    │    ├── x                    # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    ├── x                   # xxxx
    │    └── x                   # xxxx
    ├── LICENSE
    └── x

## Sitio oficial
https://www.andes.gob.ar
