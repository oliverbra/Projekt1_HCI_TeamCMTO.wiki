Um einen schnellen Einstieg in die Bearbeitung von Projekt II _Entwicklung_ zu gewährleisten wurden bereits eine Entscheidung zur Art der Implementierung getroffen und Anforderungen, in Form von User Stories als Issues im Backlog des GitHub Projekts hinterlegt:

> [Backlog](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/projects/1)

## Abwägung der Systemarchitektur

Das System soll für mobile Geräte umgesetzt werden. Dabei fiel die Wahl auf eine Entwicklung für Geräte mit Android OS, da im Team ausschließlich Erfahrungen in der Entwicklung mit diesem Betriebssystem vorhanden sind. Erfahrungen zu der Entwicklung für iOS sind im Team nicht vorhanden, weswegen diese Option ausgeschlossen wurde.

Umgesetzt werden soll das System mittels Android Studio und der Programmiersprache Kotlin.

![Spezifikation](img/architekturspezi1.jpg)

Für den Aufbau der Implementierung wurden verschiedene Entwurfsmuster betrachtet. Darunter fallen die Muster MVC (Model View Controller) und MVP (Model View Presenter). Die Abwägung zu einem Stil wurde zwischen diesen beiden Mustern getroffen, da das MVC Framework zu einer verständlichen Schreibweise und übersichtlichen Ordnung von Code motiviert und einen Ausgangspunkt, Ideen in Code umzusetzen, darstellt.<sup>1</sup> MVP baut dagegen auf MVC auf und ermöglicht ein einfacheres Testen von Funktionen, da die View ausgegliedert werden kann.<sup>2</sup>

Entschieden haben wir uns für eine Architektur, die das MVP Entwurfsmuster umsetzen soll. Grundlegend für diese Entscheidungen waren die Aspekte, dass in MVP eine View lediglich dazu dient Inhalte darzustellen und Nutzeraktionen immer über den Presenter gehandhabt werden, wodurch der Einsatz des Musters für uns intuitiv wirkt, sowie die bessere Testbarkeit von Funktionen.

## Spezifikation anhand _Spezifischen GS zur Inspiration auswählen_

Beispiel: Spezifischen GS zur Inspiration auswählen 

![Spezifikation](img/architekturspezi2.jpg)

Initial situation: User is on main page

1. User clicks on filter menu
1. View forwards user interaction to Presenter
1. Presenter updates View to filter menu
1. User sees filter menu
1. User selects GS category "Balkon"
1. User selects "Nur Experten GS"
1. User clicks on apply filter
1. View forwards user selection and interaction to presenter
1. Presenter updates Model
1. Model sends acknowledgment to Presenter
1. Presenter updates view back to main page
1. User sees main page
1. User clicks on "Inspirieren"
1. View forwards user interaction to Presenter
1. Presenter requests a random GS fitting to the made selection from the Model
1. Model sends a GS fitting to the selection to the Presenter
1. Presenter updates View with said GS
1. User sees a fitting GS as inspiration

***

<sup>1</sup> Vgl. Codeacademy: MVC Model, View, Controller, URL: https://www.codecademy.com/articles/mvc [Letzter Aufruf: 30.03.21]

<sup>2</sup> Vgl. Stack Overflow: What are MVP and MVC and what is the difference?, URL: https://stackoverflow.com/questions/2056/what-are-mvp-and-mvc-and-what-is-the-difference [Letzter Aufruf: 30.03.21]