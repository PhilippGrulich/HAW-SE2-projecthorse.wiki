## Vorbereitung:

1. Getestet habe ich das Ganze mit einem frischen Kepler [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-standard-432/keplersr2):

2. Installiere zusätzlich noch das Android SDK:[Link](http://dl.google.com/android/installer_r22.6.2-windows.exe)
#### Wichtig : Installiere das Android SDK bitte nach C:\AndroidSDK 
 ![](http://s22.postimg.org/wv8f1uxz5/Android_SDK_Install.jpg)

## Eclipse Plugins:

1. Android Plugin:

Über Help->Install New Software-> Add 


Die Plugin Location ist : https://dl-ssl.google.com/android/eclipse/

Nach dem Hinzufügen dann den kompletten Zweig "Developer Tools" wählen.

***

2. GitHub Plugin
Über Help->Install New Software-> Im der Außwahlbox "Kepler - http://download.eclipse.org/releases/kepler" wählen.
Dann in dem Suchfeld GitHub eingeben und danach das Plugin "Eclipse GitHub integration with task focused interface" wählen und installieren.

![](http://s2.postimg.org/9zhmboto9/Github_Plugin.jpg)


***

3. Gradle Plugin
Über Help->Eclipse Marketplace -> Suchen nach "Gradle" -> "Gradle IDE Pack" installieren.  
![](http://s3.postimg.org/7worjkdzn/Gradle_Install.jpg)

Während der Installation kommt wahrscheinlich eine Warnung, diese einfach mit "OK" bestätigen.
![](http://s11.postimg.org/uo085tlb7/security_warning.jpg)

## Erstinstallation des Projektes

1. Das zip-Archiv für das Startprojekt runter laden: https://www.dropbox.com/s/j0f8uctggjgcfgn/Start%20Projekt.zip

2. Das Archiv in einen Ordner entpacken. In diesem Ordner bleibt das Projekt auch dauerhaft bestehen, d.h. dort werden dann auch die Änderungen gespeichert. Am einfachsten wird es sein, wenn man sich einen Ordner für das SE-Projekt anlegt und dort drin das zip-Archiv entpackt und auch seinen Eclipse Workspace dort ablegt.

3. Importieren des Projektes:

Über File -> Import... -> Gradle -> Gradle Project

Im Feld "Root Folder" den Ordner des entpackten zip-Archives auswählen und auf "Build Model" klicken.

![](http://s29.postimg.org/tcjoppjon/build_model.jpg)

Das Erstellen des Models kann einige Minuten dauern ... Wenn das fertig ist, alle Ordner auswählen und auf "Finish" klicken. Jetzt wird das Projekt mit allen Dependencies importiert.

![](http://s4.postimg.org/51mbdc3fx/import_project.jpg)

Im Package Explorer sollte es jetzt ungefähr so aussehen:

![](http://s15.postimg.org/z6j79sy0r/package_explorer.jpg)