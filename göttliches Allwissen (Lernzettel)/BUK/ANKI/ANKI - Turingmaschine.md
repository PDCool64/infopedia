TARGET DECK: BUK::Turingmaschine

Definition: **Turingmaschine** #flashcard
$T=(Q,\Sigma,\Gamma,B,q_{0},\overline{q},\delta)$ mit
- $Q$ als endliche Zustandsmenge
- $\Sigma$ als endliches Eingabealphabet
- $\Gamma \supset \Sigma$ als endliches Bandalphabet
- $B\in\Gamma\setminus\Sigma$ das Leerzeichen (Blank, $\square$)
- $q_{0}\in Q$ als Anfangszustand
- $\overline{q}\in Q$ als Endzustand
- $\delta:(Q\setminus\{ \overline{q} \})\times\Gamma \to Q\times \Gamma \times \{ R,L,N \}$
  als Zustandsübergangsfunktion
<!--ID: 1791889609148-->


Wann stoppt eine Turingmaschine? #flashcard
Genau dann, wenn sie den Endzustand $\overline{q}$ erreicht.
Eine TM kann _nicht_ blockieren; die Zustandsübergangsfunktion ist vollständig definiert.
<!--ID: 1791889609180-->


Wie ist das Ausgabewort $y\in\Sigma^{*}$ einer TM definiert? #flashcard
Vom Band ablesen:
- von inkl. der momentanen Kopfposition
- endet unmittelbar vor dem ersten Symbol aus $\Gamma\setminus\Sigma$ 
<!--ID: 1791889609210-->


Welche Ausgabewörter einer TM werden bei einen **Entscheidungsproblem** als Ja bzw. Nein interpretiert? #flashcard
- Ja = Ausgabewort beginnt mit $1$
- Nein = Ausgabewort beginnt nicht mit $1$
<!--ID: 1791889609244-->


Wann wird das Ausgabewort einer TM als undefiniert bezeichnet? #flashcard
Wenn die TM bei der Berechnung mit einer Eingabe nicht terminiert.
Wir schreiben für "undefiniert" das Symbol $\perp$ .
<!--ID: 1791889609252-->


Definiere den Speicherbedarf einer TM. #flashcard
Die Anzahl von Bandzellen, die während der Berechnung **besucht** werden.
<!--ID: 1791889609269-->


Wie kodiert die **Konfiguration** einer TM die Informationen? #flashcard
Eine Konfiguration ist ein String $\alpha q\beta \;,\;q\in Q\;,\;\alpha,\beta\in\Gamma^{*}$.
- Auf dem Band steht $\alpha\beta$ eingerahmt von Blanks
- der Zustand ist $q$
- Der Kopf steht über dem ersten Zeichen von $\beta$
Ein Ableitungsschritt wird durch $\vdash$ geschrieben.
<!--ID: 1791889609367-->


Was ist beim **polynomiellen** Laufzeitoverhead der Simulation einer RAM durch eine TM zu beachten? #flashcard
Der Overhead eine RAM durch eine TM zu simulieren ist nur polynomiell, wenn die RAM im **logarithmischen Kostenmaß** gemessen wird.
<!--ID: 1794310559058-->


Mit welchem Laufzeit-Overhead kann eine RAM eine TM simulieren, welche $t(n)$ Schritte benötigt? #flashcard
- uniformes Kostenmaß: $\mathcal{O}(t(n)+n)$
- logarithmisches Kostenmaß: $\mathcal{O}((t(n)+n)\log(t(n)+n))$
<!--ID: 1794310559069-->
