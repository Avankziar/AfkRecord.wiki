# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.

# Befehle
|Benutzung|Beschreibung|
|---------|---------|
|/afkr [Seitenzahl]|Zeigt alle Basisbefehle an.|
|/afkr bypass|Toggelt ob man immer als nicht afk gezählt wird.|
|/afkr convert|Konvertiert alte Datenbankeinträge auf Build 8.|
|/afkr counttime &lt;Tage&gt; [Spieler]|Zählt alle Zeiten in einem bestimmen Zeitraum.|
|/afkr counttimeperm &lt;Tage&gt; &lt;Permission&gt;|Zählt alle Spieler mit dieser Permission auf, farblich durch die aktive Spielzeit dargestellt und zeigt ihre Zeiten auf. Mit ClickEvent (/afkr counttime) und Hover ausgestattet. **Achtung! Befehl kann, wegen seinem Aufwand, nur gleichzeitig einmal ausgeführt werden. Solange dieser Befehl in der Ausführung ist, kann kein anderer diesen ausführen.**|
|/afkr getafk|Zeigt alle afk Spieler auf dem Netzwerk an.|
|/afkr gettime &lt;Tage&gt; [Spieler]|Summiert die Zeiten für die letzten Tage auf und zeigt diese an.|
|/afkr time &lt;Spieler&gt;|Zeigt die Gesamtwerte des Spielers an.|
|/afkr top|Zwischenbefehl|
|/afkr top onlinetime &lt;Seitenzahl&gt;|Zeigt die Topliste für aktive Spielzeit an, 10 Plätze pro Seite.|
|/afkr top alltime &lt;Seitenzahl&gt;|Zeigt die Topliste für gesamte Spielzeit an, 10 Plätze pro Seite.|
|/afkr top afktime &lt;Seitenzahl&gt;|Zeigt die Topliste für inaktive Spielzeit an, 10 Plätze pro Seite.|
|/afkr vacation [[Spielername] \oder/ &lt;&lt;MM.yyyy&gt; &lt;HH:mm&gt;&gt;]|Zeigt entweder an, ob man selbst oder der angegebene Spieler in Urlaub ist oder man setzt sich in den Urlaub. Beispiel: 05.04.2021 15:00 *In Worten der 5. April 2021 Fünfzehn Uhr*|
|/afk|Toggelt den Afk-Zustand.|