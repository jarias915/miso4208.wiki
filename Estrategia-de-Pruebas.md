# **Estrategia de Pruebas**


## **Roles**

El equipo de pruebas esta conformado por los integrantes del grupo: David y Juan Carlos.


## **Presupuesto**

El presupuesto lo medimos por las horas que cada uno de los integrantes le va a dedicar a la ejecucion de las pruebas.


## **Tiempo de Tester y de Ejecucion**

Cada uno dedicara alrededor de 4 horas de tiempo para cada sprint de pruebas.


## **Entregables**

Para cada sprint de pruebas se generara el reporte correspondiente en la Wiki y en esta misma se incluiran los scripts necesarios que se usaron en las respectivas pruebas.


## **Herramientas de automatización de pruebas**

Para cada sprint de pruebas vamos a analizar las herramientas que hemos visto en los talleres y evaluaremos la posibilidad de aplicarlas al conjunto de pruebas o determinaremos si es necesario optar por pruebas manuales.


## **Medidas y métricas de pruebas**

* Métricas relacionadas con los defectos.
* Efectividad de la prueba.
* Métricas en el proceso.


## **Administración de la configuración**

La administración de la configuración de las pruebas se llevara a cabo usando Github.



# **Plan de pruebas**


## **Sprint 1**


### **Objetivo**

En esta fase se comienza el proceso de conocimiento de las aplicaciones y de manera general el funcionamiento de las mismas para poder entender el contexto bajo el cual se deben de hacer las pruebas. Se tiene planeado revisar las herramientas vistas en clase y ver la posibilidad de que puedan ser usadas en las pruebas. Se van a realizar pruebas funcionales rápidas de ﬂujos completos.


### **Tipos de Pruebas**

_**Aplicacion Web: Prestashop**_

**Pruebas Unitarias**

* Ejecucion de pruebas unitarias
* Analisis de codigo estatico

**Pruebas de Sistema**

* Manuales

_**Aplicacion Android: Runner Up**_

**Pruebas Unitarias**

* Reporte de Analisis de codigo estatico.

**Pruebas de Sistema**

* Android Monkey.

_**Aplicacion Android: MyExpenses**_

**Pruebas Unitarias**

* Reporte de Analisis de codigo estatico.

**Pruebas de Sistema**

* Android Monkey.


# **Terminologia**


**Pruebas de unidad**
* Las partes de forma aislada.
* Cuando: Antes de hacer commit al repositorio; al hacer commit al repositorio (con motor de Integración Continua); al ﬁnalizar el día  (pruebas de regresión diarias).


**Pruebas de integracion**
* Combinación de componentes, varios componentes funcionando.
* Cuando: Al hacer commit al repositorio (con motor de Integración Continua); al ﬁnalizar el día  (pruebas de regresión diarias).


**Pruebas de sistema**
* El sistema (hardware + software), funcionalidades del sistema como un todo.
* Cuando: Modelo clásico (al tener un producto terminado); modelo ágil (al ﬁnalizar el día).


**Pruebas de aceptacion**
* El sistema en condiciones de uso del cliente, funcionalidades del sistema como un todo, en ambiente real del usuario.
* Cuando: Luego de pruebas de sistemas.


UNIDAD
Manual o automática
Caja negra o blanca
Funcional, Aserción, Timeout, Excepción 



SISTEMA
Funcional, No funcional
Caja negra, Blanca, Gris
Manual, Automática 



ACEPTACIÓN
Interna (Alfa), Externa (Beta, Usuarios)
Caja negra, Blanca, Gris
Manual, Automática


*********************************************
Infraestructura de pruebas
(hardware, software, recurso
humano) 

Ambiente de pruebas: servidores de
pruebas, granjas de dispositivos 
Software
de
soporte:
frameworks,

librerías,
simuladores,
emuladores
 
Software
de
gestión:

motores
de

integración
continua,
gestores
de

incidencias,
repositorios
de
casos
de

prueba
*********************************************

