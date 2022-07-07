#1 Einleitung Betriebssysteme (Kapitel 2)

The Crux of the Problem: Wie und warum virtualisiert das Betriebssystem seine Ressourcen.

## 1.1 von Neumann

Das von Neumann Modell beschreibt die Grundlagen eines Computersystems. Ein Prozessor holt sich Instruktionen vom Speicher, entschlüsselt sie und führt sie anschliessend aus. Wenn er fertig ist geht der Prozessor zur nächsten Instruktion, bis das Programm Fertig ist.

## 1.2 Was macht ein Betriebssystem?

Das Ziel ist es das System so Benutzerfreundlich wie möglich zu machen. Das mehrere Programme gleichzeitg laufen können, Programme Speicher teilen können und diese auch mit anderen Geräten interagieren können. Dieses Konstrukt nennt man Betriebssystem. Der hauptsächliche Weg wie das OS das umsetzt wird virtualisierung genannt. Da es die Ressourcen (CPU, Speicher etc.) verwaltet, ist das OS auch als Ressourcen Manager bekannt.

## 1.3 Virtualisierung

Das OS nimmt die physikalische Ressource wie beispielsweise den Prozessor, Speicher oder Laufwerke und transformiert sie in eine generische, leichter nutzbare virtuelle Form. Deswegen wird das OS manchmal auch virtuelle Maschine genannt.

## 1.4 Standard Bibliothek

Damit Benutzer dem OS Anweisungen geben können, stellt es interfaces (APIs) zur verfügung. Es exportiert hunderte von "system calls". Die Ansammlung dieser calls wird auch Die Standard Biliothek genannt.

## 1.5 System Calls

Der Unterschied zwischen einer Prozdedur und einem System Call ist, das letzteres die Kontrolle an das OS weitergibt und das hardware privilege level auf Kernel mode ändert. Normale Programme laufen nur mit User Mode Berechtigung. System calls werden durch eine spezielle hardware Instruktion names "trap" aufgerufen. Die Hardware gibt die Kontrolle weiter an einen vom OS initialisierten "trap handler". Wenn das OS die Anfrage bearbeitet hat, wird die Kontrolle über eine "return-from-trap" instruktion wieder dem User gegeben.

## 1.6 Virtueller Adressraum

Manchmal auch einfach Adressraum genannt, ist "Die Abstraktion des physischen Speichers"- Mächtel. Für jeden Prozess sieht es aus als gehöre ihm allein der gesamte Physikalische Speicher. Das OS mapped virtuellen Speicher auf den Physikalischen. 

## 1.7 Multiprogramming

Ist die fähigkeit auf einem Computer, mehrere Programme gleichezeitig auszuführen und nicht jedes Programm einzeln laufen zu lassen. Dies erlaubt es zum Beispiel ein weiteres Programm zu starten während ein anderes gerade auf I/O wartet.



