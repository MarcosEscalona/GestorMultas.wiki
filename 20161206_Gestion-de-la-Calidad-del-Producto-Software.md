# Gestión de la Calidad del Producto Software: Quality by Design

Hoy, 05 de diciembre de 2016, se ha procedido a subir al sitio del proyecto en GitHub el código correspondiente a la cuarta iteración del proyecto "GestorMultas" encargado por la DGT. En esta entrada de la Wiki puedes encontrar toda la documentación relativa a dicha iteración.

## Captura de Requisitos

En esta cuarta iteración se va a satisfacer el RF4, consistente en posibilitar el cambio de propietario de un vehículo

Según la descripción del cliente, como parte de este requisito será necesario:

- Que existan vehículos.

## Análisis de Requisitos

Una vez realizado el análisis de los requisitos capturados, producimos el siguiente diagrama de Casos de Uso

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/photo_2016-12-05_17-27-31.jpg)

## Diseño

Nuestro diseño queda plasmado en el siguiente Diagrama de Clases, diagrama incremental pues incluye también aquellos artefactos creados en las iteraciones 1, 2 y 3, necesarios para el desarrollo de nuestro proyecto:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/photo_2016-12-05_17-47-10.jpg)

## Implementación

Para desarrollar la implementación de la iteración, actuamos de la siguiente manera en nuestro modelo multicapa incremental:

- Actualizamos ConectorBBDD a la nueva versión 1.3.0
- Creamos clase Dominio_CambioPropietarioVeh en la capa de Dominio.
- Creamos clase Presentacion_CambioPropietario en la capa de Presentacion.

## Testing

No se va a efectuar testing en este punto del proyecto por no estar aún cualificados para ello.

# Conclusión

Debido a la sobrecarga de trabajo que se viene soportando en la empresa, se realiza el commit con fecha 5 de diciembre, en lugar de realizarse, tal y como estaba previsto, el 28 de noviembre.