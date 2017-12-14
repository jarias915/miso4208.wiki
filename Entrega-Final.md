# **Entrega Final**

***

## **Extension de Robotium**


Robotium es un framework de automatizacion de pruebas de Android que tiene soporte para aplicaciones nativas y para aplicaciones hibridas.


El proyecto de Robotium se puede encontrar en el siguiente link:


[Robotium](https://github.com/robotiumtech/robotium)


La extension consistio en crear un nuevo metodo muy sencillo para la busqueda de texto dentro de la app de Android.


![img](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/RobotiumSoloModification.jpg)


Despues se procedio a compilar de nuevo Robotium para generar el archivo .jar que se usara en la app de Android. Se usa el comando maven install para poder generar el .jar.



![img](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/RobotiumBuild.jpg)


***


### **App Android: MyApplication**


Esta es una sencilla app de Android creada para poder ejecutar las pruebas instrumentadas usando Robotium y usando la nueva funcion creada dentro de Robotium.


Con el nuevo archivo .jar de Robotium se procede a agregarlo dentro de la app de Android en el folder Lib para poder hacer uso de esta libreria en el proyecto.


![img](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/AndroidAppUsingSoloJar.jpg)


Ya con la libreria importada dentro del proyecto se procede a modificar el codigo de la prueba instrumentada para hacer uso de la nueva funcion de la libreria Solo de Robotium.


![img](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/AndroidAppUsingSoloNewFunction.jpg)


***


### **Herramientas Utilizadas**


* Android Studio IDE para la ejecucion de la app y para la ejecucion de las pruebas.
* Android Emulator.
* IntelliJ IDEA para la modificacion del proyecto de Robotium.
* Maven.


***


### **Repositorios**


Para la app de Android se pueden descargar de los siguientes links (por motivos de espacio toco subir 3 archivos, todos se deben descomprimir en el mismo folder):


[app Android parte 1](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/MyApplication(Part1).zip)


[app Android parte 2](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/MyApplication(Part2).zip)


[app Android parte 3](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/MyApplication(Part3).zip)


El repositorio del proyecto de Robotium con la modificacion hecha se encuentra en el siguiente repositorio:


[Extension Robotium](https://github.com/jarias915/miso4208/blob/master/Entrega%20Final/Robotium%20Extension/robotium-master-Modified.zip)

