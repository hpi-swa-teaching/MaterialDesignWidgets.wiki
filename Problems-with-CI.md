Aktuell läuft die CI nicht, obwohl lokal alle Test durchlaufen - dabei schlägt der alphabetisch erste Pixel-Based-Test fehl, da die Schriftarten nicht korrekt importiert werden. Der Stand dazu ist folgender.

>"eure Änderungen sehen erst mal sehr gut aus. Ich glaube das einzige, das fehlt ist der passende Unterordner in **builds**. Eine erste Möglichkeit wäre, dass ihr die Installation der Schriften robuster macht und eben auch nach dem Ordner im Ordner darüber sucht (also sowohl neben dem Image als auch im Ordner darüber). Ich habe auch schon Fabio gefragt ob es eine Umgebungsvariable gibt die einem direkt den build Ordner gibt, da aber smalltalkCI an der Stelle eigentlich noch nicht richtig gelaufen ist, gibt es den Ordner wahrscheinlich zu dem Zeitpunkt noch gar nicht :/
>
>Ihr könnt ja mal die robustere Installation ausprobieren und ich melde mich sobald ich etwas Neues von Fabio höre."

Die CI erstellt außerdem vor dem Durchlaufen die Vergleichs-Strings neu, weshalb die Laufzeit so groß ist, das ist nur ein vorübergehender WorkAround, sodass zumindest der Rest funktioniert.

**Feel free to change.**
