Mit dem Eclipse Plugin "Checkstyle" sollen die Coderichtlinien eingehalten werden. Hier steht in mehreren Varianten beschrieben, wie das Plugin installiert werden kann: http://eclipse-cs.sourceforge.net/#!/install

Sobald das Plugin installiert ist, geht ihr folgenden Weg: **"Window" -> "Preferences" -> "Checkstyle" -> "New"**. Dort gebt ihr als Type "Internal Configuration" an, einen Namen und könnt dann die "checkstyle_config.xml" importieren. Dann noch eben auf Default setzen und das Preferences-Fenster wieder schließen. Anschließend mit Rechtsklick auf den Projekt-Ordner: **"haw-projecthorse-core" -> "Properties" -> "Checkstyle"**. Unter **"Simple - use the following check configuration for all files"** die importierte config wählen und oben noch ein Häkchen bei **"Checkstyle active for this project"** setzen. Bestätigen und alles ist eingestellt :)

Hier ist nun ein "kleiner" Überblick zu den erstellten Regeln: 

1. Override muss angegeben werden

1. JavaDoc für Methoden

1. Kein JavaDoc für Getter und Setter nötig

1. Jede Klasse und jedes Interface benötigt JavaDoc mit @auhtor- und @version-Tag

1. keine doppelten Imports 

1. keine ungenutzten Imports

1. einige Whitespace Überprüfungen werden durchgeführt

1. keine verschachtelten Blöcke (z.B.: 2 try-Blöcke hinereinander in einem)

1. keine leeren Blöcke erlaubt

1. Klammern um Blocks herum notwendig

1. linke geschweifte Klammern werden geprüft, ob sie an korrekter Stelle stehen.

1. rechte geschweifte Klammern nicht, da die Regel irgendwie widersprüchlich war...

1. keine leeren Statements erlaubt

1. wird equals() überschrieben, so muss auch hashcode() überschrieben werden

1. keine illegalen Instanziierungen, da eine Factory an dieser Stelle besser geeignet ist

1. keine Anweisungen in Subausdrücken (String s = Integer.toString(i = 2);)

1. in Switch-Anweisungen den default-case mit angeben

1. keine redundanten throw-Anweisungen

1. keine komplexen boolean-Ausdrücke (!false,  b || true, ...)

1. keine komplexen boolean-Rückgabe statements

1. Klassen, mit ausschließlich privaten Konstruktoren, müssen als final deklariert werden

1. keine public Konstruktoren in Utility Klasse

1. Metriken werden hier nicht geprüft, da es anderes übersichtlicheres Tool gibt

1. Array Type Style wie JavaStyle

1. Methoden- und Konstruktoren-Paramater als final deklarieren

1. Dateien (.java etc.) sollten mit new line enden

1. TODO's werden mit Hinweis angezeigt, wenn noch welche vorhanden sind -> somt ist gewährleistet, dass diese nicht vergessen werden

1. long-Werte müssen mit großem 'L' enden

1. Namenskonventionen:

* Konstante (static final) -> GROßSCHREIBUNG und Ziffern sind erlaubt. dürfen nur nicht mit Ziffern beginnen

* lokale final-Variablen -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

* lokale Variablen -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

* Member-Bezeichnung -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

* Methoden-Bezeichnung -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

* Package-Bezeichnung -> beginnt mit kleinem Buchstaben. Nach einem Punkt, muss Groß-/Kleinschreibung folgen, Ziffern oder Unterstriche. Weitere 	Punkte sind möglich, sofern diese nicht aufeinander folgen

* Parameter-Bezeichnung -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

* statische Variablen -> kleiner Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn
 
* Klassen- und Interfacedeklaration -> großer Anfangsbuchstabe und dann beliebig Groß-/Kleingeschrieben. Ziffern erlaubt, nur nicht zu Beginn

(update am 05.12.14 von eurem Qualitätsbeauftragten ;) )