# Proyecto

Nos ha sido encargado, por parte de la DGT, el desarrollo de un sistema de control y gestión de las multas por exceso de velocidad que sean detectadas por los radares situados en las carreteras. Estos radares enviarán los datos pertinentes para que se pueda proceder, en primer lugar, a la apertura del correspondiente expediente, y, posteriormente a generar la correspondiente sanción al conductor así como reflejar el pago de la sanción cuando proceda. Además, el sistema debe permitir el cambio de propietario de un vehículo. 


## Procesos Específicos del Software a desarrollar


Dentro del proceso de implementación del software para llevar a cabo nuestro proyecto, distinguiremos las siguientes acciones, que marcarán la distribución temporal y por roles de los recursos materiales y humanos destinados al proyecto:


Proceso de Planificación del Proyecto: definimos un plan de proyecto que se considere factible o realizable.


Proceso de Captura de Requisitos: proceso de identificación de necesidades que puedan pasar a convertirse en requisitos de nuestro proyecto. A realizar mediante interacción con el cliente (reuniones, mails…)


Proceso de Análisis de Requisitos: a partir de las necesidades detectadas, determinar qué requisitos debe satisfacer el sistema a implementar


Proceso de Diseño del Software: una vez contamos con los requisitos, pasamos a diseñar la estructuración detallada de nuestro sistema para cumplir con dichos requisitos.


Proceso de Implementación de Software: la codificación necesaria para cumplir con la especificación de requisitos de acuerdo al diseño establecido.


Proceso de Integración de Software: integración consistente de todos los componentes para generar una herramienta que satisfaga las necesidades del cliente.

## Arquitectura base de nuestro sistema

Será una aplicación de tipo monolítica considerada como un solo sistema, de tal modo que se simplifique el diseño manteniendo la funcionalidad, con el consiguiente ahorro de costes. Se implementará en JAVA.

## Personas, roles y salarios/hora


Tal y como quedó acordado en la reunión nº 002 de SpartSoft, el personal con el que vamos a afrontar el proyecto es el siguiente:


- P1: Marcos Escalona Arroyo, Diseño (30 € / h) y Testing (20 € / h)
- P2: Jesús Manuel González Sanjosé, Análisis (35 € / h) e Implementación (25 € / h)
- P3: Josué Gutiérrez Durán, Análisis (35 € / h) e Implementación (25 € / h)
- P4: Carlos López Nieto, Requisitos (40 € / h) y Testing (20 € / h)


## Planificación


Se opta por un calendario en el que se trabaja a jornada completa de lunes a viernes, respetando los descansos de fin de semana y festivos.


Elaboramos una planificación en la que el nivel mínimo de fragmentación interna es la mitad de un día.


Consideramos que existe una relación 1:1 entre requisitos funcionales y casos de uso, es decir, que cada requisito funcional se traducirá en un solo caso de uso y que también hay una relación 1:1 entre casos de uso y componentes. Un caso de uso quedará plasmado en un componente. Por tanto, y realizando una planificación iterativa e incremental siguiendo el Proceso Unificado de Desarrollo, existirán tantas iteraciones como casos de uso, además de la iteración 0 y la iteración N.


Asumimos, además, que la tasa de rendimiento será del 100% mientras que la de error estará situada en el 0%, es decir, que, a priori, no existirán desviaciones a la planificación que se establezca.


Existirá una iteración 0 o de arranque del proyecto con un esfuerzo estimado de 128 horas, que será asumida por los 4 miembros del equipo de trabajo durante 4 días a jornada completa, hasta sumar esas 128 horas de trabajo. Su coste será de 1000 €. Además, al finalizar, existe, una iteración N, de cierre del proyecto, de 160 horas de trabajo a asumir también por todos los miembros del equipo.


Para poder completar la planificación, analizamos los requisitos solicitados por la DGT, estableciendo los siguientes 4 requisitos funcionales:




RF1
Apertura de expediente en base a una fotografía que supera el límite
RF2
Sanción del conductor de un expediente en base a la identificación del conductor
RF3
Pago de sanción y detracción de puntos para una determinada sanción
RF4
Cambio de propietario de un vehículo

Una vez tenemos los requisitos funcionales de nuestro sistema, esbozamos un primer diagrama de casos de uso:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/casosUsoTotal.png)

Y decidimos que el orden de implementación será el mismo que en el que aparecen dados, pues lo consideramos el más lógico, capturando la foto del radar en primer lugar, identificando el conductor, dando la sanción por pagada y los puntos por detraídos. Estos tres primeros requisitos creemos que deben ir en este orden. En cuanto al cuarto requisito, decidimos arbitrariamente que vaya en último lugar.

Cada uno de estos requisitos funcionales, en nuestro proyecto, dará lugar a una iteración que dará como resultado cada uno de los componentes y que supondrá un esfuerzo de 64 horas de trabajo, repartidas entre los miembros del equipo según sus roles específicos, estableciendo una división del tiempo en fracciones de medio día en las que cada uno de los miembros estará dedicado a una y solo una tarea. El esfuerzo estará repartido del siguiente modo:


- Captura de Requisitos: 8 horas
- Análisis de Requisitos: 8 horas
- Diseño del sistema: 8 horas
- Implementación: 40 horas




La fecha de arranque del proyecto es el 24 de octubre, mientras que el cierre esperado es para el 24 de noviembre al concluir la primera parte de la jornada laboral.


Desglosada por hitos y tareas específicas dentro de cada uno de los hitos, la planificación del proyecto quedaría del siguiente modo:


![AQUÍ LA PLANIFICACIÓN TEMPORAL](https://sites.google.com/site/spartsoftisoft/20161101_imagen1.png)


En cuanto al presupuesto destinado al proyecto, teniendo en cuenta los precios por hora establecidos para cada uno de los roles y el coste de las iteraciones 0 y N, será el siguiente:


![AQUÍ EL PRESUPUESTO](https://sites.google.com/site/spartsoftisoft/20161101_imagen2.png)

## Diagrama de fases del proyecto

Nuestro proyecto, en su elaboración, seguirá el siguiente esquema:

![AQUÍ EL DIAGRAMA IECT](https://sites.google.com/site/spartsoftisoft/20161101_imagen3.png)

Como puede verse, no se considerará funcional hasta finalizada la iteración 4 y no se considerará una versión "release" hasta el final de la iteración N.

Se irá agregando, en esta misma Wiki, información detallada de cada una de las iteraciones y de cualquier aspecto relacionado con el proyecto