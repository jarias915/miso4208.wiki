## Estrategia de Pruebas


**Roles**

El equipo de pruebas esta conformado por los integrantes del grupo: David y Juan Carlos.


**Presupuesto**

El presupuesto lo medimos por las horas que cada uno de los integrantes le va a dedicar a la ejecucion de las pruebas.


**Tiempo de Tester**

Cada uno dedicara alrededor de 4 horas de tiempo para cada sprint de pruebas.


**Tiempo ejecución**

Cada uno dedicara alrededor de 4 horas de tiempo para cada sprint de pruebas.


**Entregables**

Para cada sprint de pruebas se generara el reporte correspondiente en la Wiki y en esta misma se incluiran los scripts necesarios que se usaron en las respectivas pruebas.


**Herramientas de automatización de pruebas**

Para cada sprint de pruebas vamos a analizar las herramientas que hemos visto en los talleres y evaluaremos la posibilidad de aplicarlas al conjunto de pruebas o determinaremos si es necesario optar por pruebas manuales.


**Medidas y métricas de pruebas**

Actualmente las métricas para aplicaciones web giran en torno al desempeño de la página, la compatibilidad con aplicaciones web progresivas y accesibilidad.


**Administración de la configuración**

La administración de la configuración de las pruebas se llevara a cabo usando Github.


Plan de pruebas
Sprint 1
Objetivo del sprint
•	Contextualizar al equipo de pruebas acerca de las características de las aplicaciones a probar
•	Usar las herramientas vistas en clase para entender las capacidades de la aplicación en relación con desempeño, PWA y accesibilidad.
Test Backlog
https://trello.com/b/9mror9sE/backlog

Tipos de Pruebas
App1: Prestashop(Web)
Unitarias
•	Ejecucion de pruebas unitarias     2
•	Reporte de Analisis de codigo estatico    3
Sistema
•	Manuales - (Exploratoria Smoke)???  1
•	Monkey - Reaper (UI)    4   Gremlins
•	Intentar Un script selenium
App2: Runner UP (Android)
Unitarias
•	Reporte de Analisis de codigo estatico (Codacy)    6
Sistemas
•	Android Monkey   5
App3: MyExpenses (Android)
Unitarias
•	Reporte de Analisis de codigo estatico (Codacy)    6
Sistemas
•	Android Monkey    5





Presupuesto de pruebas


Tiempo disponible para pruebas



Objetivos
Pruebas funcionales rápidas de ﬂujos completos


Niveles y tipos de pruebas:

que
cuando
como
quien

unidad: Las partes de forma aislada
CUÁNDO: Antes de hacer commit al repositorio; al hacer
commit al repositorio (con motor de Integración Continua);
al ﬁnalizar el día  (pruebas de regresión diarias)


integracion: Combinación de componentes (sistema de distribución) Varios componentes funcionando
CUÁNDO: al hacer commit al repositorio (con motor de 
Integración Continua); al ﬁnalizar el día  (pruebas de
regresión diarias)


sistema: El carro (hardware + software) Funcionalidades del sistema como un todo
CUÁNDO: modelo clásico (al tener un producto
terminado); modelo ágil (al ﬁnalizar el día)


aceptacion:El carro en condiciones de uso del cliente (viaje Bogotá a Melgar) Funcionalidades del sistema como un todo, en
ambiente real del usuario
CUÁNDO: Luego de pruebas de sistemas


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

Calendario e integración con
desarrollo



SYSTEM TESTING                                    END-2-END TESTING
Pruebas contra el sistema completo            Pruebas contra el sistema completo
Pruebas de funcionalidades                     Pruebas de ﬂujos (ej., login > ……>logout)
Manuales o automáticas                            Manuales o automáticas







