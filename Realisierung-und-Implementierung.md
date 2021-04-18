Um einen schnellen Einstieg in die Bearbeitung von Projekt II _Entwicklung_ zu gewährleisten wurden bereits eine Entscheidung zur Art der Implementierung getroffen und Anforderungen, in Form von User Stories als Issues im Backlog des GitHub Projekts hinterlegt:

> [Backlog](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/projects/1)

## Abwägung der System-Implementierung <a name="abwagungimplementierung"></a> 

Das System soll für mobile Geräte umgesetzt werden. Dabei fiel die Wahl auf eine Entwicklung für Geräte mit Android OS, da im Team ausschließlich Erfahrungen in der Entwicklung mit diesem Betriebssystem vorhanden sind. Erfahrungen zu der Entwicklung für iOS sind im Team nicht vorhanden, weswegen diese Option ausgeschlossen wurde.

Umgesetzt werden soll das System mittels Android Studio und der Programmiersprache Kotlin.

![Spezifikation](img/architekturspezi1.jpg)

Für den Aufbau der Implementierung wurden verschiedene Entwurfsmuster betrachtet. Darunter fallen die Muster MVC (Model View Controller) und MVP (Model View Presenter). Die Abwägung zu einem Stil wurde zwischen diesen beiden Mustern getroffen, da das MVC Framework zu einer verständlichen Schreibweise und übersichtlichen Ordnung von Code motiviert und einen Ausgangspunkt, Ideen in Code umzusetzen, darstellt.<sup>1</sup> MVP baut dagegen auf MVC auf und ermöglicht ein einfacheres Testen von Funktionen, da die View ausgegliedert werden kann.<sup>2</sup>

Entschieden haben wir uns für eine Architektur, die das MVP Entwurfsmuster umsetzen soll. Grundlegend für diese Entscheidungen waren die Aspekte, dass in MVP eine View lediglich dazu dient Inhalte darzustellen und Nutzeraktionen immer über den Presenter gehandhabt werden, wodurch der Einsatz des Musters für uns intuitiv wirkt, sowie die bessere Testbarkeit von Funktionen.

### Spezifikation anhand _Spezifischen GS zur Inspiration auswählen_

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

## Erläuterung zum Backlog <a name="backlog"></a> 

Im GitHub-Projekt wurde ein [Backlog](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/projects/1) angelegt, um die kollaborative Entwicklung des MVPs zu organisieren. Das Backlog wurde in mehrere Spalten unterteilt, die die Priorität oder den Status der, als Issues hinzugefügten, Anforderungen darstellen.

`New Issues`
Die erste Spalte "New Issues" enthält alle neuen Issues, die dem Backlog hinzugefügt werden. Aus dieser Spalte können die Issues in eine entsprechende andere Spalte verschoben werden; bei Bedarf wird die entsprechende Spalte durch eine Diskussion im Team ermittelt.

`Research`
In der Spalte "Research" befinden sich Issues, deren Bearbeitung mehr Informationen hinsichtlich Implementierung oder Umsetzung benötigen.

`Frontburner`
Die Spalten "Ice Box", "Backburner" und "Frontburner" enthalten Issues die keine weitere Arbeit benötigen und zur Umsetzung bereit sind. Die Bezeichnungen der Spalten wurden im Modul Design Sprint empfohlen und so von uns übernommen.

Gemäß der Metapher einer Restaurantküche befinden sich im "Frontburner" Issues, deren Bearbeitung am wichtigsten ist. Hier wurden Issues hinterlegt, deren Umsetzung einen Einstieg in die Implementierung bietet, wie zum Beispiel die Erstellung der _GrowSpace_ Klasse und die Funktion zur Betrachtung von _GrowSpace_ Objekten.

`Backburner`
Im "Backburner" befinden sich Issues, deren Bearbeitung zu Beginn nicht möglich oder erforderlich ist, da die notwendigen Abhängigkeiten und Zusammenhänge noch nicht bestehen. Hierzu gehört das Hinzufügen einer Pflanzenart zu einem _GrowSpace_. Bevor dieses Issues bearbeitet werden kann, müssen zuerst Pflanzenart mit ihren entsprechenden Informationen auf der Datenbank unseres Systems hinterlegt werden. 

`Ice Box`
In der Spalte "Ice Box" befinden sich schließlich Issues, deren Bearbeitung nicht-prioritär ist und erst in späteren Iterationen relevant werden. Hierzu gehören unter anderem Funktionen zur Markierung von Nutzern und _GrowSpaces_ oder die Moderation von Kommentaren durch Experten.

`Review`
Nachdem ein Issue bearbeitet wurde, wird es in die Spalte "Review" verschoben. Issues in dieser Spalte werden vom Team hinsichtlich der Erfüllung der Anforderung und der Implementierung untersucht und gegebenenfalls verbessert. Diese Spalte bietet besonders im Zusammenhang mit dem Modul "Beautiful Code" einen Mehrwert, indem dort erlernte Inhalte direkt angewendet und umgesetzt werden können.

`Done`
Nachdem ein Issue die Überprüfung durch das Team bestanden hat, wird es in die "Done" Spalte  verschoben. Issues in dieser Spalte gelten als erledigt und deren Inhalt ist ein funktionierender Teil des Systems.

Anzumerken ist, dass die Issues sind noch nicht vollständig ausgeschöpft sind. Nach Bedarf müssen unter Bezug auf das UML-Diagramm weitere Issues erstellt werden. Die Erläuterung der Labels befindet sich unter diesem [Link](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/labels).

***

<sup>1</sup> Vgl. Codeacademy: MVC Model, View, Controller, URL: https://www.codecademy.com/articles/mvc [Letzter Aufruf: 30.03.21]

<sup>2</sup> Vgl. Stack Overflow: What are MVP and MVC and what is the difference?, URL: https://stackoverflow.com/questions/2056/what-are-mvp-and-mvc-and-what-is-the-difference [Letzter Aufruf: 30.03.21]