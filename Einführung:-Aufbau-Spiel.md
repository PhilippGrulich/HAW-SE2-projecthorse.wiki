### Die Gameloop:
Da wir kein normales Programm haben, das einmal durchläuft und endet, brauchen wir eine Endlosschleife.

Diese Gameloop läuft bis das Spiel beendet wird. libgdx läuft Eventbasiert, deswegen sehen wir nicht direkt irgendwo ein while(true). Stattdessen gibt es eine Methode, die immer wieder aufgerufen wird. _(Der "ApplicationListener.render()" block.)_ (Diesen werden wir also später überschreiben und dort läuft dann das Spiel.)
_Genauere Info unter: [libgdx LifeCycle](https://github.com/libgdx/libgdx/wiki/The-life-cycle)_

In dieser Schleife muss alles passieren was das Spiel betrifft.
Am wichtigsten:
* act(...); // Für alle Berechnungen der Gamelogik. z.B. "bewege Pferd"
* draw(...); // Alles auf den Bildschirm "malen" was gerade sichtbar ist.

(Die Objekte wie z.B. das Pferd haben später auch "act()" und "draw()" Methoden, die von hier aufgrufen werden, dazu aber später mehr)


### Aufbau:
Nehmen wir als Beispiel mal ein "Pferd springt über Hürden"-Spiel.

Das Spiel besteht aus vielen Objekten.
Wir haben z.B. ein Pferd, ein paar Hindernisse und dazu noch oben eine Punkteanzeige.

Da sich diese Objekte alle unterschiedlich verhalten sollen, müssen diese natürlich auch unterschiedlich implementiert werden.

Das Pferd springt auf Tastendruck und wird langsamer wenn es gegen ein Hindernis läuft.
Die Hindernisse fallen um wenn sie vom Pferd berührt werden.
Die Punkteanzeige soll immer an der gleichen Stelle stehen.
usw.


### Ordnung ins Chaos:

Auf einem Spielbildschirm können sich also eine Menge unterschiedliche Objekte befinden. Die müssen nun alle aufeinander oder auf Input von außen reagieren. Damit das nicht im Chaos endet, brauchen wir eine Struktur.
Dafür gibt es schon ein gutes Grundgerüst in Libgdx bestehend aus u.a. folgenden Klassen:

* Actors = Ein Objekt. Z.B. ein Pferd, ein Button usw.
* Group = mehrere Actors (Group extends Actor). Dient dazu mehrere Actors zu gruppieren.
* Stage  = Eine Szene die "Actors" enthält. 

Gehen wir wieder von dem Minigame aus, bei dem der Spieler über Hindernisse springen muss.

Dann haben wir eine **Stage** und die enthält:

* Pferd:Actor
* Hindernisse:Group
* > Stein:Actor
* > Baumstamm:Actor
* Huerden:Group
* >  Huerde1:Actor
* > Huerde2:Actor
* > Huerde3:Actor
* Gui:Group
* > Exitbutton:Button (extends Actor)
* > Pausebutton:Button


Aus der Gameloop wird jetzt "stage.act(delta)" aufgerufen. Dadurch wird das ganze an alle untergebenen weitergereicht. Alle Objekte bekommen also den Aufruf ihrer act-Methode. In dieser können wir dann die jeweilige Logik ausführen.

Das gilt natürlich auch für andere Ereignisse, also z.B. anklicken (touchDown()).

Siehe auch:

[Actor](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/Actor.html), 
[Group](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/Group.html), 
[Stage](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/Stage.html)


### Delta: (Zeit)
Je nachdem was alles berechnet wurde, dauert ein render()-Schleifendurchlauf (Gameloop) unterschiedlich lange.

Ein Pferd soll aber immer 10 Pixel pro Sekunde laufen, egal ob die Schleife 20 oder 100 mal durchlaufen wurde. Aus diesem Grund geben wir immer eine Zeit in Sekunden mit, die seit dem letzten Aufruf vergangen ist: **"delta"**.
Delta ist die Zeit in Sekunden, die seit dem letzten Aufruf vergangen ist.

Delta dient uns also als Faktor für alles Zeitbasierte. Z.B. Bewegung.

Wenn ein Pferd sich also z.B. um 10 Pixel pro Sekunde bewegen soll, dann hat das Pferd in seiner "act()" methode stehen:

`this.position_x += geschwindigkeit*delta;`

Ist eine Sekunde vergangen (delta==1.0), bewegt sich das Pferd um 10 Pixel.
Sind nur 0.3 Sekunden seit dem letzten Aufruf vergangen, dann bewegt sich das Pferd auch nur 3 Pixel weiter.

Somit läuft das Pferd immer gleich schnell, egal wie schnell der Prozessor ist oder was wir im Hintergrund noch alles berechnet haben.