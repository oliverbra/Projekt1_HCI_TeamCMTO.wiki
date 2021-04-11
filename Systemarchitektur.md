## Abwägung der Systemarchitektur

Das System soll für mobile Geräte umgesetzt werden. Dabei fiel die Wahl auf eine Entwicklung für Geräte mit Android OS, da im Team ausschließlich Erfahrungen in der Entwicklung mit diesem Betriebssystem vorhanden sind. Erfahrungen zu der Entwicklung für iOS sind im Team nicht vorhanden, weswegen diese Option ausgeschlossen wurde.

Umgesetzt werden soll das System mittels Android Studios und der Programmiersprache Kotlin.

Für den Aufbau der Architektur wurden verschiedene Entwurfsmuster betrachtet. Darunter fallen die Muster MVC (Model View Controller) und MVP (Model View Presenter). Die Abwägung zu einem Architekturstil wurde zwischen diesen beiden Mustern getroffen, da das MVC Framework zu einer verständlichen Schreibweise und übersichtlichen Ordnung von Code motiviert und einen Ausgangspunkt, Ideen in Code umzusetzen, darstellt.<sup>1</sup> MVP baut dagegen auf MVC auf und ermöglicht ein einfacheres Testen von Funktionen, da die View ausgegliedert werden kann.<sup>2</sup>

Entschieden haben wir uns für eine Architektur, die das MVP Entwurfsmuster umsetzen soll. Grundlegend für diese Entscheidungen waren die Aspekte, dass in MVP eine View lediglich dazu dient Inhalte darzustellen und Nutzeraktionen immer über den Presenter gehandhabt werden, wodurch der Einsatz des Musters für uns intuitiv wirkt, sowie die bessere Testbarkeit von Funktionen.

## Spezifikation

***

<sup>1</sup> Vgl. Codeacademy: MVC Model, View, Controller, URL: https://www.codecademy.com/articles/mvc [Letzter Aufruf: 30.03.21]

<sup>2</sup> Vgl. Stack Overflow: What are MVP and MVC and what is the difference?, URL: https://stackoverflow.com/questions/2056/what-are-mvp-and-mvc-and-what-is-the-difference [Letzter Aufruf: 30.03.21]