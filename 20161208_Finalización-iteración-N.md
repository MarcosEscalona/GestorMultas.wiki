A fecha de hoy, 08 de diciembre de 2016, se efectúa commit del código del proyecto, una vez finalizada la iteración N o de integración. Dicho código está disponible en este repositorio GitHub en el branch "1.0.0-RELEASE".

Destacar que ha sido necesario realizar los siguientes ajustes para llevar a cabo la mencionada integración:

- Migración de las clases Conductor, Expdiente y Sanción del módulo correspondiente a al iteración 2 al módulo correspondiente a la iteración 1 para evitar errores de dependencias cruzadas en el empaquetado MAVEN (es decir, que A dependa de B y, a su vez, B dependa de A)

- Como consecuencia, corrección de los "imports" afectados en el código.

Saludos,

SpartSoft