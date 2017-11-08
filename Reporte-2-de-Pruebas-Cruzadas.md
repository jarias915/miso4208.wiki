# **Reporte 2 de Pruebas Cruzadas**

Para este reporte de pruebas cruzadas trabajamos con las aplicaciones del grupo conformado por Juan Santiago Acevedo y Daniel Soto.

El repositorio del grupo está en:

https://gitlab.com/MISO-4208-JS-DS/testing

Las aplicaciones que ha venido trabajando este grupo son las siguientes:

Web (Limesurvey): https://github.com/LimeSurvey/LimeSurvey

Android (Hometap): https://github.com/js-acevedo10/HomeTap-User-Android

iOS (Hometap): https://github.com/d-soto11/HomeTap-User-iOS


## **Aplicaciones**

### **Web: Limesurvey**

### **Contexto de la aplicación:**
LimeSurvey es una aplicación web mediante la cual se pueden construir encuestas personalizadas para que sean contestadas por cualquier persona en general (publica) o por personas seleccionadas mediante su correo electrónico (privadas). Estas encuestas son construidas por un usuario administrador, el cual redacta las preguntas que requiere que sean contestadas y selecciona el tipo de respuesta que la persona encuestada puede utilizar para contestarla.

La aplicación está construida en PHP y utiliza una base de datos MySQL

**Requisitos mínimos del sistema:**
* Al menos 200 MB de espacio en disco
* MySQL 4.1.0 o posterior, o Microsoft SQL Server 2005 o posterior, o PostgreSQL 8.1 o posterior
* PHP 5.3 o posterior con los siguientes módulos/bibliotecas habilitados:
* Biblioteca mbstring (Multibyte String Functions) (véase también Preguntas frecuentes sobre instalación)
* Controlador de base de datos PDO para MySQL (pdo_mysql o pdo_mysqli) o Postgres (pdo_pgsql) o MSSQL (pdo_sqlsrv para Windows y pdo_dblib para Linux)

**Pasos de instalación:**
El procedimiento de instalación puede ser consultado en la siguiente página: [Instalación](https://manual.limesurvey.org/Installation_-_LimeSurvey_CE/es#General)
 
### **Recursos:**
**Recursos Humanos:**
* 12 Horas Hombre

**Recursos físicos:**
* 1 Computador hewlett packard 
* Procesador AMD FX-8800P Radeon R7, 12 Compute core 2.1GHz
* Memoria 12GB
* Sistema operativo de 64 bits 

**Recursos de software:**
* Windows 10 Home Edition
* Navegador Google Chrome Versión 61.0.3163.100 (Build oficial) (64 bits)
* XAMP 7.0.8
* PHP 7.0.8
* MYSQL 5.0.12
* LimeSurvey 3.0.0-RC obtenido de https://www.limesurvey.org/development-release 
* ScreenToGif
* NPM versión 5.0
* WebdriverIO
* Gherkin
* CucumberIO

### **Estrategia de pruebas**
Considerando que la cantidad de casos de uso que presenta la aplicación aparentemente no es muy grande, se plantea realizar Pruebas de nivel de sistema del tipo E2E para verificar el correcto funcionamiento de las opciones ofrecidas por la aplicación. Estas pruebas se realizarán en un ambiente local debido a que en el presupuesto de pruebas no se encuentra incluido el recurso para adquirir un hosting y dominio sobre el cual publicar la aplicación.

### **Incidencias Identificadas:**
**Incidencia 1:**
Cuando se ingresa a la opción de listar encuestas para ver las encuestas que se encuentran grabadas, ingresa a la página de listar http://localhost/limesurvey/limesurvey/index.php/admin/survey/sa/listsurveys pero inmediatamente redirecciona a la página http://localhost/limesurvey/limesurvey/index.php/admin/survey/sa/newsurvey para crear una nueva encuesta en lugar de permanecer en la página de listar encuestas 

![](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/LimeSurvey/redireccionamiento.gif)

***

**Incidencia 2:**
Cuando se hace click en el link del header para dirigirse al home de la página, alternadamente se dirige al home o a la página de crear encuestas. El comportamiento esperado es siempre dirigirse al home

![](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/LimeSurvey/header.gif)

***

**Incidencia 3:**
Estando en el dashboard de encuestas, al hacer click sobre el link de la “última encuesta vista” se dirige a la página de dicha encuesta, pero inmediatamente se redirecciona hacia la página de creación de encuestas.

![](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/LimeSurvey/ultima%20encuesta.gif)

***

**Incidencia 4:**
Cuando se diligencia la información de un grupo de preguntas y se pulsa el botón guardar grupo y agregar pregunta, no se redirecciona a la página de agregar preguntas, sino que en su lugar se crea un textbox con la dirección a la que debería ser redireccionado.

![](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/LimeSurvey/Crear%20grupo%20preguntas.gif)

***

**Incidencia 5:**
Cuando se intenta grabar una pregunta, no se presenta ningún mensaje de error, sin embargo, no se crea la pregunta. Si se pulsa el botón “save and new” Se crea un textbox en la parte de debajo de la página, con la dirección a la que se debería redireccionar en lugar de realizar el redireccionamiento

![](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/LimeSurvey/Crear%20pregunta.gif)

***

Las incidencias identificadas son stopper para el proceso y no permiten continuar con la ejecución de pruebas ya que la información que está siendo ingresada en las distintas opciones de la página no son almacenadas en la base de datos, es decir, los botones de guardar no realizan ninguna acción y el constante redireccionamiento hacia la página de crear encuesta impiden la automatización ya que al dirigirse a un link y buscar los elementos necesarios para la ejecución del escenario, estos desaparecen redireccionándose hacia la página de creación de encuestas como se evidencia en las incidencias reportadas previamente.

***

### **Android: Hometap**

Esta es una aplicacion Android que presta un servicio bajo demanda que facilita la reserva de profesionales de la limpieza.

El link de esta app no funciona por lo que solamente fue posible hacer pruebas de Monkey y de Firebase. El apk fue solicitado directamente al grupo para poder hacer las pruebas.

**Estrategia de pruebas:** Se realizaron pruebas de sistema utilizando Monkey con categorias de eventos y ejecucion en la nube mediante Firebase.

**Recursos de Hardware:**
* 1 Computador lenovo.
* Procesador Intel Core i5.
* Memoria 8 GB.
* Sistema operativo de 64 bits.

**Recursos de software:**
* Windows 10 Pro.
* Android Studio.

**Reporte de Ejecucion de Monkey**

El APK fue instalado exitosamente:

![APK](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/APKInstallSuccess.jpg)

Ejecucion del Monkey:

![Monkey](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/MonkeyTest.gif)

Para estas pruebas se ejecutaron los siguientes comandos de Monkey, duracion en total de alrededor de 10 horas para la ejecucion de todos ellos:

adb shell monkey -p com.tresastronautas.android.hometap.user -v 1000 > HometapLog(1).txt

adb shell monkey -p com.tresastronautas.android.hometap.user -v 10000 > HometapLog(2).txt

adb shell monkey -p com.tresastronautas.android.hometap.user -v 100000 > HometapLog(3).txt

adb shell monkey -p com.tresastronautas.android.hometap.user -v -s 1509895797313 100000 > HometapLog(4).txt

adb shell monkey -p com.tresastronautas.android.hometap.user -v -s 1509895797313 1000000 > HometapLog(5).txt

adb shell monkey --pct-touch 80 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 20 -p com.tresastronautas.android.hometap.user -c android.intent.category.DEFAULT -c android.intent.category.BROWSABLE -c android.intent.category.LAUNCHER -vvv 2000000 > HometapLog(6).txt

adb shell monkey -s 1510021896325 --pct-touch 80 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 20 -p com.tresastronautas.android.hometap.user -c android.intent.category.DEFAULT -c android.intent.category.BROWSABLE -c android.intent.category.LAUNCHER -vvv 5000000 > HometapLog(7).txt

adb shell monkey --pct-touch 20 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 --pct-appswitch 60 --pct-anyevent 20 -p com.tresastronautas.android.hometap.user -c android.intent.category.DEFAULT -c android.intent.category.BROWSABLE -c android.intent.category.LAUNCHER -vvv 5000000 > HometapLog(8).txt

Resultados de ejecucion de los Monkeys:

1: Ejecucion OK.

2: Ejecucion OK.

3: Hubo crash en el sistema con la semilla 1509895797313.

4: Se usa la semilla generada anteriormente 1509895797313 pero no se genero error alguno.

5: Se usa la semilla generada anteriormente 1509895797313 pero con 1 millon de eventos a ejecutar por el monkey. Se genero error.

6: Genero error con la semilla 1510021896325.

7: Genero error con la semilla 1510021896325.

8: Genero error con la semilla 1510180398972.

Los logs de los Monkeys se encuentran en los siguientes enlaces:

[Monkey 1 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(1).txt)

[Monkey 2 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(2).txt)

[Monkey 3 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(3).txt)

[Monkey 4 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(4).txt)

[Monkey 5 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(5).txt)

[Monkey 6 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(6).txt)

[Monkey 7 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(7).txt)

[Monkey 8 Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/HometapLog(8).txt)

Errores encontrados y logs de los errores:

![Error](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/MonkeyExecution4.jpg)

![Error](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/MonkeyExecution5.jpg)

[Traza de Ejecucion del Monkey 3](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/Traza3.txt)

[Traza de ejecucion del Monkey 5](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/Traza5.txt)

[Traza de ejecucion del Monkey 6](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/Traza6.txt)

[Traza de ejecucion del Monkey 7](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/Traza7.txt)

[Traza de ejecucion del Monkey 8](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Monkey/Traza8.txt)

**Reporte de Ejecucion de Firebase**

**_Nota: Para poder ver las imagenes a continuacion por favor hacer clic derecho sobre la imagen y despues hacer clic en la opcion de View Image o Ver Imagen._**

Se hicieron pruebas con Firebase durante 3 dias utilizando toda la cuota disponible para cada dia:

![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseExecution.jpg)

La ejecucion del primer dia no genero errores:

![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseExecution(1).jpg)

La ejecucion del segundo dia genero errores en los dispositivos siguientes:

* MDPI Phone
* Pixel
* HTC
* Nexus 5
* Nexus 7

![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseExecution(2).jpg)

La ejecucion del tercer dia genero errores en los dispositivos siguientes:

* Galaxy tab 3
* Nexus 6P
* Nexus 5X

![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseExecution(3).jpg)

Para las ejecuciones Firebase genera el mapa de actividad de la ejecucion a realizar sobre la UI:

![activity](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionActivityMap.jpg)

![activity](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionActivityMap.jpg)

En el tab de Logs se pueden consultar los logs de errores generados por Firebase:

![logs](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionLogs.jpg)

![logs](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionLogs.jpg)

En el tab de performance se pueden consultar los datos de procesador y de memoria:

![perf](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionPerformance.jpg)

En el tab de screenshots se pueden consultar las capturas de pantalla hechas por firebase durante la ejecucion de las pruebas:

![screen](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionScreenShots.jpg)

En la ejecucion de Firebase se encontraron varios errores en la aplicacion:

Process: com.tresastronautas.android.hometap.user

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues1.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues1-1.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues2.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues3.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues3-1.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues4.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues5.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues6.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues6-1.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues7.jpg)

![issue](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionTestIssues7-1.jpg)

Firebase genera trazas Bugreport y Logcat, a continuacion se encuentran los links de algunas de las trazas generadas durante la ejecucion:

[Traza bugreport](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionweb-build_2017-11-05T14_27_54.274Z_dyxu_Nexus5-19-en_US-portrait_bugreport.txt)

[Traza logcat](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebaseFailedExecutionweb-build_2017-11-05T14_27_54.274Z_dyxu_Nexus5-19-en_US-portrait_logcat)

[Traza logcat](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionweb-build_2017-11-04T23_38_43.062Z_1wf8_herolte-24-en_US-portrait_logcat)

[Traza logcat con solo errores de la app Hometap](https://github.com/jarias915/miso4208/blob/master/Reporte%202%20Pruebas%20Cruzadas/Hometap/Firebase/FirebasePassedExecutionweb-build_2017-11-04T23_38_43_AnalysisLogcat.txt)

### **iOS: Hometap**

Estas pruebas no se pudieron realizar ya que no contamos con equipo MAC.



