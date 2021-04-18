## Abwägung der Systemarchitektur

Als permanentes Speichermedium haben wir uns für eine NoSQL-Datenbank entschieden; diese bieten eine hohe Flexibilität und Stabilität, auch bei großen Datenmengen. In Hinblick auf potenzielle zukünftige Entwicklungen des Systems war es für uns wichtig ein Datenbank-System zu nutzen, welches skalierbar ist, falls es benötigt wird. Entschieden haben wir uns für Firestore, welches NoSQL Server anbietet, die besonders für die Entwicklung von Anwendung geeignet sind die mit mobilen Endgeräten kommunizieren müssen . Da wir ebenfalls Firebase für unseren Server nutzen wollen, lässt sich hier die Kommunikation und Operation der beiden Komponenten einfacher gestalten.



Für uns kommt zusätzlich die Verwendung eines Servers infrage, der die Anfragen der Endgeräte an die Datenbank verarbeiten soll, sowie die Prozesse zwischen den Endgeräten verwaltet. Da wir in unserem System mit Profilen arbeiten und Nutzer authentifizieren möchten, muss eine zentrale Einheit, z. B. die Anmeldung, verwaltet werden. Die Datenbank selbst kann zudem nicht allein die Anfragen von mehreren Endgeräten bearbeiten und braucht deswegen einen Server, der die Daten abfragt und verständlich für das Betriebssystem der Nutzer bereitstellt.

Als Anbieter für Backend-Server-Lösungen möchten wir auf Firebase zurückgreifen, da ein Teil des Teams bereits Erfahrung mit dem Service hat, was uns die Einarbeitung erleichtert. Ein großer Vorteil für die Entwicklung ist die automatische Abwicklung zwischen Android Studio und Firebase, durch die wir keine zusätzlichen Skripte in HTML oder JavaScript schreiben müssen.



Als Endgeräte werden wir uns primär auf  mobile Android-Geräte fokussieren, da diese den größten Teil des Mobilen Markts ausmachen und wir so möglichst viele Personen mit der Implementierung erreichen können. Android Studio bietet uns zudem eine Entwicklungsumgebung mit welcher wir das System direkt auf virtuellen Umgebungen testen können, um Fehler früh erkennen zu können. Android Studio bietet Kompatibilität für Java oder Kotlin; dabei haben wir uns für Kotlin entschieden, da Kotlin eine neuere und performantere Programmiersprache ist, die für mobile Anwendungen optimiert ist. Zusätzlich erhalten wir als Team Erkenntnisse zur Sprache im Modul "Beautiful Code", welches Kotlin thematisiert.