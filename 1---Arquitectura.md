<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contenido

- [Esquema de la arquitectura](#esquema-de-la-arquitectura)
  - [Core](#core)
  - [Apps](#apps)
  - [Interoperabilidad](#interoperabilidad)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Esquema de la arquitectura

![Arquitectura](https://github.com/andes/andes.github.io/raw/master/images/arquitectura.v2018.png)

1. **Core**: componentes básicos del núcleo de ANDES
2. **Apps**: aplicaciones básicas que implementan las herramientas administrativas y asistenciales más usadas en el ámbito de la salud.
3. **Interoperabilidad**: capa segura de comunicación HL7, FHIR & WebHooks

### Core

| Componente  | Descripción |
| ------------- | ------------- |
| MPI  | Master Patient Index  |
| HUDS  | Historia de Salud |
| TM  | Tablas Maestras |
| MITOS  | Terminología & Mapeos  |

### Apps

| Componente  | Descripción |
| ------------- | ------------- |
| CITAS  | Agendas & Turnos  |
| RUP  | Registro Universal de Prestaciones |
| Mobile App | Aplicación móvil para acceso de pacientes y profesionales |
| Third party | Aplicaciones que se integran al ecosistema ANDES |

### Interoperabilidad

| Componente  | Descripción |
| ------------- | ------------- |
| Nativa | APIs de cada aplicación nativa  |
| CDA  | Creación, guardado y lectura de documentos clínicos [CDA](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=7) compatible con [MAIS](https://www.mais.org.ar/) |
| FHIR | APIs [FHIR](https://www.hl7.org/fhir/) |
| Webhooks | Registración a [eventos](https://developer.github.com/webhooks/)  |
