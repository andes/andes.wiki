![ANDES](https://github.com/andes/andes.github.io/raw/master/images/logo.png)

# 🚀 Checklist para puesta en marcha de ANDES

1. 💻 Requisitos de las computadoras
- Windows 7, Windows 10, Linux con un navegador de última generación instalado. Recomendamos Google Chrome o Mozilla Firefox.
- El navegador debe estar actualizado a la versión más reciente. Para descargar Chrome [ingrese a este link](https://www.google.com/chrome/)
- Hardware con un mínimo de 4 GB de RAM
- Un puerto USB disponible para conexión de scanner de DNI (si es necesario)

2. 💳 Scanner de DNI
- Las computadoras que funcionen como Punto de Acreditación de pacientes deben tener un scanner de códigos de barra 2D compatible con formato PDF417
- Recomendamos el dispositivo [Honeywell MK7580g](https://www.honeywellaidc.com/products/barcode-scanners/hands-free/genesis-7580g) el cual debe estar configurado con [esta guía](https://github.com/andes/andes/raw/master/docs/ANDES%20Configuracion%20escaner%20MPI.pdf)

3. 📄 Listar todas las prestaciones médico-asistenciales que serán registradas. ANDES utiliza el concepto de _Prestación_ para toda actividad realizada en una organización de salud. Las prestaciones incluyen consultas, prácticas, procedimientos, etc.

 Prestación | Identificador de SNOMED (opcional)
 ---------------------- | ------- 
 Prestación 1          | 123456 
 Prestación 2          | 
 Prestación n          | ....

4. ✅ Listar todos los usuarios, el perfil y las prestaciones a las que tiene acceso (para dar turnos, registrar una consulta, etc)

 DNI | Nombre | Apellido | Perfil | Prestaciones
 --- | ------ | ------- | ------- | -------------
  12.345.678   | ...        | ...        |     Adminstrativo/Médico/Técnico    | ...
 
5. 👨 Cada persona debe generar su usuario único provincial OneLogin desde [esta página](https://egov5.neuquen.gov.ar/CAS_acceso/index?actual=https://cas.neuquen.gov.ar/cas/login?service=https%3a%2f%2flogin.neuquen.gov.ar%2f)