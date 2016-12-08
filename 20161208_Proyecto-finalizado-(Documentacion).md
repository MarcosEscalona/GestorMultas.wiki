# Iteración N: Cierre del Proyecto

Se ha procedido, a fecha de hoy 08 de diciembre de 2016, a subir a GitHub el código correspondiente a la iteración N o final del proyecto "GestorMultas" encargado por la DGT. En el presente documento se dará cuenta de toda la documentación relativa a dicha implementación (quedando el testing pendiente por falta de conocimientos) y, en las próximas horas, se colgarán, en esta misma Wiki, los siguientes documentos:

- Manual de Usuario de la aplicación.
- Gestión de la Calidad del Producto Software.
- Plan de Gestión de la Configuración.
- Cuestionarios de Nivel de Madurez Organizacional.

Si se adjunta, en este punto, el fichero Visual Paradigm con los diagramas que aparecen a lo largo de este documento:
![FICHERO VISUAL PARADIGM](https://sites.google.com/site/spartsoftisoft/GestorMultas_Total.vpp)

## Captura de Requisitos

Según la captura de requisitos que se ha ido llevando a cabo, estos son los 4 requisitos que se han satisfecho, ordenados de prioridad más crítica (RF1) a menos crítica (RF4):

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/photo_2016-12-08_21-16-09.jpg)

## Análisis de Requisitos

Una vez realizado el análisis de los requisitos capturados, producimos el siguiente diagrama de Casos de Uso general para todo el sistema:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/photo_2016-12-08_21-16-11.jpg)

## Diseño

Nuestro diseño queda plasmado en el siguiente Diagrama de Clases:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/IteracionNCLASESRELACIONES.jpg)

En el que pueden apreciarse las dependencias entre cada uno de los componentes.

## Implementación

Al tratarse de un proyecto realizado siguiendo el PUD, de tipo iterativo e incremental, en cada una de las iteraciones se ha ido satisfaciendo uno de los casos de uso, pues se ha establecido la relación de 1 requisito a 1 caso de uso y de 1 caso de uso a 1 iteración. Se ha utilizado MAVEN en Eclipse para llevar a cabo un proyecto multimódulo, y, además, se ha ido controlando con la notación SEMVER las distintas versiones que se iban produciendo de cada uno de los artefactos, subiendo las modificaciones a GitHub en forma de commits al final de cada iteración. En la siguiente tabla pueden verse las diferentes versiones que existen o han ido existiendo de cada clase JAVA:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/VersionesSW-1_mod.jpg)

## Testing

No se va a efectuar testing en este punto del proyecto por no estar aún cualificados para ello.

# Conclusión

Debido a la sobrecarga de trabajo que se viene soportando en la empresa, se ha realizado el commit del software en su conjunto el 8 de diciembre y se espera que se cierre definitivamente el proyecto mañana 9 de diciembre, fecha tope marcada por la DGT. La desviación respecto a la última planificación, que ya se viene sufriendo en las anteriores iteraciones, es debida a la muy elevada carga de trabajo que soporta la empresa en estos momentos.