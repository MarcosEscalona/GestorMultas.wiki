# Iteración 2: Asignación de Sanción a Conductor

Hoy, 21 de noviembre de 2016, se ha procedido a subir al sitio del proyecto en GitHub el código correspondiente a la segunda iteración del proyecto "GestorMultas" encargado por la DGT. En esta entrada de la Wiki puedes encontrar toda la documentación relativa a dicha iteración.

## Captura de Requisitos

En esta primera iteración se va a satisfacer el RF1, consistente en posiblitar la apertura de expediente a partir de aquellas fotografías que sean susceptibles de incoar expediente sancionador.

Según la descripción del cliente, como parte de este requisito será necesario:

- Que existan vehiculos
- Que existan radares que envíen imágenes


## Análisis de Requisitos

Una vez realizado el análisis de los requisitos capturados, producimos el siguiente diagrama de Casos de Uso

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/casosusoI1.png)

## Diseño

Nuestro diseño queda plasmado en el siguiente Diagrama de Clases:

![](https://2ef5d229-a-62cb3a1a-s-sites.googlegroups.com/site/spartsoftisoft/estadosIT1.png)

## Implementación

Para llevar a cabo la implementación se toma la decisión de utilizar XAMPP como Sistema Gestor de Base de Datos (SGBD), dado que se trata de una plataforma de software libre y, por tanto, no nos hará incurrir en costes adicionales. Para ello, en nuestros equipos de desarrollo debemos instalar la propia aplicación XAMPP y activar el servidor MySQL, añadiendo a nuestro proyecto la bibloiteca correspondiente. La conexión con la BBDD se hará en la clase principal de la aplicación.

Se efectúa la implementación en plazo de acuerdo al calendario establecido.

## Testing

No se va a efectuar testing en este punto del proyecto por no estar aún cualificados para ello.

# Conclusión

Se ha efectuado el cierre de la iteración 1 en plazo.