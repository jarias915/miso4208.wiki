# **Reporte 1 de Pruebas Cruzadas**

Para este reporte de pruebas cruzadas trabajamos con las aplicaciones del Grupo 1 conformado por Juan Hernandez y Felipe Martinez.

El repositorio del grupo 1 esta en:

https://github.com/jshernandez15/miso-4208/wiki

## **Aplicaciones**

### **Web: Habitica Web**

http://www.prestashop.com/

source code: https://github.com/PrestaShop/PrestaShop.git

Soporte de pruebas manuales: [Pruebas manuales Prestashop: Creación de productos](https://github.com/jarias915/miso4208/blob/master/Reporte1/Prestashop/pruebas%20manuales%20prestashop%20parte1.pptx)

### **App Android 1: Habitica**

Website: https://play.google.com/store/apps/details?id=com.habitrpg.android.habitica&hl=en

Source Code: https://github.com/HabitRPG/habitica-android

APK: https://github.com/HabitRPG/habitica-android/releases

**Herramientas**

Se utilizo el Android Studio IDE para las revisiones de codigo estatico y para la ejecucion del Monkey. Se uso ambiente Windows 10 Pro.

**Reporte de Analisis de Codigo Estatico**

Para ejecutar este reporte se debe clonar el repositorio del link "Source Code" y despues de tenerlo en la maquina local se debe abrir el proyecto con Android Studio, al abrir el proyecto las dependencias se actualizaran automaticamente.

Para el analisis de codigo estatico se utilizo la herramienta Lint de Android Studio:

- Click on Analyze > Inspect Code...

Los resultados quedan en la ventana de "Inspection Results", como se muestra en las imagenes a continuacion.


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/01%20Habitica%20Static%20Code%20Analysis%20Lint%20Results.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/01%20Habitica%20Static%20Code%20Analysis%20Lint%20Results.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/02%20Habitica%20Static%20Code%20Analysis%20Lint%20Results%20Details.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/02%20Habitica%20Static%20Code%20Analysis%20Lint%20Results%20Details.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/03%20Habitica%20Static%20Code%20Analysis%20Lint%20Results%20Probable%20bugs.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/03%20Habitica%20Static%20Code%20Analysis%20Lint%20Results%20Probable%20bugs.jpg)


Para la instalacion del APK en la maquina se deben seguir los siguientes pasos:


- Copiar el APK en el folder "C:...\AppData\Local\Android\sdk\platform-tools".
- Ejecutar el emulador de android.
- Ejecutar el comando "adb install -r Habitica-prod-release.apk".


**Nota:** Para el APK se utilizo la ultima version disponible, Version 1.0.4.


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/04%20APK%20Install%20Success.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/04%20APK%20Install%20Success.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/05%20APK%20Install%20on%20emulator.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/05%20APK%20Install%20on%20emulator.jpg)


En el proyecto se encuentra el archivo "AndroidManifest.xml", en la seccion manifest se encuentra el nombre del paquete el cual es el que se utiliza en la ejecucion del comando adb para la instalacion del APK en el emulador.


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/06%20APK%20Monkey%20Run%20Package%20Name.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/06%20APK%20Monkey%20Run%20Package%20Name.jpg)


**Reporte de Ejecucion de Monkey**


Para la ejecucion del Monkey se utilizaron los siguientes comandos:


- adb shell monkey -p com.habitrpg.android.habitica -v 1000 --ignore-crashes > HabiticaLog(1).txt
- adb shell monkey -p com.habitrpg.android.habitica -v 1000 > HabiticaLog(2).txt
- adb shell monkey -p com.habitrpg.android.habitica -v 10000 > HabiticaLog(3).txt


Para generar 10000 gestos, con un tiempo de espera entre cada evento de 500ms:


- adb shell monkey -p com.habitrpg.android.habitica --throttle 500 -v 10000 > HabiticaLog(4).txt


Las ejecuciones de los Monkeys 3 y 4 generaron errores en la aplicacion (java.lang.IllegalArgumentException), los logs de los Monkeys se encuentran mas abajo con sus respectivos links:


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/07%20APK%20Monkey%20Run%20Crash%20Log%203.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/07%20APK%20Monkey%20Run%20Crash%20Log%203.jpg)


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/09%20APK%20Monkey%20Run%20Crash%20Trace%20and%20Seed%20Log%204.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/09%20APK%20Monkey%20Run%20Crash%20Trace%20and%20Seed%20Log%204.jpg)


La app para su ejecucion debido a las ejecuciones del Monkey:


![https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/08%20APK%20Monkey%20Run%20Crash%20Log%204.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Images/08%20APK%20Monkey%20Run%20Crash%20Log%204.jpg)


Los Logs de los Monkeys ejecutados se encuentran en los siguientes links:


[Habitica Monkey Log 1](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Monkey%20Logs/HabiticaLog(1).txt)


[Habitica Monkey Log 2](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Monkey%20Logs/HabiticaLog(2).txt)


[Habitica Monkey Log 3](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Monkey%20Logs/HabiticaLog(3).txt)


[Habitica Monkey Log 4](https://github.com/jarias915/miso4208/blob/master/Reporte1%20Pruebas%20Cruzadas/Habitica/Monkey%20Logs/HabiticaLog(4).txt)


### **App Android 2: GnuCash**

Website: https://github.com/codinguser/gnucash-android

Source Code: https://github.com/codinguser/gnucash-android

APK: https://github.com/codinguser/gnucash-android/releases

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
- Ejecutar el comando "adb install -r GnucashAndroid_v2.2.1.apk".


**Nota:** Para el APK se utilizo la ultima version disponible, v2.2.1.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/04%20APK%20Install%20Success.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/04%20APK%20Install%20Success.jpg)


La APP queda instalada en el emulador de Android.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/05%20APK%20Install%20on%20emulator.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/05%20APK%20Install%20on%20emulator.jpg)


La APP necesita los permisos para poder acceder a la ubicacion del dispositivo.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/06%20APK%20Access%20Device%20Location.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/06%20APK%20Access%20Device%20Location.jpg)


En el proyecto se encuentra el archivo "AndroidManifest.xml", en la seccion manifest se encuentra el nombre del paquete el cual es el que se utiliza en la ejecucion del comando adb para la instalacion del APK en el emulador.


![https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/07%20APK%20Monkey%20Run%20Package%20Name.jpg](https://github.com/jarias915/miso4208/blob/master/Reporte1/RunnerUp/Images/07%20APK%20Monkey%20Run%20Package%20Name.jpg)


**Reporte de Ejecucion de Monkey**


Para la ejecucion del Monkey se utilizaron los siguientes comandos:


- adb shell monkey -p org.gnucash.android -v 1000 --ignore-crashes > GnucashLog(1).txt
- adb shell monkey -p org.gnucash.android -v 1000 --ignore-crashes > GnucashLog(2).txt
- adb shell monkey -p org.gnucash.android -v 1000 > GnucashLog(3).txt
- adb shell monkey -p org.gnucash.android -v 10000 > GnucashLog(4).txt
- adb shell monkey -s 7784512 -p org.gnucash.android -v 10000 > GnucashLog(5).txt
- adb shell monkey -p org.gnucash.android -v 500000 > GnucashLog(6).txt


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

