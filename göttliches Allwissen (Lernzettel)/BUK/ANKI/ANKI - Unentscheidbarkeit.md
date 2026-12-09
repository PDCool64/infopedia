TARGET DECK: BUK::Unentscheidbarkeit

Definiere die Diagonalsprache $D$ #flashcard
$D:=\{ w\in \{ 0,1 \}^{*} \mid w=w_{i}\;\land\;M_{i}\text{ akzeptiert }w_{i}\text{ NICHT} \}$
<!--ID: 1794310558864-->


Definiere das Halteproblem $H$ #flashcard
$H:=\{ \langle M \rangle w\mid M\text{ hält auf }w\text{ an} \}$
<!--ID: 1794310558874-->


Definiere den Satz von Rice #flashcard
Sei $\mathcal{R}$ die Menge der von TMn berechenbaren partiellen Funktionen also
$$
\mathcal{R}:=\{ f\mid f:\{ 0,1 \}^{*}\to \{ 0,1 \}^{*}\cup \{ \perp \}\text{ und }f\text{ wird durch eine TM berechnet} \}
$$
Es sei $S\subset \mathcal{R}$  mit $\emptyset\neq S \neq \mathcal{R}$.
Dann ist die Sprache
$$
L(S):=\{ \langle M \rangle \mid M\text{ berechnet eine Funktion aus }S \}
$$
unentscheidbar.
<!--ID: 1794310558885-->


Welche Abschlusseigenschaften gelten bei entscheidbaren Sprachen? #flashcard
Die Vereinigung, der Schnitt sowie das Komplement entscheidbarer Sprachen sind entscheidbar.
<!--ID: 1794310558896-->


Definiere $M$ **entscheidet** $L$. #flashcard
- **$M$ terminiert auf allen Eingaben**
- $M$ akzeptiert alle $w\in L$
- $M$ verwirft alle $w\not\in L$
<!--ID: 1794310558907-->


Definiere $M$ **erkennt** $L$. #flashcard
- $w\in L\implies$ $M$ akzeptiert $w$
- $w\not\in L\implies$ $M$ verwirft $w$ oder terminiert nicht.
<!--ID: 1794310558919-->



Welche Begriffe bzgl. semi-Entscheidbarkeit sind äquivalent? #flashcard
$\exists$ TM, die $L$ **erkennt** = $L$ semi-entscheidbar = $L$ rekursiv aufzählbar
<!--ID: 1794310558930-->


Welche Abschlusseigenschaften gelten bei semi-entscheidbaren Sprachen? #flashcard
Vereinigung und Schnitt
<!--ID: 1794310558941-->


Worunter sind semi-entscheidbare Sprachen **nicht** abgeschlossen? #flashcard
Komplement
<!--ID: 1794310558951-->


In welche 4 Kategorien bzgl. Entscheidbarkeit fällt jede Sprache $L$? #flashcard
1. $L$ entscheidbar, $L$ und $\overline{L}$ rekursiv aufzählbar
2. $L$ unentscheidbar, $L$ rekursiv aufzählbar aber $\overline{L}$ nicht
3. $L$ unentscheidbar, $\overline{L}$ rekursiv aufzählbar aber $L$ nicht
4. $L$ unentscheidbar, weder $L$ noch $\overline{L}$ rekursiv aufzählbar
<!--ID: 1794310558961-->


 4 Kategorien bzgl. Entscheidbarkeit: Halteproblem $H$ #flashcard
- unentscheidbar, rekursiv aufzählbar
<!--ID: 1794310558981-->


4 Kategorien bzgl.  Entscheidbarkeit: Diagonalsprache $D$ #flashcard
- unentscheidbar, **Komplement der Diagonalsprache** rekursiv aufzählbar
<!--ID: 1794310558994-->


4 Kategorien bzgl. Entscheidbarkeit: $\varepsilon$-Halteproblem $H_{\varepsilon}$ #flashcard
- unentscheidbar, rekursiv aufzählbar
<!--ID: 1794310559001-->


4 Kategorien bzgl. Entscheidbarkeit: totales Halteproblem $H_{\text{tot}}$ #flashcard
- unentscheidbar, weder $H_{\text{tot}}$ noch $\overline{H_{\text{tot}}}$ rekursiv aufzählbar
<!--ID: 1794310559007-->


4 Kategorien bzgl. Entscheidbarkeit: PCP  #flashcard
- unentscheidbar, rekursiv aufzählbar
<!--ID: 1794310559014-->


4 Kategorien bzgl. Entscheidbarkeit: MPCP  #flashcard
- unentscheidbar, rekursiv aufzählbar
<!--ID: 1794310559022-->


4 Kategorien bzgl. Entscheidbarkeit: Dioph (multivariate ganzzahlige Polynome)  #flashcard
- unentscheidbar, rekursiv aufzählbar
<!--ID: 1794310559029-->


Definiere: $L_{1}$ ist auf $L_{2}$ reduzierbar: $L_{1}\le L_{2}$. #flashcard
Es existiert eine berechenbare Funktion $f:\Sigma^{*}\to\Sigma^{*}$, sodass für alle $x\in\Sigma^{*}$ gilt:
- $x\in L_{1}\iff f(x)\in L_{2}$
Also:
- rechne Eingabe $x$ für $L_{1}$ in Eingabe $f(x)$ für $L_{2}$ um
- (übernehme die Entscheidung einer TM für $L_{2}$ als Entscheidung für $L_{1}$)
<!--ID: 1794310559037-->


Wie ist bei der Reduktion $L_{1}\le L_{2}$ der Zusammenhang zur **Unterprogrammtechnik**?  #flashcard
- $L_{1}$ ist einfacher oder gleich $L_{2}$
- Man kann einen Entscheider für $L_{2}$ als Unterprogramm nutzen um $L_{1}$ zu entscheiden
- Verwende, dass $L_{1}$ nicht entscheidbar ist, um zu zeigen das $L_{2}$ dies auch nicht ist
<!--ID: 1794310559046-->

Reduktionen:  $A\le B$ und $A$ unentscheidbar. 
Was folgt für $B$? #flashcard
$B$ ist unentscheidbar.
<!--ID: 1796814266568-->


Reduktionen: $A\le B$ und $B$ entscheidbar.
Was folgt für $A$? #flashcard
$A$ ist entscheidbar.
<!--ID: 1796814266575-->


Reduktionen:  $A\le B$ und $B$ rekursiv aufzählbar. 
Was folgt für $A$? #flashcard
$A$ ist rekursiv aufzählbar.
<!--ID: 1796814266581-->


Reduktionen:  $A\le B$ und $A$  _nicht_ rekursiv aufzählbar. 
Was folgt für $B$? #flashcard
$B$ ist _nicht_ rekursiv aufzählbar.
<!--ID: 1796814266589-->


Eine Sprache $A$ sei unentscheidbar aber rekursiv aufzählbar.
Was gilt für $\overline{A}$ ? #flashcard
$\overline{A}$ ist _nicht_ rekursiv aufzählbar.
<!--ID: 1796814266601-->


Eine Sprache $A$ und ihr Komplement $\overline{A}$ seien rekursiv aufzählbar.
Was gilt für $A$ noch? #flashcard
$A$ ist dann entscheidbar.
<!--ID: 1796814266607-->


Reduktionen:
Was folgt aus $A\le B$ für die Komplemente? #flashcard
$\overline{A}\le \overline{B}$ (direkt mit der selben Reduktionsfunktion).
<!--ID: 1796814266617-->

