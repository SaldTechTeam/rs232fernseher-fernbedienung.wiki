Das Kabel benötigt mindestens drei Adern für die Signalübertragung.

Optional kann eine weitere Ader für die Stromversorgung genutzt werden.

Es empfiehlt sich die Nutzung eines Cat5-Kabels oder eines 4 adrigen J-Y(ST)Y Kabels.

An beiden Enden des Kabels muss ein D-Sub Stecker/Buchse angebaut werden. Dabei kommt an das Ende für den Arduino der D-Sub Stecker und an das Ende für den Fernseher die D-Sub Buchse. Folgender Tabelle ist zu entnehmen welche Ader auf welchen Stecker/Buchsen Pin gehört.

| Ader | Seite Fernseher | Seite Arduino |
| :--- | :-------------: | :-----------: |
| 1 | Pin 2 | Pin 2 |
| 2 | Pin 3 | Pin 3 |
| 3 | Pin 5 & Powersource - | Pin 5 & Arduino GND |
| 4 | Powersource + | Arduino VCC |

**Achtung** die Stromversorgung sollte ausschließlich 5V &#x2393; liefern.