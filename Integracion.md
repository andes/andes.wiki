![ANDES](https://github.com/andes/andes.github.io/raw/master/images/logo.png)

## Integración de servicios ANDES
El principal objetivo es estandarizar el intercambio de documentación clínica.
Actualmente países como Estados Unidos, Canadá, Australia o los de la Unión Europea y hasta algunos países de Latinoamérica como Chile, Uruguay y Brasil han hecho un esfuerzo para estandarizar su intercambio de información de salud. Para lograr esto se han apegado a estándares como HL7 V2.x , HL7 CDA R2 y FHIR.

### CDA: Clinical Document Architecture

El estándar HL7, CDA es un estándar de etiquetas de documentos que especifica la estructura y semántica de documentos clínicos con el propósito de intercambio entre los proveedores de salud y los pacientes. Este estándar define un documento clínico teniendo las siguientes características:

* Persistencia
* Responsabilidad
* Potencial de autenticación
* Contexto
* Completitud
* Legibilidad por el humano

### Pasos a seguir

1) Identificación y registración de la fuente auténtica proveedora de los documentos clínicos.
2) Elaboración de nu acuerdo de interoperabilidad entre la fuente proveedora y el Ministerio de Salud de la Provincia del Neuquén.
3) Definición de los tipos de prestaciones.
4) Obtención de los permisos para interoperar con la generación de un token de aplicación.
5) Instructivo para iniciar el intercambio de información (link a swagger)

#### Identificación y registración de la fuente auténtica

Es necesario que te indentifiquemos como organización generadora de datos de salud, para poder registrarte en nustro sistema y brindarte un acceso al mismo.

Entonces, como primer paso hay que enviar un email a info@andes.gob.ar con los datos de la organización y un teléfono de contacto para que podamos realizar una primera comunicación.

Nos comunicaremos con vos, para...

#### Autentificación

Luego de cargar sus datos en nuestro sistema, le enviaremos su identificador de la organización y un __token de aplicación__, el cúal es necesario para autentificarse cada vez que te comunique con nuestros servicios.

La iteracción con nustros servicios, se realiza mediante el protocolo HTTP y requiere incluir el siguiente header para autentificarse:

```
Authorization: JWT [token]
```

### Formas de interoperar

Actualmente, proveemos dos servicios para alimentar el repositorio de CDA. Por un lado, es posible injectar directamente un CDA generado por la organización de origen. Sin embargo, aquellas organizaciones que no tengan la cantidad de recursos para generar sus propios CDAs, proveemos un servicio para la generación automatica del mismo.

En ambos casos, revisar la [documentación](https://app.andes.gob.ar/docs) técnica de nuestros servicios.


### Recepción de documentos clínicos

Almacena el CDA enviado en el repositorio central:

* Un archivo XML
* Archivo Adjunto (PDF)

### Generación de documentos clínicos:
Genera un CDA a partir de la siguiente información:
1) Estructura de datos esperada:

    * Paciente (Nombre, Apellido, Documento, FechaNacimiento, Sexo)
    * Identificador de la prestación (id)
    * Tipo de prestación (Snomed CT)
    * Fecha de la prestación
    * Profesional (Médico)
    * Cie10 (codificación de diagnóstico)
    * Texto (Texto libre con la evolución de esa prestación)
    * Archivo Adjunto (PDF)