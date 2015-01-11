# Das Overlay Modul

Das Overlay Modul fasst sowohl die Navigationsleiste (NavBar) als auch die Anzeige von Popup Fenstern zusammen.
Das Overlay Modul wird in der abstrakten Level Klasse definiert, so dass jedes Level einfach auf diesem arbeiten kann um z.b. ein Popup anzuzeigen. 

Da das Overlay an sich eine Stage ist erbt es natürlich auch alle Methode der Stage Klasse.
Im folgenden wird daher nur auch die relevanten eigenen Methoden eingegangen:

* `showPopup(Popup popup)` Zeigt ein Popup über dem aktuellen Level an. Das aktuelle Level wird pausiert und solang das Popup aktiv ist wird die `doRender()` Methode mit einem Delta von 0 aufrufen. 

* `disposePopup()` Diese Methode löscht alle aktiven Popups und lässt das Spiel weiter laufen.

# Das Popup

Um ein neues Popup zu erzeugen muss einfach von der Popup Klasse geerbt werden.
Sie bietet schon verschiedene Basis Methoden für das Arbeiten mit Popups an.
Außerdem gibt es schon spezialisierte Implementierungen z.B. den Dialog.