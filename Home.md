## 1 Einleitung Betriebssysteme (Kapitel 2)

The Crux of the Problem: Wie und warum virtualisiert das Betriebssystem seine Ressourcen.

### 1.1 von Neumann

Das von Neumann Modell beschreibt die Grundlagen eines Computersystems. Ein Prozessor holt sich Instruktionen vom Speicher, entschlüsselt sie und führt sie anschliessend aus. Wenn er fertig ist geht der Prozessor zur nächsten Instruktion, bis das Programm Fertig ist.

### 1.2 Was macht ein Betriebssystem?

Das Ziel ist es das System so Benutzerfreundlich wie möglich zu machen. Das mehrere Programme gleichzeitg laufen können, Programme Speicher teilen können und diese auch mit anderen Geräten interagieren können. Dieses Konstrukt nennt man Betriebssystem. Der hauptsächliche Weg wie das OS das umsetzt wird virtualisierung genannt. Da es die Ressourcen (CPU, Speicher etc.) verwaltet, ist das OS auch als Ressourcen Manager bekannt.

### 1.3 Virtualisierung

Das OS nimmt die physikalische Ressource wie beispielsweise den Prozessor, Speicher oder Laufwerke und transformiert sie in eine generische, leichter nutzbare virtuelle Form. Deswegen wird das OS manchmal auch virtuelle Maschine genannt.

### 1.4 Standard Bibliothek

Damit Benutzer dem OS Anweisungen geben können, stellt es interfaces (APIs) zur verfügung. Es exportiert hunderte von "system calls". Die Ansammlung dieser calls wird auch Die Standard Biliothek genannt.

### 1.5 System Calls

Der Unterschied zwischen einer Prozdedur und einem System Call ist, das letzteres die Kontrolle an das OS weitergibt und das hardware privilege level auf Kernel mode ändert. Normale Programme laufen nur mit User Mode Berechtigung. System calls werden durch eine spezielle hardware Instruktion names "trap" aufgerufen. Die Hardware gibt die Kontrolle weiter an einen vom OS initialisierten "trap handler". Wenn das OS die Anfrage bearbeitet hat, wird die Kontrolle über eine "return-from-trap" instruktion wieder dem User gegeben.

### 1.6 Virtueller Adressraum

Manchmal auch einfach Adressraum genannt, ist "Die Abstraktion des physischen Speichers"- Mächtel. Für jeden Prozess sieht es aus als gehöre ihm allein der gesamte Physikalische Speicher. Das OS mapped virtuellen Speicher auf den Physikalischen. 

### 1.7 Multiprogramming

Ist die fähigkeit auf einem Computer, mehrere Programme gleichezeitig auszuführen und nicht jedes Programm einzeln laufen zu lassen. Dies erlaubt es zum Beispiel ein weiteres Programm zu starten während ein anderes gerade auf I/O wartet.

## 2 Der Prozess (Kaptitel 4)

The Crux of the Problem: Wie stellt man die Illusion mehrerer CPUs zur Verfügung?

### 2.1 Was ist ein Prozess?

Ein Prozess ist ein laufendes Programm. Das OS wechselt ständig zwischen Prozessen hin und her um die Illusion zu erzeugen das es mehrere CPUs gleichzeitig geben würde. Die Grundlegende Technik heisst **time sharing**.

### 2.2 Policy vs Mechansims

Ein Mechanismus ist die technische Umsetzung der vorliegenden Regeln (Policy). Im Betriebssystem ist ein solcher Mechanismus der **context switch**. Gesteuert wird er von der Scheduling policy welche entscheidet wann ein solcher context switch statt finden soll.

### 2.3 Machine state

Der **machine state** ist zusammengesetzt aus dem was ein Programm lesen oder updaten kann während es läuft. Ein wichtiger Teil des machine state welcher bestandteil eines Prozesses ist, ist der Adressraum. Ein weiter Teil sind die Register. Spezielle Register die für den aktuellen state wichtig sind, ist Beispielsweise der **program counter** oder auch instruction pointer genannt und der stack- und zugehörige framepointer. Ein weiterer bestandteil ist eine liste von dateien die gerade offen sind.

### 2.4 Prozess API

* **Create**: Eine Methode um neue Prozesse zu erzeugen. Im vergleich zu frühen Betriebssystemen, laden neue ihre Programmdaten **lazily**, also erst bei gebrauch.

* **Destroy**: Wenn Prozesse nicht selbstständig schliessen kann es nützlich sein sie zum beenden zu zwingen.

* **Wait**: Dieses Interface macht es möglich Prozesse anzuhalten.

* **Miscellaneous Control**: Andere Methoden erlauben es zum Beispiel Prozesse nur eine gewisse dauer schlafen zu legen.

* **Status**: Normalerweise gibt es auch Interfaces welche Inforamtionen über einen bestimmten Prozess zurückgeben. 

### 2.5 Prozess zustände

* **Running**: Der Prozess läuft gerade auf dem Prozessor.

* **Ready**: Der Prozess ist bereit zu laufen wurde aber noch nicht gescheduled.

* **Blocked**: Der Prozess ist blockiert, zum Beispiel wartet er gerade auf I/O und signalisiert so das ein anderer Prozess laufen kann. Hier ist der nächste Schritt Ready. Ein Prozess kann nie vom zustand Ready in den Zustand Blocked versetzt werden.

### 2.6 Prozessliste

Diese enthält Informationen über alle Prozess im System. Jeder Eintrag befindet sich im sogenannten **process control block (PCB)**. Eine Struktur welche die Inforamtionen eines bestimmten Prozesses enthält.

### 2.7 Homework: The Process

Simulator: "process-run-py". Erlaubt es einem den Status eines Prozesses zu beobachten. Entwerder nutzt er gerade die CPU oder I/O.

```bash
./process-run.py -l 4:100,1:0
```

Dieser Befehl würde zwei Prozesse starten, einen der zu 100 prozent die CPU verwendet und einen der nur I/O verwendet. Die Ausgabe sähe so aus:

```bash
Time     PID: 0     PID: 1        CPU        IOs 
  1     RUN:cpu      READY          1            
  2     RUN:cpu      READY          1            
  3     RUN:cpu      READY          1            
  4     RUN:cpu      READY          1            
  5        DONE     RUN:io          1            
  6        DONE    WAITING                     1 
  7        DONE    WAITING                     1 
  8        DONE    WAITING                     1 
  9        DONE    WAITING                     1 
 10*       DONE       DONE 
 ```	

 Da noch keine Flags gesetzt sind, läuft zuerst Prozess 1 und dann Prozess 2 obwohl beide gleichzeitig ausgeführt werden könnten.

Wann die Prozesse wechseln lässt sich mit dem -S Flag steuern:

 * **SWITCH_ON_IO**: Sobald ein I/O Vorgang auftritt kommt der nächste Prozess drann.

 * **SWITCH_ON_END**: Sobald der Prozess fertig ist, kommt der nächste dran.

 Was passiert wenn ein I/O Vorgang beendet ist lässt sich mit dem -I Flag steuern:

 * **IO_RUN_LATER**: Der Prozess wartet bis ein anderer Prozess fertig ist.

 * **IO_RUN_IMMEDIATE**: Sobald die I/O fertig ist, bekommt der Prozess sofort wieder CPU Zeit.


## 3 Scheduler (Kaptiel 7)

### 3.1 Scheduling Metriken

$$T_{turnaround}=T_{completion} - T_{arrival}$$

* $T_{turnaround}$ ist die Dauer bis ein Prozess fertig gelaufen ist.

* $T_{completion}$ ist die Zeit an welcher ein Prozess fertig geworden ist.

* $T_{arrival}$ ist die Ankuftszeit eines Prozesses.

Die Turnaroundzeit ist eine Performance Metrik und kann oft mit der Fairnessmetrik in Konflikt stehen.

### 3.2 Algorithmen

#### 3.2.1 First In, First Out (FIFO)

Wer zu erst kommt, wird zuerst bedient. Das hat den Nachteil, das sehr kurze Prozesse auf einen langen warten müssen. Nennt man auch den **convoy effect**.

#### 3.2.2 Shortest Job First (SJF)


