TARGET DECK: DATCOM::Sicherungsschicht

In welche zwei Teilschichten kann man die **Sicherungsschicht** auftrennen? #flashcard
- Logical Link Control
- Medium Access Controll
<!--ID: 1794149616211-->


Was übernimmt die Teilschicht "**Logical Link Control**" in der Sicherungsschicht? #flashcard
- Einführung von Protocol Data Units
	- Rahmenbildung
	- Blockerkennung
- Fehlererkennung und -behandlung
- Flusskontrolle
<!--ID: 1794149616216-->


Was Übernimmt die Teilschicht "**Medium Access Control**" in der Sicherungsschicht? #flashcard
- LAN-Topologien
- Geregelter / konkurrierender Zugriff
- Ethernet
<!--ID: 1794149616221-->


Welche zwei Kategorien bei der Erkennung von Start/Ende eines Rahmens gibt es? #flashcard
- implizite Codetransparenz: Payload muss nicht angepasst werden
- explizite Codetransparenz: Payload muss ggfs. angepasst werden
<!--ID: 1794149616225-->


Welche drei Verfahren zur Erkennung von Start/Ende eines Rahmens gibt es, die **implizite Codetransparenz**  nutzen: #flashcard
- Verwendung von Längenangaben
- Spezielle Kontrollzeichen auf Schicht 1 oder 2 (4B/5B auf Schicht 1, ASCII auf Schicht 2)
- Codeverletzung auf Schicht 1
<!--ID: 1794149616229-->


Welche drei Verfahren zur Erkennung von Start/Ende eines Rahmens gibt es, die **explizite Codetransparenz**  nutzen: #flashcard
- Character-Stuffing
- Bit-Stuffing
<!--ID: 1794149616233-->


Wie funktioniert **Character Stuffing**? #flashcard
- Ein Kontrollzeichen ist nur gültig, wenn davor ein DLE steht
- Falls das DLE in der Payload vorkommt, füge davor ein weiteres DLE ein
- Bei doppelten DLEs ignoriere das erste
Somit muss nurnoch ein einziges Symbol "DLE" behandelt werden.
<!--ID: 1794149616236-->


Wie funktioniert **Bit Stuffing** mit 01111110 als Blockbegrenzung? #flashcard
- Füge im Payload nach 5 aufeinanderfolgenden 1en eine 0 ein
- Der Empfänger entfernt jede 0 im Payload, die nach 5 aufeinanderfolgenden 1en kommt.
<!--ID: 1794149616240-->


Welche drei Arten an Bitfehlern treten oft auf: #flashcard
- Einzelbitfehler
- Fehlerbursts (Bündelfehler)
- Synchronisierungsfehler: alle Bits werden falsch abgetastet.
<!--ID: 1794149616244-->


Welche zwei Arten an Fehlerbehandlung in der Sicherungsschicht gibt es: #flashcard
- Reaktiv: Reagiere auf erkannte Fehler durch Neuübertragung: **Automatic Repeat Request (ARQ)**
- Proaktiv: Blöcke enthalten ausreichend Redundanz zur _Korrektur direkt beim Empfänger_. **Forward Error Correction (FEC), Error Correcting Codes**.
<!--ID: 1794149616247-->


Wie viele Fehler kann ein Code mit Hamming-Abstand $D$ erkennen? #flashcard
$t\leq D-1$ 
<!--ID: 1794149616252-->


Wie viele Fehler kann ein Code mit Hamming-Abstand $D$ korrigieren? #flashcard
$t\le \frac{D-1}{2}$
<!--ID: 1794149616255-->


Was bedeutet "gerade Parität" #flashcard
Der Block inkl. Paritätsbit soll am Ende eine gerade Anzahl an 1en haben.
<!--ID: 1794149616259-->


Was bedeutet "ungerade Parität" #flashcard
Der Block inkl. Paritätsbit soll am Ende eine ungerade Anzahl an 1en haben.
<!--ID: 1794149616263-->


Was prüft die Längsparität? #flashcard
Teile einen Bitstrom in Wörter $w_{1},\dots,w_{n}$.
Bilde von jedem $w_{i}$ einzeln die Parität.
<!--ID: 1794149616266-->


Was prüft die Querparität? #flashcard
Teile einen Bitstrom in Wörter $w_{1},\dots,w_{n}$.
Bilde die Parität der ersten Zeichen von $w_{1},\dots,w_{n}$.
Bilde die Parität der zweiten Zeichen von $w_{1},\dots,w_{n}$.
...
<!--ID: 1794149616270-->


Was ist die Kreuzparität? #flashcard
Man verwendet sowohl Längs- als auch Querparität gleichzeitig
<!--ID: 1794149616274-->


**CRC**: Wie viele 0en muss man anfügen bzw. wie viele Stellen hat der Rest? #flashcard
So viele wie der Grad des Polynoms durch das man teilt.
<!--ID: 1794149616278-->
