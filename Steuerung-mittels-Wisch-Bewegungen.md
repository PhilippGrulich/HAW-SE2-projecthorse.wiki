Da immer mehr Spiele entstehen, will ich hier kurz vorstellen, wie man die Steuerung mit Swipe-Gesten (Wisch-Bewegungen auf dem Bildschirm) einbaut.

Vorteilhaft für alle Spiele ist es, wenn man mit eine Stage und Actors arbeitet. Dies sind von LibGDX bereitgestellte Klassen und man findet dafür auch recht viele Tutorials im Internet. Auf diesem Konzept baut auch die Implementierung der Swipe-Steuerung auf. In meinem Beispiel verwende ich als Actor unseren [Player](https://github.com/PhilippGrulich/HAW-SE2-projecthorse/blob/master/core/src/com/haw/projecthorse/player/Player.java) und eine Scene2D Stage.

```Java
1	stage = new Stage(getViewport(), getSpriteBatch());

2	SwipeListener listener = new SwipeListener() {
			
3		@Override
4		public void swiped(SwipeEvent event, Actor actor) {
5			if (!(actor instanceof Player))
6				return;
			
7			Player player = (Player) actor;
8			if (player.getDirection() == event.getDirection()) {
9				player.changeAnimationSpeed(0.1f);
10			} else {
11				player.setAnimationSpeed(0.3f);
12				player.addAction(new ChangeDirectionAction(event.getDirection()));
13			}
14		}
15 	};

16	Player player = new PlayerImpl();

17	player.addListener(listener);
18	player.scaleBy(3.0f);
19	player.setPosition(100, 50);
20	player.setAnimationSpeed(0.3f);

21	stage.addActor(player);
22	Gdx.input.setInputProcessor(new StageGestureDetector(stage, true, mode));
```

In Zeile 1 wird erst einmal die Stage erstellt und der Viewport, sowie der Batch übergeben.
Zeile 2 bis 15 ist schon fast die komplette Implementierung der Swipe-Steuerung. Es wird eine innere, anonyme Unterklasse vom SwipeListener erstellt und eine Instanz von dieser Klasse erzeugt. Beim Erben von SwipeListener wird verlangt, dass die Methode `public void swiped(SwipeEvent event, Actor actor)` überschrieben wird. In dieser Methode sollte alles passieren, was beim Auftreten einer Swipe-Geste passieren soll.

Natürlich brauchen wir auch noch einen Actor, in diesem Bespiel ein Player. Dieser wird in den Zeilen 16 - 20 erstellt und initialisiert. Am wichtigsten ist dabei die Zeile 17, hier wird dem Actor der erstellte Listener zugeordnet. Ein (Swipe)Listener kann einem oder mehreren Actors zugeordnet werden. Innerhalb der swiped-Methode hat man über den Parameter actor Zugriff auf den Actor auf dem der Listener gerade aufgerufen wurde. Der andere Parameter ist das aufgetretene Event. Über dieses SwipeEvent kriegt man per getDirection()-Methode Zugriff auf die Richtung der Swipe-Geste und kann diese z.B. mit der Richtung des Players vergleichen oder mittels `switch ... case ...` Anweisung ausgewertet und differenziert werden.

Zu guter Letzt muss noch dafür gesorgt werden, das die Inputs - für Swipe sind die Touchs und Finger-Bewegungen auf dem Bildschirm relevant - auch korrekt verarbeitet werden können. Hierfür wird in Zeile 22 `Gdx.input.setInputProcessor` aufgerufen. Als InputProcessor dient eine Instanz der Klasse StageGestureDetector. Der Konstruktor erwartet 2-3 Parameter:
* `Stage stage`: Stage mit den Actors, die auf die SwipeEvents reagieren
* `boolean fullScreen`: Flag, ob die Actors bei Swipe-Gesten auf dem kompletten Bildschirm reagieren sollen (-> true) oder nur, wenn die Swipe-Geste auf dem Actor beginnt (-> false)
* `ControlMode controlMode` (optional): Der Modus legt fest, welche SwipeGesten interessant/relevant sind, Standardwert ist FOUR_AXIS und bedeutet, dass in Rechts-, Links-, Hoch-, Runter-Bewegungen, sowie Bewegungen in alle Ecken unterschieden wird.

Das war es "schon". Das Prinzip lässt sich, wie bereits erwähnt, auf beliebig viele Actor erweitern. Diese können entweder den gleichen Listener haben oder auf eine Swipe-Bewegung komplett unterschiedlich reagieren.