# **Reporte 2**


## **Aplicaciones**


### **Web: PRESTASHOP 1.7**


Pendiente David.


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


Analisis:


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


### **App Android 2: RunnerUp**

Website: https://github.com/jonasoreland/runnerup/blob/HEAD/README.md

Source Code: https://github.com/jonasoreland/runnerup/

APK: https://f-droid.org/packages/org.runnerup/

**Herramientas**

Se utilizo el Android Studio IDE para las revisiones de codigo estatico y para la ejecucion del Monkey. Se uso ambiente Windows 10 Pro.

**Reporte de Analisis de Codigo Estatico**

Para ejecutar este reporte se debe clonar el repositorio del link "Source Code" y despues de tenerlo en la maquina local se debe abrir el proyecto con Android Studio, al abrir el proyecto las dependencias se actualizaran automaticamente.

Para el analisis de codigo estatico se utilizo la herramienta Lint de Android Studio:

- Click on Analyze > Inspect Code...

Los resultados quedan en la ventana de "Inspection Results", como se muestra en las imagenes a continuacion.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/01%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/01%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/02%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results%20-%20Details.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/02%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results%20-%20Details.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/03%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results%20-%20Probable%20Bugs.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/03%20RunnerUp%20Static%20Code%20Analysis%20Lint%20Results%20-%20Probable%20Bugs.jpg)


Para la instalacion del APK en la maquina se deben seguir los siguientes pasos:


- Copiar el APK en el folder "C:...\AppData\Local\Android\sdk\platform-tools".
- Ejecutar el emulador de android.
- Ejecutar el comando "adb install -r org.runnerup_14000057.apk".


**Nota:** Para el APK se utilizo la ultima version disponible, Version 1.57 (14000057) - Added on May 29, 2017.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/04%20APK%20Install%20Success.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/04%20APK%20Install%20Success.jpg)


La APP queda instalada en el emulador de Android.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/05%20APK%20Install%20on%20emulator.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/05%20APK%20Install%20on%20emulator.jpg)


La APP necesita los permisos para poder acceder a la ubicacion del dispositivo.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/06%20APK%20Access%20Device%20Location.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/06%20APK%20Access%20Device%20Location.jpg)


En el proyecto se encuentra el archivo "AndroidManifest.xml", en la seccion manifest se encuentra el nombre del paquete el cual es el que se utiliza en la ejecucion del comando adb para la instalacion del APK en el emulador.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/07%20APK%20Monkey%20Run%20Package%20Name.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/07%20APK%20Monkey%20Run%20Package%20Name.jpg)


**Reporte de Ejecucion de Monkey**


Para la ejecucion del Monkey se utilizaron los siguientes comandos:


- adb shell monkey -p org.runnerup -v 1000 --ignore-crashes > RunnerUpLog(1).txt
- adb shell monkey -p org.runnerup -v 1000 --ignore-crashes > RunnerUpLog(2).txt
- adb shell monkey -p org.runnerup -v 1000 --ignore-crashes > RunnerUpLog(3).txt


El Monkey detecto errores en su ejecucion.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/08%20APK%20Monkey%20Run%20Crash%20RunnerLog(1).jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/08%20APK%20Monkey%20Run%20Crash%20RunnerLog(1).jpg)


El Monkey detecto errores en su ejecucion.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/09%20APK%20Monkey%20Run%20Crash%20RunnerLog(1)%20Trace.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/09%20APK%20Monkey%20Run%20Crash%20RunnerLog(1)%20Trace.jpg)


La ejecucion del Monkey hizo que la aplicacion se dejara de ejecutar correctamente.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/10%20APK%20Monkey%20Run%20Crash%20RunnerLog(1)%20App%20Stopped.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/10%20APK%20Monkey%20Run%20Crash%20RunnerLog(1)%20App%20Stopped.jpg)


La ejecucion del Monkey hizo que la aplicacion se dejara de ejecutar correctamente.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/11%20APK%20Monkey%20Run%20Crash%20RunnerLog(2).jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/11%20APK%20Monkey%20Run%20Crash%20RunnerLog(2).jpg)


Se volvio a ejecutar el Monkey.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/12%20APK%20Monkey%20Run%20Command.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/12%20APK%20Monkey%20Run%20Command.jpg)


El Monkey ejecutando acciones sobre la APP.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/13%20APK%20Monkey%20Running(2).jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/13%20APK%20Monkey%20Running(2).jpg)


Los Logs de los Monkeys ejecutados se encuentran en los siguientes links:


[RunnerUp Monkey Log 1](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Monkey%20Logs/RunnerUpLog(1).txt)


[RunnerUp Monkey Log 2](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Monkey%20Logs/RunnerUpLog(2).txt)


[RunnerUp Monkey Log 3](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Monkey%20Logs/RunnerUpLog(3).txt)

