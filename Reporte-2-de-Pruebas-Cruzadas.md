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

PENDIENTE DAVID.

### **Android: Hometap**

El link de esta app no funciona por lo que solamente fue posible hacer pruebas de Monkey y de Firebase. El apk fue solicitado directamente al grupo para poder hacer las pruebas.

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



