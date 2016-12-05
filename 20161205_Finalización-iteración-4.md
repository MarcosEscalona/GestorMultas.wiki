# Iteración 4: Cambio de Propietario de Vehículo

Hoy, 05 de diciembre de 2016, se ha procedido a subir al sitio del proyecto en GitHub el código correspondiente a la cuarta iteración del proyecto "GestorMultas" encargado por la DGT. En esta entrada de la Wiki puedes encontrar toda la documentación relativa a dicha iteración.

## Captura de Requisitos

En esta cuarta iteración se va a satisfacer el RF4, consistente en posibilitar el cambio de propietario de un vehículo

Según la descripción del cliente, como parte de este requisito será necesario:

- Que existan sanciones y se conozca su importe

## Análisis de Requisitos

Una vez realizado el análisis de los requisitos capturados, producimos el siguiente diagrama de Casos de Uso

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/iteracion3CASOSUSO.jpg)

## Diseño

Nuestro diseño queda plasmado en el siguiente Diagrama de Clases, diagrama incremental pues incluye también aquellos artefactos creados en la iteración 1 y la iteración 2, necesarios para el desarrollo de nuestro proyecto:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/iteracion3CLASES.jpg)

## Implementación

Para desarrollar la implementación de la iteración, actuamos de la siguiente manera en nuestro modelo multicapa incremental:

- Se adapta la clase ConectorBBDD según la especificación dada, llegando a una nueva versión 1.2.0
- En la capa de Dominio, añadimos la clase Dominio_PagodeSancion
- En Presentación, se agrega la nueva clase Presentacion_PagarSancion


## Testing

No se va a efectuar testing en este punto del proyecto por no estar aún cualificados para ello.

# Conclusión

Se ha efectuado el cierre de la iteración 3 fuera de plazo, se ha producido el día 30 cuando estaba prevista para el día 21. Los factores que han motivado este retraso en la planificación han sido:

- Sobrecarga de trabajo en la empresa (necesidad de atender a otros proyectos urgentes como "Examen de ISO").
- Comunicación por parte de la DGT de aplazamiento de fecha exigida de cierre del proyecto, pasando del 2 de diciembre al 9 de diciembre.