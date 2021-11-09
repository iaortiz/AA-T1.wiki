# TAREA 1
## Nombre: Israel Alejandro
## **¿Qué es un estilo arquitectónico?**
Un estilo arquitectónico define un conjunto de términos en los sistemas de software bajo un patrón de organización estructural. Más específicamente, un estilo arquitectónico define un vocabulario de componentes, tipos de conectores, y restricciones sobre cómo se combinan. 

## Estilo basado en servicios
SOA es un estilo arquitectónico para la construcción de aplicaciones de software en base a servicios disponibles. Entre sus principales características destacan:

* Su flexibilidad, que permite la reutilización.

* Su versatilidad, hace posible que los servicios puedan ser consumidos por los clientes en aplicaciones o procesos de negocio distintos.

* Sus posibilidades, que optimizan el trabajo con datos y su coordinación.

## Estilo orientada a servicios
El objetivo de la arquitectura orientada a servicios es separar la lógica de integración de negocio de la implementación, para que el desarrollador de integración pueda centrarse en ensamblar una aplicación integrada en lugar de hacerlo en los detalles de la implementación. Para lograrlo, se crean componentes de servicio que contienen la implementación de servicios individuales necesarios para los procesos de negocio. El resultado es una arquitectura de tres capas: lógica de integración de negocio, componentes de servicio e implementación

La principal ventaja que ofrece SOA es que su activo principal no son las aplicaciones o sistemas si no los Contratos, los cuales definen la forma en que se realizará la comunicación, establece el formato de entrada del servicio y de salida lo que ayuda a que cualquier cliente pueda interpretarlos sin ningún problema.

Otra de las ventajas que ofrece es que utiliza protocolos de comunicación Estándar como WebServices lo cual le permite comunicarse con cualquier aplicación sin importar en que lenguaje este desarrollada.

Cada servicio que se desarrolla en SOA se realiza bajo la premisa de que será reutilizado al máximo y que será de utilidad para otros sistemas por lo cual cada servicio deberá ser planeado con cuidado para que sea lo más simple posible y a si aumentar el grado de reutilización que tendrá.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/SOA_Elements.png/900px-SOA_Elements.png)

## Microservicios
Los microservicios son un enfoque de arquitectura nativa en cloud en el que una única aplicación está formada por muchos componentes o servicios más pequeños, desplegables de forma independiente y de acoplamiento ligero. Estos servicios normalmente tienen su propia pila de tecnología, que incluye la base de datos y el modelo de gestión de datos;
se comunican entre si a través de una combinación de API REST, transmisión de sucesos e intermediarios de mensajes, y se organizan por capacidad de negocio, donde la línea que separa los servicios a menudo se denomina un contexto limitado.
La diferencia entre los microservicios y la arquitectura monolítica es que los microservicios forman una única aplicación a partir de muchos servicios más pequeños y de acoplamiento ligero, a diferencia del enfoque monolítico de una aplicación grande y de acoplamiento completo.
Las diferencias entre los microservicios y SOA pueden ser un poco menos claras. Aunque se pueden establecer diferencias técnicas entre los microservicios y SOA, especialmente en torno al rol del bus de servicio empresarial (ESB), es más fácil considerar la diferencia de ámbito. SOA fue una iniciativa de toda la empresa para estandarizar la forma en la que todos los servicios web de una organización conversan y se integran entre sí, mientras que la arquitectura de microservicios es específica de la aplicación.

## Referencias
https://www.ibm.com/docs/es/bpm/8.5.7?topic=designer-service-oriented-architecture
https://blog.powerdata.es/el-valor-de-la-gestion-de-datos/bid/394442/qu-es-la-arquitectura-orientada-a-servicios-soa
https://www.oscarblancarteblog.com/2014/07/23/que-es-service-oriented-architecture-soa/
https://www.ibm.com/es-es/cloud/learn/microservices
