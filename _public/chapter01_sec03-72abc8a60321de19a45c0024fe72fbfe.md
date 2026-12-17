---
authors:
  - name: Simone Gramsch
---

# 1.3 Termumformungen

In Kapitel 1.2 haben wir mit Rechengesetzen und Potenzgesetzen die Maße eines
A4-Blattes hergeleitet. Dort standen fast nur Produkte und Potenzen. Jetzt
schauen wir uns Terme an, in denen eine Summe quadriert wird oder eine Variable
im Nenner steht. Im Maschinenbau müssen wir Formeln ständig vereinfachen und
umstellen, bevor wir Zahlen einsetzen, etwa in der Festigkeitslehre oder bei
der Auslegung von Getrieben.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können mit den **binomischen Formeln** ausmultiplizieren und
  faktorisieren.
* [ ] Sie können Terme durch **Ausklammern** in Faktoren zerlegen.
* [ ] Sie können **Bruchterme** kürzen, auf einen **Hauptnenner** bringen und
  vereinfachen.
```

## Warum ist $(x+3)^2$ nicht $x^2 + 9$?

Es ist verlockend, beim Quadrieren einer Summe jeden Summanden einzeln zu
quadrieren und $(x+3)^2 = x^2 + 9$ zu schreiben. Wir testen das mit $x = 1$.
Links steht $(1+3)^2 = 16$, rechts $1^2 + 9 = 10$. Wie in Kapitel 1.1 genügt
ein einziges Gegenbeispiel, um die Gleichung zu widerlegen. *Aber wo bleiben
die fehlenden $6$?*

Wir schreiben das Quadrat als Produkt und wenden das Distributivgesetz aus
Kapitel 1.2 zweimal an:

\begin{align*}
(x+3)^2 &= (x+3) \cdot (x+3) = x \cdot (x+3) + 3 \cdot (x+3)\\
&= x^2 + 3x + 3x + 9 = x^2 + 6x + 9.
\end{align*}

Für $x = 1$ ergibt das $1 + 6 + 9 = 16$, wie es sein muss. Die fehlenden $6$
stecken im Summanden $6x$, der beim Ausmultiplizieren aus den beiden
Mischprodukten $3x$ entsteht. Er heißt deshalb **gemischter Term**.

Die Abbildung zeigt, woher der gemischte Term kommt. Ein Quadrat mit der
Seitenlänge $x + y$ hat die Fläche $(x+y)^2$. Teilen wir jede Seite in die
Abschnitte $x$ und $y$, zerfällt es in zwei Quadrate mit den Flächen $x^2$ und
$y^2$ und zwei Rechtecke mit je der Fläche $xy$. Wer nur $x^2 + y^2$ rechnet,
vergisst die beiden gelben Rechtecke.

```{figure} pics/binomische_formel_quadrat.svg
:name: fig_binomische_formel_quadrat
:width: 50%

Darstellung der Fläche $(x+y)^2$ als Summe von zwei Quadraten und zwei
Rechtecken.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Genauso können wir $(x-3)^2$ und $(x+3) \cdot (x-3)$ ausmultiplizieren. Beim
Quadrat der Differenz bekommt der gemischte Term ein Minuszeichen. Beim
Produkt aus Summe und Differenz entstehen die Mischprodukte $-3x$ und $+3x$.
Sie heben sich gegenseitig auf, und übrig bleiben nur die beiden Quadrate.
Diese drei Muster kommen so oft vor, dass sie eigene Namen haben.

```{admonition} Binomische Formeln
:class: note
Für alle reellen Zahlen $x$ und $y$ gelten die drei **binomischen Formeln**

\begin{align*}
(x+y)^2 &= x^2 + 2xy + y^2, \\
(x-y)^2 &= x^2 - 2xy + y^2, \\
(x+y) \cdot (x-y) &= x^2 - y^2.
\end{align*}
```

Mit $y = 3$ wird der gemischte Term zu $2 \cdot x \cdot 3 = 6x$, und wir
erhalten ohne Zwischenschritte

\begin{equation*}
(x+3)^2 = x^2 + 6x + 9 \qquad \text{und} \qquad (x+3) \cdot (x-3) = x^2 - 9.
\end{equation*}

Diese beiden Terme $x^2 + 6x + 9$ und $x^2 - 9$ begleiten uns durch das ganze
Kapitel. Zur Probe setzen wir wieder $x = 1$ ein. Für die erste Gleichung
haben wir das schon getan, für die zweite gilt $(1+3) \cdot (1-3) = 4 \cdot
(-2) = -8$ und $1 - 9 = -8$. Da die Formeln für alle reellen Zahlen gelten,
helfen sie sogar beim Kopfrechnen. Mit $x = 100$ wird aus der ersten Gleichung
$103^2 = 10000 + 600 + 9 = 10609$ und aus der zweiten
$103 \cdot 97 = 10000 - 9 = 9991$.

```{admonition} Stolperfalle: Quadrat einer Summe
:class: danger
$(x+y)^2$ ist nicht $x^2 + y^2$, und $(x-y)^2$ ist nicht $x^2 - y^2$. Der
gemischte Term $\pm 2xy$ gehört immer dazu. Für $x = 5$ und $y = 3$ ist
$(5-3)^2 = 4$, aber $5^2 - 3^2 = 16$.
```

```{dropdown} Video "Binomische Formeln" von MathePeter
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie wird aus einer Summe ein Produkt?

Bisher haben wir Produkte in Summen verwandelt. Oft brauchen wir den
umgekehrten Weg. *Warum sollten wir einen Term wie $x^2 + 3x$ überhaupt
umbauen?* Beide Summanden enthalten den Faktor $x$, denn
$x^2 + 3x = x \cdot x + 3 \cdot x$. Lesen wir das Distributivgesetz von rechts
nach links, können wir diesen Faktor vor eine Klammer ziehen:

\begin{equation*}
x^2 + 3x = x \cdot (x + 3).
\end{equation*}

Für $x = 2$ ist links $4 + 6 = 10$ und rechts $2 \cdot 5 = 10$. Der Nutzen
zeigt sich, wenn wir fragen, wann der Term null wird. An der Summe sehen wir
das nicht, am Produkt sofort: Ein Produkt ist genau dann null, wenn einer
seiner Faktoren null ist. Also ist $x^2 + 3x = 0$ genau für $x = 0$ und für
$x = -3$. Diesen Satz vom Nullprodukt nutzen wir in Kapitel 1.4 zum Lösen von
Gleichungen.

```{admonition} Was ist ... eine Faktorisierung?
:class: note
Einen Term als Produkt zu schreiben, heißt **Faktorisieren**. Das Ergebnis
heißt **Faktorisierung** des Terms. Zwei Werkzeuge helfen dabei.

* **Ausklammern**: Kommt ein Faktor $a$ in jedem Summanden vor, ziehen wir ihn
  vor die Klammer, $a \cdot b + a \cdot c = a \cdot (b + c)$.
* **Binomische Formeln rückwärts**: Wir erkennen
  $x^2 + 2xy + y^2 = (x+y)^2$, $x^2 - 2xy + y^2 = (x-y)^2$ und
  $x^2 - y^2 = (x+y) \cdot (x-y)$.
```

Wir faktorisieren unsere beiden Terme. Bei $x^2 + 6x + 9$ können wir nichts
ausklammern, denn der Summand $9$ enthält kein $x$. Wir suchen deshalb nach
einem binomischen Muster. Die Summanden $x^2$ und $9 = 3^2$ sind Quadrate, und
der gemischte Term passt, denn $2 \cdot x \cdot 3 = 6x$. Also ist
$x^2 + 6x + 9 = (x+3)^2$. Bei $x^2 - 9 = x^2 - 3^2$ steht eine Differenz von
zwei Quadraten, und die dritte binomische Formel liefert
$x^2 - 9 = (x+3) \cdot (x-3)$. Beide Faktorisierungen haben wir in umgekehrter
Richtung schon im ersten Abschnitt geprüft. Wichtig für den nächsten Abschnitt
ist, dass beide Terme den Faktor $x + 3$ enthalten.

Oft brauchen wir beide Werkzeuge nacheinander. Bei $2x^2 - 18$ klammern wir
zuerst die $2$ aus und erkennen dann die dritte binomische Formel:

\begin{equation*}
2x^2 - 18 = 2 \cdot (x^2 - 9) = 2 \cdot (x+3) \cdot (x-3).
\end{equation*}

Für $x = 1$ ergibt sich links $2 - 18 = -16$ und rechts
$2 \cdot 4 \cdot (-2) = -16$. Als Faustregel gilt deshalb: erst ausklammern,
dann nach binomischen Mustern suchen. *Und wenn das Muster nur fast passt, wie
bei $x^2 + 6x + 8$?* Dann schreiben wir den Term als $(x+3)^2 - 1$. Dieser
Kunstgriff heißt quadratische Ergänzung und ist der Schlüssel zum Lösen
quadratischer Gleichungen in Kapitel 1.4.

```{admonition} Stolperfalle: Minus ausklammern
:class: danger
Klammern wir ein Minuszeichen aus, drehen sich alle Vorzeichen in der Klammer
um. Es gilt $-x^2 + 3x = -x \cdot (x - 3)$ und nicht $-x \cdot (x + 3)$. Die
Probe mit $x = 1$ zeigt es: $-1 + 3 = 2$ und $-1 \cdot (1 - 3) = 2$, aber
$-1 \cdot (1 + 3) = -4$.
```

## Wie rechnen wir mit Brüchen, in denen $x$ steht?

Mit Zahlenbrüchen rechnen wir seit der Schule. Den Bruch $\frac{12}{18}$
kürzen wir, indem wir Zähler und Nenner als Produkte schreiben und den
gemeinsamen Faktor $6$ streichen, also
$\frac{12}{18} = \frac{2 \cdot 6}{3 \cdot 6} = \frac{2}{3}$. Um
$\frac{1}{4} + \frac{1}{6}$ zu addieren, erweitern wir beide Brüche auf einen
gemeinsamen Nenner. Am kleinsten ist $12$, und wir erhalten
$\frac{3}{12} + \frac{2}{12} = \frac{5}{12}$. Mit Variablen funktioniert beides
genauso, sobald wir Zähler und Nenner faktorisiert haben. Neu ist nur eine
Frage. *Was passiert, wenn der Nenner für bestimmte $x$ null wird?*

Betrachten wir den Bruch aus unseren beiden Termen,
$\frac{x^2 - 9}{x^2 + 6x + 9}$. Sein Nenner ist $(x+3)^2$ und wird für
$x = -3$ null. Durch null können wir nicht teilen, also hat der Bruch für
$x = -3$ keinen Wert. Wir müssen diesen Wert ausschließen.

```{admonition} Was ist ... ein Bruchterm?
:class: note
Ein **Bruchterm** ist ein Bruch, in dessen Nenner eine Variable vorkommt. Er
ist nur für die Werte der Variablen erklärt, für die der Nenner nicht null ist.
Diese Werte bilden den **Definitionsbereich** $D$ des Bruchterms.
```

Für unseren Bruchterm ist $D = \mathbb{R} \setminus \{-3\}$, eine
Differenzmenge wie in Kapitel 1.1. Für die Rechenregeln brauchen wir noch zwei
Begriffe. Zähler und Nenner mit demselben Faktor zu multiplizieren, heißt
**Erweitern**, durch einen gemeinsamen Faktor zu teilen, heißt **Kürzen**.

```{admonition} Kürzen und Hauptnenner
:class: note
Für Bruchterme gelten dieselben Regeln wie für Zahlenbrüche, solange kein
Nenner null wird.

* Kürzen: Zuerst faktorisieren wir Zähler und Nenner, dann streichen wir
  gemeinsame Faktoren, $\frac{a \cdot c}{b \cdot c} = \frac{a}{b}$ für
  $c \neq 0$.
* Addieren: Wir erweitern beide Brüche auf einen gemeinsamen Nenner, den
  **Hauptnenner**, und addieren die Zähler,
  $\frac{a}{b} + \frac{c}{d} = \frac{a \cdot d}{b \cdot d} + \frac{c \cdot
  b}{d \cdot b} = \frac{a \cdot d + c \cdot b}{b \cdot d}$. Haben die Nenner
  gemeinsame Faktoren, genügt ein kleinerer Hauptnenner, wie $12$ statt $24$
  bei $\frac{1}{4} + \frac{1}{6}$.
```

Unsere Faktorisierungen aus dem zweiten Abschnitt zahlen sich jetzt aus. Zähler
und Nenner enthalten den Faktor $x+3$, und für $x \neq -3$ dürfen wir ihn
kürzen:

\begin{equation*}
\frac{x^2 - 9}{x^2 + 6x + 9} = \frac{(x+3) \cdot (x-3)}{(x+3) \cdot (x+3)}
= \frac{x-3}{x+3}.
\end{equation*}

Zur Probe setzen wir $x = 1$ ein. Links steht
$\frac{1 - 9}{1 + 6 + 9} = \frac{-8}{16} = -\frac{1}{2}$, rechts
$\frac{1-3}{1+3} = \frac{-2}{4} = -\frac{1}{2}$. Der gekürzte Bruch ist
deutlich einfacher, und an ihm lesen wir sofort ab, dass er für $x = 3$ null
wird.

Nun addieren wir $\frac{1}{x-3} + \frac{1}{x+3}$ für $x \neq 3$ und
$x \neq -3$. Die Nenner haben keinen gemeinsamen Faktor, also nehmen wir ihr
Produkt als Hauptnenner. Nach der dritten binomischen Formel ist das wieder
einer unserer Terme, $(x-3) \cdot (x+3) = x^2 - 9$. Wir erweitern den ersten
Bruch mit $x + 3$ und den zweiten mit $x - 3$:

\begin{equation*}
\frac{1}{x-3} + \frac{1}{x+3}
= \frac{x+3}{(x-3) \cdot (x+3)} + \frac{x-3}{(x-3) \cdot (x+3)}
= \frac{x + 3 + x - 3}{x^2 - 9} = \frac{2x}{x^2 - 9}.
\end{equation*}

Im Zähler heben sich $+3$ und $-3$ auf, genau wie die Mischprodukte im ersten
Abschnitt. Die Probe mit $x = 1$ ergibt links
$\frac{1}{-2} + \frac{1}{4} = -\frac{1}{4}$ und rechts
$\frac{2}{1 - 9} = -\frac{1}{4}$.

```{admonition} Stolperfalle: Aus Summen kürzen
:class: danger
Kürzen dürfen wir nur Faktoren, niemals einzelne Summanden. Streichen wir in
$\frac{x^2 - 9}{x^2 + 6x + 9}$ einfach $x^2$, erhalten wir
$\frac{-9}{6x + 9}$. Für $x = 1$ ist das $-\frac{9}{15} = -0.6$ statt
$-0.5$. Ebenso ist $\frac{x+3}{3}$ nicht $x$, sondern $\frac{x}{3} + 1$.
```

## Zusammenfassung und Ausblick

Mit den binomischen Formeln haben wir $(x+3)^2$ und $(x+3) \cdot (x-3)$
ausmultipliziert. Durch Ausklammern und die binomischen Formeln rückwärts
haben wir die Terme $x^2 + 6x + 9$ und $x^2 - 9$ wieder in Produkte zerlegt.
Erst diese Produktform hat es uns erlaubt, den Bruchterm aus beiden Termen zu
kürzen und $x^2 - 9$ als Hauptnenner zu erkennen.

Im nächsten Kapitel lösen wir quadratische Gleichungen wie
$x^2 + 6x + 8 = 0$. Dabei brauchen wir die quadratische Ergänzung und den Satz
vom Nullprodukt, also genau die Faktorisierungen aus diesem Kapitel. *Was
passiert mit dem Bruchterm $\frac{x-3}{x+3}$, wenn $x$ sich dem
ausgeschlossenen Wert $-3$ nähert?* Diese Frage beantworten wir in Kapitel
7.1. Und in Kapitel 11.1 begegnet uns der Bruch
$\frac{(x+h)^2 - x^2}{h}$. Mit binomischer Formel, Ausklammern und Kürzen wird
er überraschend einfach, und genau darin steckt die Idee der Ableitung.
