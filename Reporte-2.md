# **Reporte 2**

***

## **Presentacion**

La presentacion de este reporte se puede encontrar en el siguiente link:

[Presentacion Reporte 2](https://github.com/jarias915/miso4208/blob/master/Reporte2/MISO4208-Reporte2.pdf)

***

## **Aplicaciones**

***

### **Web: PRESTASHOP 1.7**


Pendiente David.

***

### **App Android 1: MyExpenses**


Website: http://www.myexpenses.mobi


Source Code: https://github.com/mtotschnig/MyExpenses


APK: https://f-droid.org/packages/org.totschnig.myexpenses/


**Herramientas**


* Android Studio IDE para la ejecucion del Monkey y de Calabash.
* Calabash.
* Firebase test lab.


**Reporte de Ejecucion de Monkey**


Para la ejecucion del Monkey se utilizaron los siguientes comandos:


1- adb shell monkey -p org.totschnig.myexpenses -v 10000 --ignore-crashes > MyExpensesLog(1).txt


2- adb shell monkey -s 1508070564883 -p org.totschnig.myexpenses -v 10000 --ignore-crashes > MyExpensesLog(2).txt


3- adb shell monkey -p org.totschnig.myexpenses -v 100000 --ignore-crashes > MyExpensesLog(3).txt


4- adb shell monkey -p org.totschnig.myexpenses -v 5000000 > MyExpensesLog(4).txt


5- adb shell monkey --pct-touch 80 -p org.totschnig.myexpenses -vvv 5000 > MyExpensesLog(5).txt


6- adb shell monkey --pct-touch 80 --pct-motion 20 -p org.totschnig.myexpenses -vv 10000 > MyExpensesLog(6).txt


7- adb shell monkey --pct-trackball 50 --pct-nav 50 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(7).txt


8- adb shell monkey --pct-majornav 90 --pct-syskeys 10 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(8).txt


9- adb shell monkey --pct-appswitch 80 --pct-anyevent 20 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(9).txt


10- adb shell monkey --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(10).txt


11- adb shell monkey --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(11).txt


12- adb shell monkey --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.totschnig.myexpenses -vvv 10000 > MyExpensesLog(12).txt


13- adb shell monkey --pct-touch 80 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 20 -p org.totschnig.myexpenses -c android.intent.category.DEFAULT -c android.intent.category.BROWSABLE -c android.intent.category.LAUNCHER -vvv 100000 > MyExpensesLog(13).txt


Nota: Para el 13 las categorias se sacaron del AndroidManifest.xml


Nota: Para la ejecucion del monkey se tuvieron en cuenta las diferentes categorias de eventos.


-s <seed> 	                Seed value for pseudo-random number generator. If you re-run the Monkey with the same seed value, it will generate the same sequence of events.

--throttle <milliseconds> 	Inserts a fixed delay between events. You can use this option to slow down the Monkey. If not specified, there is no delay and the events are generated as rapidly as possible.

--pct-touch <percent> 	        Adjust percentage of touch events. (Touch events are a down-up event in a single place on the screen.)

--pct-motion <percent> 	        Adjust percentage of motion events. (Motion events consist of a down event somewhere on the screen, a series of pseudo-random movements, and an up event.)

--pct-trackball <percent> 	Adjust percentage of trackball events. (Trackball events consist of one or more random movements, sometimes followed by a click.)

--pct-nav <percent> 	        Adjust percentage of "basic" navigation events. (Navigation events consist of up/down/left/right, as input from a directional input device.)

--pct-majornav <percent> 	Adjust percentage of "major" navigation events. (These are navigation events that will typically cause actions within your UI, such as the center button in a 5-way pad, the back key, or the menu key.)

--pct-syskeys <percent> 	Adjust percentage of "system" key events. (These are keys that are generally reserved for use by the system, such as Home, Back, Start Call, End Call, or Volume controls.)

--pct-appswitch <percent> 	Adjust percentage of activity launches. At random intervals, the Monkey will issue a startActivity() call, as a way of maximizing coverage of all activities within your package.

--pct-anyevent <percent> 	Adjust percentage of other types of events. This is a catch-all for all other types of events such as keypresses, other less-used buttons on the device, and so forth.


**Analisis:**


1 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508070564883.


![Monkey 1](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpenses%20Stopped%20Monkey%20Log1%20Exception.jpg)


![Monkey 1](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpenses%20Stopped%20Monkey%20Log1.jpg)


[Monkey 1 - Excepcion Android Sutdio](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/Log%201.txt)


2 se ejecuto con la semilla generado en 1 y se volvio a generar la misma excepcion, con la semilla 1508070564883.


3 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508116336823, se genero la misma excepcion de 1 y 2.


4 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508047945124, se genero otra excepcion. Este monkey tomo alrededor de 3 horas en ejecucion.


![Monkey 4](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpenses%20Stopped%20Monkey%20Log4%20Exception.jpg)


5 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508222655315, se genero la misma excepcion de 1, 2 y 3.


6 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508016592801, se genero la misma excepcion de 1, 2, 3 y 5.


7 se ejecuto y no genero excepcion, termino normalmente.


8 se ejecuto y no genero excepcion, termino normalmente.


9 se ejecuto y no genero excepcion, termino normalmente.


10 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508181151962, se genero la misma excepcion de 1, 2, 3, 5 y 6.


11 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508097463847, se genero la misma excepcion de 1, 2, 3, 5, 6 y 10.


12 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508157494973, se genero la misma excepcion de 1, 2, 3, 5, 6, 10 y 11.


13 se ejecuto y genero una excepcion pero no era de la app, con la semilla 1508013835043, se genero la misma excepcion de 1, 2, 3, 5, 6, 10, 11 y 12.


Los Logs de los Monkeys ejecutados se encuentran en los siguientes links:


[MyExpenses Monkey Log 1](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(1).txt)


[MyExpenses Monkey Log 2](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(2).txt)


[MyExpenses Monkey Log 3](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(3).txt)


[MyExpenses Monkey Log 4](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(4).txt)


[MyExpenses Monkey Log 5](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(5).txt)


[MyExpenses Monkey Log 6](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(6).txt)


[MyExpenses Monkey Log 7](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(7).txt)


[MyExpenses Monkey Log 8](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(8).txt)


[MyExpenses Monkey Log 9](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(9).txt)


[MyExpenses Monkey Log 10](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(10).txt)


[MyExpenses Monkey Log 11](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(11).txt)


[MyExpenses Monkey Log 12](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(12).txt)


[MyExpenses Monkey Log 13](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Monkey/MyExpensesLog(13).txt)


**Reporte de Ejecucion de Calabash**


Para la ejecucion de Calabash se ejecutaron los siguientes features:


Abrir la app: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/features/01OpenApp.feature)


Entrar al menu y ver el balance inicial en ceros: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/features/02MenuKey.feature)


Ingresar una nueva cuenta y una nueva transaccion relacionada con esa cuenta: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/features/03NewAccountNewTransaction.feature)


La ejecucion fue exitosa:


![Calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/CalabashExecution.jpg)


Para poder identificar los elementos de la UI de la app se uso el Layout Inspector de Android:


![Calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/LayoutInspectorAccounts.jpg)


![Calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/LayoutInspectorNewAccount.jpg)


![Calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/LayoutInspectorNewTransaction.jpg)


![Calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Calabash/LayoutInspectorNewTransaction1.jpg)


**Reporte de Ejecucion de Firebase**


Para esta parte se ejecutaron pruebas en la nube con "Firebase Test Lab for Android Robo Test". Robo test analiza la estructura de la UI de la app y despues ejecuta acciones sobre la misma.


Se ejecutaron dos sets de pruebas, durante dos dias de acuerdo a la cuota que se podia usar en Firebase, las ejecuciones pasaron correctamente:


![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/FailedPassedTests.jpg)


![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/FailedPassedTests1.jpg)


**Primer Dia de Ejecucion**


Robo test asigna las siguientes categorias a las ocurrencias:


* D Debug
* E Error
* I Information
* W Warning


Para la ejecucion se crea el mapa de la app:


![mapa](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/Passed/First%20day%20of%20execution/MyExpenses%20Activity%20Map%20Passed.jpg)


En la secciones de Test Issues y Logs se pueden ver los errores generados en las pruebas:


![logs](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/Passed/First%20day%20of%20execution/MyExpenses%20Log%20Passed.jpg)


A medida de que se van ejecutando las pruebas se van tomando los screen shots de las respectivas pantallas de la UI de la app:


![screenshots](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/Passed/First%20day%20of%20execution/web-build_2017-10-13T16_36_18.747Z_uhk1_hero2lte-23-en_US-portrait_artifacts_3.png)


El siguiente log es el resultado de esta ejecucion, para poder buscar en estos logs lo relacionado con la app se puede buscar filtrando por el texto "myexpenses":


El log a continuacion contiene todos los errores reportados por Firebase de acuerdo a las 4 categorias mencionadas anteriormente. En el se encuentran ocurrencias de la app pero no relacionadas con errores, pero si con las categorias I, W y D.


[Reporte de Bugs y Categorias](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/Passed/First%20day%20of%20execution/web-build_2017-10-13T16_36_18.747Z_uhk1_hero2lte-23-en_US-portrait_logcat)


**Segundo Dia de Ejecucion**


De nuevo, la ejecucion pasa sin encontrar errores en la app:


![segundo dia](https://github.com/jarias915/miso4208/blob/master/Reporte2/MyExpenses/Firebase/Passed/Second%20day%20of%20execution/PassedTest.jpg)

***

### **App Android 2: RunnerUp**


Website: https://github.com/jonasoreland/runnerup/blob/HEAD/README.md


Source Code: https://github.com/jonasoreland/runnerup/


APK: https://f-droid.org/packages/org.runnerup/


**Herramientas**


* Android Studio IDE para la ejecucion del Monkey y de Calabash.
* Calabash.
* Firebase test lab.


**Reporte de Ejecucion de Monkey**


Para la ejecucion del Monkey se utilizaron los siguientes comandos:


1- adb shell monkey -p org.runnerup -v 1000 --ignore-crashes > RunnerUpLog(1).txt


2- adb shell monkey -s 1507989524086 -p org.runnerup -v 1000 --ignore-crashes > RunnerUpLog(2).txt


3- adb shell monkey -s 1507989524086 -p org.runnerup -v 10000 --ignore-crashes > RunnerUpLog(3).txt


4- adb shell monkey -p org.runnerup -v 10000 --ignore-crashes > RunnerUpLog(4).txt


5- adb shell monkey -p org.runnerup -v 10000 > RunnerUpLog(5).txt


6- adb shell monkey --pct-touch 80 -p org.runnerup -vvv 5000 > RunnerUpLog(6).txt


7- adb shell monkey --pct-touch 80 --pct-motion 20 -p org.runnerup -vv 10000 > RunnerUpLog(7).txt


8- adb shell monkey --pct-trackball 50 --pct-nav 50 -p org.runnerup -vvv 10000 > RunnerUpLog(8).txt


9- adb shell monkey --pct-majornav 90 --pct-syskeys 10 -p org.runnerup -vvv 10000 > RunnerUpLog(9).txt


10- adb shell monkey --pct-appswitch 80 --pct-anyevent 20 -p org.runnerup -vvv 10000 > RunnerUpLog(10).txt


11- adb shell monkey --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.runnerup -vvv 10000 > RunnerUpLog(11).txt


12- adb shell monkey -s 1508116578599 --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.runnerup -vvv 10000 > RunnerUpLog(12).txt


13- adb shell monkey -s 1508116578599 --pct-touch 60 --pct-majornav 20 --pct-syskeys 0 --pct-appswitch 20 --pct-anyevent 0 -p org.runnerup -vvv 10000 > RunnerUpLog(13).txt


14- adb shell monkey --pct-touch 80 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 20 -p org.runnerup -c android.intent.category.DEFAULT -c android.intent.category.BROWSABLE -c android.intent.category.LAUNCHER -vvv 100000 > RunnerUpLog(14).txt


Nota: Para el 14 las categorias se sacaron del AndroidManifest.xml


Nota: Para la ejecucion del monkey se tuvieron en cuenta las diferentes categorias de eventos.


-s <seed> 	                Seed value for pseudo-random number generator. If you re-run the Monkey with the same seed value, it will generate the same sequence of events.

--throttle <milliseconds> 	Inserts a fixed delay between events. You can use this option to slow down the Monkey. If not specified, there is no delay and the events are generated as rapidly as possible.

--pct-touch <percent> 	        Adjust percentage of touch events. (Touch events are a down-up event in a single place on the screen.)

--pct-motion <percent> 	        Adjust percentage of motion events. (Motion events consist of a down event somewhere on the screen, a series of pseudo-random movements, and an up event.)

--pct-trackball <percent> 	Adjust percentage of trackball events. (Trackball events consist of one or more random movements, sometimes followed by a click.)

--pct-nav <percent> 	        Adjust percentage of "basic" navigation events. (Navigation events consist of up/down/left/right, as input from a directional input device.)

--pct-majornav <percent> 	Adjust percentage of "major" navigation events. (These are navigation events that will typically cause actions within your UI, such as the center button in a 5-way pad, the back key, or the menu key.)

--pct-syskeys <percent> 	Adjust percentage of "system" key events. (These are keys that are generally reserved for use by the system, such as Home, Back, Start Call, End Call, or Volume controls.)

--pct-appswitch <percent> 	Adjust percentage of activity launches. At random intervals, the Monkey will issue a startActivity() call, as a way of maximizing coverage of all activities within your package.

--pct-anyevent <percent> 	Adjust percentage of other types of events. This is a catch-all for all other types of events such as keypresses, other less-used buttons on the device, and so forth.


**Analisis:**


Se ejecuto el 1 y la app dejo de funcionar, para la ejecucion de los monkeys 2 y 3 se uso la misma semilla del 1 y entonces se volvio a generar la misma excepcion.


![Monkey 1](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log1.jpg)


![Monkey Log 1 Exception](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log1%20Exception.jpg)


![Monkey 3](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log3.jpg)


![Monkey 3](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log3%20Exception.jpg)


[Monkey 1 Excepcion](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%201.txt)


4 se ejecuto y genero una excepcion pero no era de la app.


![Monkey 4](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log4.jpg)


[Monkey 4 Excepcion](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%204.txt)


5 se ejecuto y no genero excepcion, termino normalmente.


6 se ejecuto y no genero excepcion, termino normalmente.


7 se ejecuto y no genero excepcion, termino normalmente.


8 se ejecuto y no genero excepcion, termino normalmente.


9 se ejecuto y no genero excepcion, termino normalmente.


10 se ejecuto y no genero excepcion, termino normalmente.


11 se ejecuto y genero excepcion, la app dejo de funcionar. dejo la semilla 1508116578599 que se uso en 12 y en 13.


![Monkey 11](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log11.jpg)


![Monkey 11](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log11%20Exception.jpg)


[Monkey 11 Exception](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%2011.txt)


12 ** Monkey aborted due to error. se ejecuto con la semilla de 11 (1508116578599) que genero excepcion, pero ahora se genero un error mucho peor en la app e incluso en la maquina virtual de android, inclusive en 
este caso se nota que la app se desinstalo de la maquina virtual de Android y toco volver a instalar el apk.


[Monkey 12 Exception](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%2012.txt)


13 ** Monkey aborted due to error. se ejecuto con la semilla de 11 (1508116578599) que genero excepcion, pero ahora se genero un error mucho peor en la app e incluso en la maquina virtual de android, inclusive en 
este caso se nota que la app se desinstalo de la maquina virtual de Android y toco volver a instalar el apk.


[Monkey 13 Exception](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%2013.txt)


11 se volvio a ejecutar pero no se volvio a presentar el error, el monkey se ejecuto normalmente y termino bien sin ninguna excepcion. Se ejecuto con una secuencia nueva.


12 y 13 generan un error critico que hace que la VM de Android se reinicie, toco apagar la VM y encenderla de nuevo.


14 se ejecuto y genero excepcion, la app dejo de funcionar. dejo la semilla 1508046346616


![Monkey 14](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log14.jpg)


![Monkey 14](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUp%20Stopped%20Monkey%20Log14%20Exception.jpg)


[Monkey 14 Exception](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/Log%2014.txt)


Los Logs de los Monkeys ejecutados se encuentran en los siguientes links:


[RunnerUp Monkey Log 1](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(1).txt)


[RunnerUp Monkey Log 2](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(2).txt)


[RunnerUp Monkey Log 3](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(3).txt)


[RunnerUp Monkey Log 4](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(4).txt)


[RunnerUp Monkey Log 5](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(5).txt)


[RunnerUp Monkey Log 6](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(6).txt)


[RunnerUp Monkey Log 7](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(7).txt)


[RunnerUp Monkey Log 8](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(8).txt)


[RunnerUp Monkey Log 9](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(9).txt)


[RunnerUp Monkey Log 10](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(10).txt)


[RunnerUp Monkey Log 11](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(11).txt)


[RunnerUp Monkey Log 12](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(12).txt)


[RunnerUp Monkey Log 13](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(13).txt)


[RunnerUp Monkey Log 14](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Monkey/RunnerUpLog(14).txt)


**Reporte de Ejecucion de Calabash**


Para la ejecucion de Calabash se ejecutaron los siguientes features:


Abrir la app: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/features/01OpenApp.feature)


Menu Start: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/features/02Start.feature)


Menu Feed: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/features/03Feed.feature)


Menu History: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/features/04History.feature)


Menu Settings: [calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/features/05Settings.feature)


La ejecucion fue exitosa:


![calabash](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Calabash/CalabashExecution.jpg)


Para poder identificar los elementos de la UI de la app tambien se uso el Layout Inspector de Android.


**Reporte de Ejecucion de Firebase**


Para esta parte se ejecutaron pruebas en la nube con "Firebase Test Lab for Android Robo Test". Robo test analiza la estructura de la UI de la app y despues ejecuta acciones sobre la misma.


Se ejecutaron dos sets de pruebas, uno fue fallido y otro paso correctamente:


![firebase](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/FailedPassedTests.jpg)


**Ejecucion fallida**


Robo test asigna las siguientes categorias a las ocurrencias:


* D Debug
* E Error
* I Information
* W Warning


Para la ejecucion se crea el mapa de la app:


![mapa](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/Runner%20Up%20Activity%20Map.jpg)


En la secciones de Test Issues y Logs se pueden ver los errores generados en las pruebas:


![errores](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/Runner%20Up%20Exception.jpg)


![logs](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/Runner%20Up%20Firebase%20Error%20Logs.jpg)


A medida de que se van ejecutando las pruebas se van tomando los screen shots de las respectivas pantallas de la UI de la app:


![screens](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/Runner%20Up%20Screenshots.jpg)


Los siguientes logs son el resultado de esta ejecucion, para poder buscar en estos logs lo relacionado con la app se puede buscar ya sea filtrando por el texto "runnerup" o mediante el Id del proceso "7189":


El log a continuacion contiene todos los errores reportados por Firebase.


[Reporte de Bugs](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/web-build_2017-10-11T23_30_20.021Z_rkiz_Nexus5X-23-en_US-portrait_bugreport.txt)


En el log de errores se encontraron algunas de las ocurrencias relacionadas con la categoria E:


Linea: 34729
Mensaje: 10-11 19:43:29.091  7189  7189 E ActivityThread: Failed to find provider info for com.getpebble.android.provider.basalt


Linea: 34730
Mensaje: 10-11 19:43:29.091  7189  7189 E ActivityThread: Failed to find provider info for com.getpebble.android.provider


El log a continuacion contiene todos los errores reportados por Firebase de acuerdo a las 4 categorias mencionadas anteriormente.

[Reporte de Bugs y Categorias](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Failed/web-build_2017-10-11T23_30_20.021Z_rkiz_Nexus5X-23-en_US-portrait_logcat)


Por ejemplo, en el log de categorias se encontraron algunas de las ocurrencias relacionadas con errores:


Linea: 3417
Mensaje: 10-11 19:43:27.579: E/Formatter(7189): guessDefaultUnit: countryCode: US

Linea: 3418
Mensaje: 10-11 19:43:27.579: E/org.runnerup.view.MainLayout(7189): app-version: 14000057, upgradeState: NEW, km: false


Lineas 3495 - 3506:


10-11 19:43:29.056: E/TrackerComponentCollection(7189): TTS onInit => RESULT_PENDING

10-11 19:43:29.090: E/TrackerComponentCollection(7189): Elevation onInit => RESULT_OK

10-11 19:43:29.090: E/TrackerComponentCollection(7189): GPS onInit => RESULT_OK

10-11 19:43:29.090: E/TrackerComponentCollection(7189): Cadence onInit => RESULT_OK

10-11 19:43:29.090: E/TrackerComponentCollection(7189): WEAR onInit => RESULT_NOT_SUPPORTED

10-11 19:43:29.091: E/ActivityThread(7189): Failed to find provider info for com.getpebble.android.provider.basalt

10-11 19:43:29.091: E/ActivityThread(7189): Failed to find provider info for com.getpebble.android.provider

10-11 19:43:29.091: E/TrackerComponentCollection(7189): PEBBLE onInit => RESULT_NOT_SUPPORTED

10-11 19:43:29.091: E/TrackerComponentCollection(7189): HRM onInit => RESULT_UNKNOWN

10-11 19:43:29.091: E/TrackerComponentCollection(7189): Receiver onInit => RESULT_OK

10-11 19:43:29.091: E/TrackerComponentCollection(7189): Temperature onInit => RESULT_OK

10-11 19:43:29.091: E/org.runnerup.tracker.Tracker(7189):  => nextState: CONNECTED


**Ejecucion exitosa**


Para esta ejecucion basicamente se ejecutan los mismos procesos que para la ejecucion fallida, sin embargo, la ejecucion de las pruebas pasa correctamente.


El log a continuacion contiene todos los errores reportados por Firebase de acuerdo a las 4 categorias mencionadas anteriormente. Sin embargo, cabe anotar que las ocurrencias de Errores no estan relacionadas con la app.


[Reporte de Bugs y Categorias](https://github.com/jarias915/miso4208/blob/master/Reporte2/RunnerUp/Firebase/Passed/web-build_2017-10-11T23_30_20.021Z_rkiz_hammerhead-23-en_US-portrait_logcat)


Despues de analizar el log se encuentran occurrencias para la app de acuerdo a las categorias I, D y W.

