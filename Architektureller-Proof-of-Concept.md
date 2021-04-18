
> Für jedes Attribut einer Klasse werden die get() und set() Methoden sowie jegliche Listenfunktionen vorrausgesetzt und daher nicht expilizit im UML-Klassendiagramm dargestellt. Weitere Funktionen wurden aus den Actions der [Task Object Tabelle](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/blob/main/Projekt%201/task%20objects%2C%20attributes%20and%20actions.jpg) abgeleitet.

Das UML-Klassendiagramm stellt die Klassen, deren Attribute und Funktionen, sowie die Beziehungen zwischen den Klassen dar. Somit dient es als Implementierungsgrundlage für das Projekt II. Im Folgenden werden Anpassungen in Betracht auf das [Content Model](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/Content-Model) und die relevantesten Entscheidungen zur Gestaltung des UML-Klassendiagramms erläutert.

![UML](img/uml.jpg) <a name="uml"></a> 


### Informative Attribute eines GrowSpace

Im Content Model wurden die Eigenschaften eines GS zur verbesserten Übersicht und Differenzierung in individuelle und realitätsnahe Informationen unterteilt. Um Redundanzen zu vermeiden, ist diese objektorientierte Unterteilung im UML-Klassendiagramm in dieser Form nicht mehr vorhanden, dient aber des Weiteren zur Spezifizierung der Attribute eines GS. Die Attribute der Klasse GrowSpace wurden anhand des [UML-Klassendiagramms der Domänensicht](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/Darstellung-der-Anwendungsdom%C3%A4ne#umldomane) und den [Nutzungsanforderungen](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/Nutzungsanforderungen) spezifiziert:

Die Attribute _name_, _goal_, _description_ und _problems_ stellen hierbei die individualisierbaren Informationen dar. Realitätsnahe Informationen umfassen _category_, _picture_, _size_, _location_, _soilCondition_ und _environmentalCondition_.


### Generalisierung (_Plant_, _Insect_):_Species_

Bereits im Content Model wurde ersichtlich, dass Pflanzen- und Insektenarten eine Teilmenge gleicher Attribute haben. Daher wird eine Generalisierung der Klassen _Plant_ und _Insect_ zu der Eltern-Klasse _Species_ realisiert.



### Generalisierung _Expert_:_User_

Wie bereits bei den [Erfordernissen](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/Erfordernisse) und der [Stakeholdermap](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/Stakeholderanalyse#stakeholdermap) ausgearbeitet wurde, ist ein Experte ebenfalls ein Hobbygärtner bzw. User. Daher erbt die Klasse _Expert_ von der Eltern-Klasse _User_ und erweitert diese um Attribute, wie das _expertMark_, und Funktionen, wie beispielsweise _recommendGS()_.

### Generalisierung _ExpertComment_:_Comment_

Eine weitere Generalisierung besteht bei den Klassen _Comment_ und _ExpertcCmment_. Zum einen wird dadurch die Klasse _Comment_ um einen Experten als Autor für die Klasse _ExpertComment_ erweitert. Zum anderen kann dadurch realisiert werden, dass lediglich die Klasse _Expert_ in der Lage ist einen Kommentar außerhalb einer Bewertung (Klasse _Review_) zu schreiben. Dadurch soll angestrebt werden, dass möglichst qualitativ hochwertige Tipps, Hilfestellungen und Anregungen in den Kommentaren eines _GrowSpaces_ zu finden sind.



### Klasse _Mark_

Da wir im Content Model verschiedene Markierungen identifiziert haben, haben wir uns dazu entschlossen diese in einer Klasse _Mark_ zusammenzufassen. Die verfügbaren Instanzen der Klasse _Mark_ werden in einer Datenbank hinterlegt und anhand des Attributs _scope_ einem passendem Objekt zu geordnet.

### Klasse _Review_: _calculateRating()_

Die Klasse _Review_ hat das Attribut _rating_. Dieses wird durch die Funktion _calculateRating()_ anhand einer Addition und Division berechnet: 
`SUMME(Werte aller Bewertungskriterien) : Anzahl der Bewertungskriterien`

### Klasse _Review_: _criteria list_

Eine _Review_ kann mehrere Bewertungskriterien haben. Diese sind nicht von Anfang an für einen _User_ verfügbar, sondern erweitern sich mit dem steigenden Wissenstand.