
## Abwägung der Systemarchitektur

Als permanentes Speichermedium haben wir uns für eine NoSQL-Datenbank entschieden; diese bieten eine hohe Flexibilität und Stabilität, auch bei großen Datenmengen. In Hinblick auf potenzielle zukünftige Entwicklungen des Systems war es für uns wichtig ein Datenbank-System zu nutzen, welches skalierbar ist, falls es benötigt wird. Entschieden haben wir uns für Firestore, welches NoSQL Server anbietet, die besonders für die Entwicklung von Anwendung geeignet sind die mit mobilen Endgeräten kommunizieren müssen. Da wir ebenfalls Firebase für unseren Server nutzen wollen, lässt sich hier die Kommunikation und Operation der beiden Komponenten einfacher gestalten.

![Abwägung der Systemarchitektur](img/architektur1.jpg)

Für uns kommt zusätzlich die Verwendung eines Servers infrage, der die Anfragen der Endgeräte an die Datenbank verarbeiten soll, sowie die Prozesse zwischen den Endgeräten verwaltet. Da wir in unserem System mit Profilen arbeiten und Nutzer authentifizieren möchten, muss eine zentrale Einheit, z. B. die Anmeldung, verwaltet werden. Die Datenbank selbst kann zudem nicht allein die Anfragen von mehreren Endgeräten bearbeiten und braucht deswegen einen Server, der die Daten abfragt und verständlich für das Betriebssystem der Nutzer bereitstellt.

Als Anbieter für Backend-Server-Lösungen möchten wir auf Firebase zurückgreifen, da ein Teil des Teams bereits Erfahrung mit dem Service hat, was uns die Einarbeitung erleichtert. Ein großer Vorteil für die Entwicklung ist die automatische Abwicklung zwischen Android Studio und Firebase, durch die wir keine zusätzlichen Skripte in HTML oder JavaScript schreiben müssen.


Als Endgeräte werden wir uns primär auf  mobile Android-Geräte fokussieren, da diese den größten Teil des Mobilen Markts ausmachen und wir so möglichst viele Personen mit der Implementierung erreichen können. Android Studio bietet uns zudem eine Entwicklungsumgebung mit welcher wir das System direkt auf virtuellen Umgebungen testen können, um Fehler früh erkennen zu können. Android Studio bietet Kompatibilität für Java oder Kotlin; dabei haben wir uns für Kotlin entschieden, da Kotlin eine neuere und performantere Programmiersprache ist, die für mobile Anwendungen optimiert ist. Zusätzlich erhalten wir als Team Erkenntnisse zur Sprache im Modul "Beautiful Code", welches Kotlin thematisiert.

## Abwägung der REST Architektur

Für unsere System-Architektur haben wir uns für eine REST Architektur entschieden. Zum einen haben wir im Team die Kompetenzen mit REST zu arbeiten, da wir dieses bereits im Studium kennengelernt haben. Dadurch können wir bei der Implementierung Zeit sparen, da nicht jedes Teammitglied erst REST erlernen muss. Ein großes Problem in Netzwerken ist, dass sowohl Software als auch Hardware nicht einheitlich sind. REST bietet hier standardmäßig eine Lösung, als Mittelsmann zu fungieren, um zwischen Systemen mit z. B. unterschiedlichen Programmiersprachen zu kommunizieren. Bei mobilen Endgeräten kann dies ein häufiges Problem sein, wenn zudem unterschiedlichen Versionen eines Betriebssystems miteinander kommunizieren müssen. Ein weiterer Grund für die Verwendung von REST ist die Skalierbarkeit dieser Architektur. Sollte in der Zukunft die Notwendigkeit bestehen das System zu erweitern oder während dem Prozess der Implementierung die Notwendigkeit auftauchen weitere externe Dienste/Systeme in Grow Up zu integrieren, kann dies mit REST ohne einen größeren Mehraufwand realisiert werden. REST ist ebenfalls State of The Art und es existieren Informationen und Ressourcen, die wir zur Unterstützung und bei Problemen hinzuziehen können.

![Abwägung der REST Architektur](img/architektur2.jpg)

## Risiken der Architektur

Bei der Konzeption der Architektur sind folgende Risiken aufgefallen, die sich negativ auf die Nutzung des Systems auswirken können oder die Nutzung gänzlich verhindern.

Hierzu zählen unter anderem:
* Veraltete Software auf den genutzten Endgeräten
* Serverausfall seitens des Systems
* Auftretende Fallbacks, die vom Team nicht korrekt bedient werden können aufgrund fehlender Kompetenzen
* Änderungen im Presenter, die nur teilweise oder gar nicht im View übernommen werden
* Interne Systeme, auf denen View,Presenter und Model laufen, fallen aus, aufgrund von Fehlern seitens der Hardware oder der Software
* Externe System, die zwischen Model und Presenter geschaltet sind, fallen aus
* Externe Systeme, die zwischen User und View geschaltet sind, fallen aus
