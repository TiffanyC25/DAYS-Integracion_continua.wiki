# Taller de Integración Continua

Integrantes: Nicolas Salazar, Victor Luna y Tiffany Cardona.

Propósito: configurar un pipeline de GitHub Actions que compile, pruebe y mida cobertura en cada push, y que impida integrar a main un cambio que rompa el build.

## El pipeline

El archivo .github/workflows/ci.yml corre en cada push, en cada Pull Request hacia main y a mano desde Actions. Tiene permisos solo de lectura sobre el código.

Corre en una máquina Ubuntu nueva en cada ejecución. Descarga el código, instala Java 17 con caché de dependencias de Maven y ejecuta mvn verify, que compila, corre las pruebas, genera el reporte de JaCoCo y verifica que la cobertura de líneas sea de al menos 80 %. Si cualquiera de esas cosas falla, el pipeline queda en rojo.

Al final escribe el porcentaje de cobertura en el resumen de la ejecución y publica los reportes como artefacto, incluso cuando el build falla, para poder ver la causa.

## Evidencias

Historial completo de ejecuciones:

<img width="1279" height="641" alt="actions-lista" src="https://github.com/user-attachments/assets/ef9a9a28-f847-4a79-9da0-019ce934534c" />


Rojo por compilación: la prueba de notaNecesariaTercerCorte se subió antes que el método. Fase Red de TDD.

<img width="1535" height="809" alt="rojo-compilacion" src="https://github.com/user-attachments/assets/f4fdf4a2-5dcb-4add-9c4e-95bf82f3232d" />


Verde al subir la implementación. Fase Green.

Rojo por cobertura: se agregó concepto() sin pruebas. Todas las pruebas pasan, pero la cobertura queda por debajo del 80 % y JaCoCo rompe el build.

<img width="1523" height="709" alt="rojo-cobertura" src="https://github.com/user-attachments/assets/8e9ed238-8bc8-434c-805f-e23855289532" />


Verde de nuevo al agregar ConceptoTest, que cubre las cuatro ramas y sus fronteras exactas (4.5, 4.0, 3.0).

## Cobertura

<img width="1600" height="710" alt="cobertura-resumen" src="https://github.com/user-attachments/assets/55375d08-8993-40a7-851f-c171d1858074" />
<img width="1129" height="186" alt="cobertura-jacoco" src="https://github.com/user-attachments/assets/e6d1e1f5-4964-4abd-86fa-82c8859e8171" />


## Rama protegida

El ruleset proteger-main exige Pull Request y el check Build, pruebas y cobertura en verde. La rama rompe-prueba cambia a propósito un valor esperado en una prueba; su Pull Request queda bloqueado.

<img width="1384" height="904" alt="rojo-prueba" src="https://github.com/user-attachments/assets/79726763-b223-4897-a3ce-6fef740cde97" />

<img width="1350" height="781" alt="pr-bloqueado" src="https://github.com/user-attachments/assets/c9f4dc21-a5eb-49a0-b154-52bd47f221e4" />


## Reflexión

Rojo por compilación, por pruebas y por cobertura. El de compilación falla antes de ejecutar nada: el código ni siquiera se puede construir, como pasó con la prueba que llamaba a un método que no existía. El de pruebas compila y corre, pero el comportamiento no es el esperado. El de cobertura es el más raro: todo funciona y todas las pruebas pasan, pero hay código que ninguna prueba ejecuta. Los dos primeros dicen que algo está mal; el tercero dice que no sabemos si algo está bien.

Qué garantiza un 80 % de cobertura. Que el 80 % de las líneas se ejecutó al menos una vez durante las pruebas. No garantiza que se haya verificado nada: una prueba sin asserts que llame a todos los métodos sube la cobertura igual. Tampoco garantiza que se probaron las fronteras, que es donde suelen estar los errores; por eso ConceptoTest usa 4.5 y 4.0 exactos y no valores cómodos como 4.7.

Por qué el umbral va en el pom.xml y no en el YAML. Porque así mvn verify da el mismo resultado en el computador de cualquiera y en GitHub. Si estuviera en el YAML, alguien podría tener el build en verde en su máquina y descubrir el problema solo al hacer push. El pipeline no decide qué es calidad suficiente; solo ejecuta el mismo comando que cualquiera puede correr.

Qué le falta para la entrega 3 del proyecto. Correr también las pruebas de integración del Corte 2, que en nuestro proyecto ya existen (MultijugadorIT); construir la imagen Docker; agregar escaneos de seguridad de dependencias, de código y de secretos; publicar el badge de estado en el README; y en la rama protegida exigir además la aprobación de otro integrante antes de fusionar. Después vendría el despliegue continuo.