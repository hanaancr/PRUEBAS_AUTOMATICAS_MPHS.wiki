# Objetivos del proceso de pruebas
   * Conocer la aplicación de una manera mas completa realizando pruebas E2E.
   * Ejecutar pruebas monkey.

# Funcionalidades a probar
   * Pruebas aleatorias

# Tipos y niveles de pruebas.
Se desean ejecutar pruebas a nivel de sistema, nuestra idea es probar funcionalidades individuales, o combinadas con flujos completos de inicio a fin.

Por medio del emulador Android Studio se realizó la simulación de un dispositivo móvil Nexus API 26, en el cual se instaló la aplicación y se ejecuó la prueba.
![Monkey](https://github.com/hanaancr/PRUEBAS_AUTOMATICAS_MPHS/blob/master/K9-Monkey.gif)

Para este sprint hemos aprendido a utilizar el monkey de android para realizar un par de pruebas, aunque no se evidencian inconsistencias si es necesario ajustar mas las pruebas para que sean mas acertadas acorde a lo que se desea dentro de la aplicación. Para lo anterior hemos encontrado información acerca del -s (seed) el cual es el valor de origen para el generador de números pseudoaleatorios, lo que indica que si se vuelve a ejecutar el Monkey con el mismo valor inicial, generará la misma secuencia de eventos.