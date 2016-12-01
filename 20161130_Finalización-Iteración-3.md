# Iteración 2: Asignación de Sanción a Conductor

Hoy, 21 de noviembre de 2016, se ha procedido a subir al sitio del proyecto en GitHub el código correspondiente a la segunda iteración del proyecto "GestorMultas" encargado por la DGT. En esta entrada de la Wiki puedes encontrar toda la documentación relativa a dicha iteración.

## Captura de Requisitos

En esta segunda iteración se va a satisfacer el RF2, consistente en la asignación de una determinada sanción a un determinado conductor

Según la descripción del cliente, como parte de este requisito será necesario:

- Que existan sanciones
- Que existan conductores


## Análisis de Requisitos

Una vez realizado el análisis de los requisitos capturados, producimos el siguiente diagrama de Casos de Uso

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/Iteracion2_casosdeuso.jpg)

## Diseño

Nuestro diseño queda plasmado en el siguiente Diagrama de Clases, diagrama incremental pues incluye también aquellos artefactos creados en la iteración 1, necesarios para el desarrollo de nuestro proyecto:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/iteracion2_clases.jpg)

## Implementación

Para desarrollar la implementación de la iteración, actuamos de la siguiente manera en nuestro modelo multicapa:

- En la capa de Presentación, añadimos nueva clase (Presentacion_CrearSancion) y renombramos AppDGT a Presentacion_VerActividad por coherencia del código.
- En la capa de Dominio, añadimos las clases Conductor, Dominio_CreacionDeSancion, Expediente y Sancion
- En Persistencia, actualizamos ConectorBBDD a la versión 1.1.0

## Testing

No se va a efectuar testing en este punto del proyecto por no estar aún cualificados para ello.

# Conclusión

Se ha efectuado el cierre de la iteración 2 fuera de plazo, se ha producido el día 21 cuando estaba prevista para el día 14. Los factores que han motivado este retraso en la planificación han sido:

- Demora hasta poder conseguir una reunión con nuestro consultor especializado
- Sobrecarga de trabajo en la empresa (necesidad de atender a otros proyectos urgentes como "Examen de Inteligentes".
- Comunicación por parte de la DGT de aplazamiento de fecha exigida de cierre del proyecto, pasando del 25 de noviembre al 2 de diciembre