
# Pasos para realizar un deploy desde un release específico

## Step by Step ##

1. **Revisión**: Realizar la revisión del release de API y APP que queremos deployar.
Para ello, debería navegar a [API](https://github.com/andes/api/releases) y [APP](https://github.com/andes/app/releases) 
2. **Selección**: Seleccionar la versión que desea deployar. (Ej: 5.0.9)
3. **Deploy**: En el servidor realizar los siguientes pasos, tanto en app como en api. Ej:
   * 3.1 git fetch 
   * 3.2 git checkout v5.9.0
   * 3.3 npm i y npm start (en api)
   * 3.4 npm i y npm run buid (en app)
4. **Verificación**: Realizar todas las verificaciones de funcionamiento. 
   * 4.1 Verificar que la app no tenga errores ni faltantes de dependencias (es decir que levante correctamente).
   * 4.2 Verificar config.private.template.ts vs config.private (archivo no versionado local).
   * 4.3 Verificar que la api quede levantada y no produzca caidas en PM 2 (revisar el monitore)
   * 4.4 Verificar que las base de datos estén operativas.