## Die Pferderassen
Es gibt derzeit vier verschiedene Pferderassen:
* Haflinger
* Hannoveraner
* Friese
* Shetti

Diese Rassen stehen als Enum "HorseRace" im player-Package zur Verfügung. Bei der Initialisierung eines Players kann eine konkrete Rasse angegeben werden, per Default wird die Rasse, die im Spielstand gespeichert ist, angenommen.
Die einzelnen Rassen haben unterschiedlich ausgeprägte Eigenschaften, welche mit den entsprechenden Gettern vom Player ausgelesen werden können. Alle Werte werden in Prozent als Werte zwischen 0 und 1 angegeben. Die Getter sind:
* getObedience -> liefert die Gehorsamkeit des Pferdes
* getIntelligence -> liefert die Intelligenz des Pferdes
* getAthletic -> gibt an, wie athletisch das Pferd ist


### Haflinger
Der Haflinger ist farblich ein Lichtfuchs. Es ist recht athletisch, jedoch auch etwas stur - ein vielseitig einsetzbares Pferd.

### Hannoveraner
Beim Hannoveraner auffällig ist das braune Fell, sowie die tiefschwarze Mähne und Schweif. Ein großes, intelligentes und gehorsames Pferd.

### Friese
Der schwarze Friese ist relativ groß, äußerst athletisch und gehorsam. Auf Grund geringerer Intelligenz braucht es sehr viel Geduld, wovon der Friese zum Glück genug hat.

### Shetti
Das weiß-graue Shetlandponny ist klein, aber oho. Dieses sehr kluge Pferd ist zwar meist gehorsam, zeigt aber auch gerne seine freche Seite.