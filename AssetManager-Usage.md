**AssetManager**

Wenn ihr nun den AssetManager nutzt, müsst ihr als Erstes die main in der Packer.java im com.haw.projecthors.desktop package starten. Dadurch wird eine .atlas-Datei für die Assets erstellt. 

Sobald ihr dann neue Assets in den Ordnern anlegt oder löscht, dann müsst ihr den Packer ebenfalls einmal aufrufen. Und anschließend das Projekt cleanen (Eclipce: Project -> Clean). Dies ist allerdings nur in der Entwicklungszeit notwendig, da die spätere .atlas-Datei einmal erzeugt wird und dann fest integriert ist. Der Packer wird dann aus dem Projekt auch entfernt.

Achtet bitte darauf, dass in dem asset-Ordner unter "pictures", "sounds" und "music" nun die Assets immer in die jeweiligen LevelID-Ordner eingespeichert werden. Die Lizenzen werden in die jeweiligen Lizenz-Dateien eingefügt. Die Ordnerstruktur wie ihr sie nun vorfindet, soll so bestehen bleiben.

Für diejenigen, die dem TexturePacker über einige Parameter noch Dinge wie z.B. das Dateiformat der Pages oder die Limitation der Bilder im Arbeitsspeicher mitteilen wollen, ist hier ein Link in dem Erklärt wird, wie dies über eine Konfigurationsdatei möglich ist: https://github.com/libgdx/libgdx/wiki/Texture-packer



**Lizenzeinträge**

Die Eintragung der Lizenzen in die txt-files sieht wie folgt aus:

`<LevelID>; <Dateiname>; <Lizenz>; [<Autor>]; [<Quelle/Kommentare>]`

`<Lizenz> := cc-0 | cc-by | selfmade`

Bsp.: 
`worldmap; hintergrund.png; cc-0; unbekannt; kein Kommentar`

Die letzten beiden Einträge sind technisch optional, will heißen: für die Prüfung irrelevant ;) Wichtig ist, dass mit Semikolon getrennt wird! Innerhalb derer dürfen aber keine Semikolons auftreten. Groß- und Kleinschreibung muss allerdings doch bei der LevelID und dem Dateinamen nun, 18.10.14, **doch beachtet werden** ;) Bei den Lizenzen ist dies nicht wichtig, aber achtet auf die Bindestriche!