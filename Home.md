# **Kurvendiskussion**

## Ausführen
```
python3 Main_Frame.py
```

# Notwendige Bibliotheken
- Tkinter
- matplotlib
- sympy
- Threading
***

# Funktionsweise
Wähle ganz oben zwischen den beiden Auswahlpunkten Kurvendiskussion und Wahrscheinlichkeitsrechnung. Beide sind im Folgenden näher beschrieben. Die Wahrscheinlichkeitsrechnung befindet sich jedoch noch in der Entwicklung.

## Kurvendiskussion
### Eigene Funktion
Gebe oben in das Eingabefeld eine Funktion ein.

Hochzahlen werden dabei mit einem ' geschrieben. Kommazahlen werden mit einem Punkt geschrieben. Auch Konstanten wie pi oder e können benutz werden. sin, cos, tan, ... Funktionen sind auch möglich. Für Logarithmen schreibe log(wert,basis) oder den ln() oder den Zehnerlogarithmus log10(). Für Wurzeln schreibe wurzel(wert) oder sqrt(wert).

Beispielfunktionen:
* 5x'2 + 3x + 7
* wurzel(2) + 3.5x
* 2*sin(x-3) + 4
* arcsin(2*x)
* 1.5x + pi/2
* e'x - 5
* 3*log(10(x-5),2) + 3

Klicke dann auf übernehmen.
Ist die Funktion fehlerhaft, also sind zum Beispiel nicht alle Klammern geschlossen oder ähnliches, steht das oben rechts.
Wenn die Funktion passt kannst du dir jetzt die Funktion im Graph anschauen. Verschiebe dazu die beiden Regler.

Mit Klicken auf die einzelnen Menüpunkte kannst du die Rechnungen zu den jeweiligen Themen sehen.

Beim Graph kannst du am rechten Rand mit Klicken auf die Kästchen auch die Ableitung, Stammfunktion, Tangente, Normale oder das Integral im Graph mit anzeigen. Die berechneten Punkte der Funktion sind dort auch nochmal aufgelistet.

Bestandteile der Kurvendiskussion:
* Schnittpunkt Y Achse (Sy)
* Nullstellen (Nst1, Nst2, ...)
* Globales Verhalten (lim x->∞)
* Normale/Tangente (n(x), t(x))
* Ableitung (f'(x), f''(x), f'''(x))
* Steigung (Hochpunkt HP1, Hp2, ... Tiefpunkt TP1, Tp2, ...)
* Krümmung (Wendepunkt Wp1, Wp2, ...)
* Stammfunktion (F(x))
* Integral (∫) / Mittelwert / Volumen des Rotationskörpers

### Parameter
Verwende in deiner Funktion den Parameter 'k'. Schreibe also z.B.
* sin(**k***x)-2
* log(x,**k**)
* **k***x'2 + 4x'**k** + **k**

Mit dem Regler über der Auswahl der Kurvendiskussionsteile kannst du den Wert des Parameters von Hand verändern.

Rechts neben dem Regler findest du eine Play- und Stoptaste, mit der du den Parameter automatisch hoch und runter zählen lassen kannst. 

Dazu findest du auch noch Einstellungen, wenn du auf dem Knopf recht daneben drückst. In dem Fenster, dass sich öffnet, kannst du mit den Reglern einstellen wie hoch bzw. tief der Parameter maximal sein darf. Darunter kannst du einstellen, mit welcher Schrittweite der Parameter hochgezählt werden soll und darunter mit welcher Geschwindigkeit.

### Zweite Funktion (für Differenzfunktion und Fläche zwischen Graphen)
Gebe in das zweite Eingabefeld (unter dem Parameter) eine zweite Funktion ein und drücke übernehmen. Jetzt erscheint auch die zweite Funktion im Graph. Im Bereich 'Sonstiges' findest du die Rechnungen zur Differenzfunktion und die Berechnung der Schnittstellen beider Funktionen. Im Bereich 'Integral' kannst du das Häkchen bei 'Fläche zwischen Funktionen berechnen' setzen. Dann wird wie der Name schon sagt die Fläche zwischen den Funktionen berechnet.

### Zufällige Funktion
Klicke auf 'zufällige Funktion'. Dann erscheint im Eingabefeld ein Funktion, die du dann übernehmen kannst.

Direkt neben dem Knopf ist ein weiterer Knopf mit dem du den Zufallsgenerator einstellen kannst. Du kannst die verschieden Funktionstypen, wie Polynomfunktion, Wurzelfunktion, Exponentialfunktion, ... mit dem Hacken zum Zufallsgenerator hinzufügen oder entfernen. Dazwischen findest du weitere Einstellungsmöglichkeiten zu den Funktionstypen. 

Beispiele für unterschiedliche Funktionstypen:
* Polynomfunktion: x'3 + 3x'2 + 4x + 12
* Wurzelfunktion: 3 * sqrt(x-5) + 4
* Exponentialfunktion: 5'x
* Logarithmische Funktion: 3.5 * log(2(x-4),5) - 1.7
* Trigonometrische Funktion: 4 * cos(3(x+7)) + 4.5

Einstellungen zu verschiedenen Funktionstypen:
* Polynumfunktion: Du kannst einstellen, dass alle Nullstellen Ganzzahlen und somit einfach zu erraten sind und wie hoch bzw. tief diese Nullstellen sein dürfen. Darunter kannst du auswählen wie hoch der höchste Exponent sein soll.
* Wurzelfunktion: Erstellt immer eine Quadratwurzel. Du kannst auswählen, ob die Streckung verändert werden soll und ob die Funktion in X und Y Richtung verschoben sein soll.
* Exponentialfunktion: coming soon
* Logarithmische: Wähle ob ein natürlicher Logarithmus, ein 10 Logarithmus oder ein Logarithmus mit beliebiger Basis erstellt werden soll. Darunter kannst du wählen ob fallende (gespiegelte) Logarithmusfunktionen durch negative Vorfaktoren oder Basis zwischen 0 und 1 erstellt werden sollen, oder gar keine Spiegelung gemacht werden soll. Zudem kannst du Verschiebungen in x und y Richtung aktivieren oder deaktivieren.
* Trigonometrische Funktion: Wähle aus, welche trigonometrische Funktion erstellt werden soll oder wähle ganz rechts, dass eine zufällige erstellt wird. Darunter kannst du Streckungen und Verschiebungen in die verschiedenen Richtungen aktivieren oder deaktivieren.

### Exportieren

Sowohl die gesamte Rechnung als auch der gezeichnete Graph können exportiert werden.

Für das exportieren des Graphens klicke direkt unter dem Bild auf den Knopf 'Bild exportieren'. Gebe einen Dateinamen ein und warte einen Moment, schon ist das Bild exportiert.

Um die Rechnung als pdf zu exportieren, klicke im oberen Menu den Knopf 'Rechnung als pdf speichern'. Wähle in dem geöffneten Fenster, welche Teile der Kurvendiskussion in das pdf übernommen werden sollen und welche nicht. Klicke auf erstellen und gebe einen Dateinamen für das pdf ein. Warte eine Zeit lang, bis das Infofenster verschwindet und schon ist das pdf erstellt worden.

## Wahrscheinlichkeitsrechnung
### Werte Eingeben
Im oberen Teil des Fenster kannst du auswählen wie viele Durchgänge und Möglichkeiten es bei deiner Berechnung geben soll.
Darunter wählst du ob nach einem ziehen das Objekt zurückgelegt wird oder ob immer aus der gesamten Auswahl gewählt werden soll. In den nächsten Zeilen kannst du jeder Möglichkeit noch einen Namen geben und die Wahrscheinlichkeit für diese eintragen. Rechts kannst du sie auch einfach durchnummerieren und die Wahrscheinlichkeiten gleichmäßig verteilen.
#### Filter
noch nicht verfügbar

### Rechnung
Zur Berechnung stehen 2 Tabs zur Verfügung:
* Im ersten Tab Wahrscheinlichkeiten findest du eine Liste mit den Wahrscheinlichkeiten der einzelnen Fälle, die dem gewähltem Filter entsprechen. Damit das Programm stabil laufen kann werden nur die ersten 500 Zeilen dargestellt. Du kannst die Tabelle aber auch als Exel Datei exportieren. Diese enthält dann eine vollständige Liste. Damit die Berechnung der vielen einzelnen Fälle nicht das ganze Programm aufhängt wird empfohlen die Bibliothek Threading zu installieren, dann wird die Tabelle im Hintergrund berechnet.
* Im zweiten Tab Baumdiagramm wird bis zu einer gewissen große hin ein vollständiges Baumdiagramm gezeichnet. Ist ein Filter ausgewählt sind die dem Filter entsprechenden Pfade rot markiert.

***

# Bisherige Unterstützung und zukünftiger Ausbau
Bisher kann können nur Polynom-, Trigonometrische-, logarithmische- und Wurzelfunktionen mit Rechenweg gerechnet werden. Bei anderen Funktionen wird einfach die Lösung hingeschrieben. Geplant ist die Unterstützung von Exponentialfunktionen

Der Zufallsgenerator kann bisher keine Exponentialfunktionen erstellen. Auch dieser soll noch ausgebaut werden.
