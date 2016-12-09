#Plan de gestión de configuración#

##1.Introduccion##

###Objetivo###

Usamos el estándar IEEE 828, que nos asentará las bases que nos permitan proteger la integridad del producto durante todo su ciclo de vida. El propósito, por tanto, consiste en la identificación de las características tanto funcionales como físicas de cada uno de los componentes, controlando los cambios de tal forma que estos queden registrados, así como su impacto en la implementación global del proyecto.
	
###Alcance###

Usaremos el alcance para definir de forma clara y univoca el objetivo que se persigue con el proyecto y cuya consecución marcará la finalización con éxito de este. Para ello: 

1. Identificamos las diferentes iteraciones que llevaremos a cabo en cada una de las fases del ciclo de vida.
2. Se llevarán a cabo la documentación correspondiente de cada una de las iteraciones con la realización de cada una de ellas.
3. Al concluir cada iteración esta será presentada al cliente, que dará una valoración y determinara si es necesario realizar algún cambio.
4. Finalmente, y con la aprobación del cliente, se realizarán las pruebas pertinentes para verificar el correcto funcionamiento de cada iteración.
	
##2.Administracion##

###Organización###

Haremos uso del PUD (Proceso Unificado de Desarrollo) el cual nos indica las distintas fases por las que pasaran cada una de las iteraciones de nuestro proyecto:
1. Inicio: Nos proporciona los objetivos del ciclo de vida.
2. Elaboración: La arquitectura del sistema.
3. Construcción: Capacidad Operacional Inicial.
4. Transición: Nos proporciona la versión beta del producto, además en esta fase se realiza la entrega del producto.

###Responsabilidades###

Las responsabilidades han sido distribuidas de la siguiente manera para cada uno de los miembros de la empresa:

1. Marcos Escalona Arroyo => Responsable del PGC
2. Jesús Manuel González Sanjosé => Elaboración del PGC 
3. Josué Gutiérrez Duran => Supervisión del PGC
4. Carlos López Nieto => Mantenimiento del PGC

##3. Identificacion de la configuración##

###Elementos de la configuración:###

1. Ejecutables
2. Código Fuente
3. Modelos de datos
4. Modelos de procesos
5. Especificaciones de requisitos
6. Pruebas

##4.Identificacion de las versiones##

Para el caso concreto de la identificación de versiones, utilizaremos la técnica de “Semanting Versioning”, aplicando un único identificador de versión a cada componente en cada momento determinado (desarrollo, liberación de versión beta, reléase…), siguiendo el patrón establecido por SEMVER (MAJOR.MINOR.PATCH). Cada cambio en cualquiera de los componentes será adecuadamente subido a un repositorio del proyecto situado en la “nube” (GitHub, Bitbucket…) y
adecuadamente documentados los cambios acaecidos.

##5.Politicas Aplicables##

• Política de documentación: Para la documentación de nuestro sistema seguimos el estándar de ISO 12207

• Política de Protección de Datos: Tenemos en cuenta la LOPD a la hora del tratamiento de los datos de cada uno de los vehículos, conductores, propietarios…

• Política de Almacenamiento Software: Para el almacenamiento del software usaremos el servidor que tenemos en las instalaciones de nuestra empresa.
