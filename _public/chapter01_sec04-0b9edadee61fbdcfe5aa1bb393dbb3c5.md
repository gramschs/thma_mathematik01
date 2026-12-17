---
authors:
  - name: Simone Gramsch
---

# 1.4 Quadratische Gleichungen

Im vorherigen Kapitel haben wir die Terme $x^2 + 6x + 9$ und $x^2 - 9$ mit den
binomischen Formeln faktorisiert. Offen geblieben ist die Gleichung
$x^2 + 6x + 8 = 0$, bei der kein binomisches Muster direkt passt. In diesem
Kapitel lernen wir Verfahren kennen, mit denen wir jede quadratische Gleichung
lösen können. Im Maschinenbau begegnen uns quadratische Gleichungen etwa beim
Bremsweg eines Fahrzeugs oder bei den Hauptspannungen in der Festigkeitslehre.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können **Termumformungen** und **Äquivalenzumformungen**
  unterscheiden und jeden Schritt eines Lösungswegs begründen.
* [ ] Sie können quadratische Gleichungen mit der **quadratischen Ergänzung**
  und der **abc-Formel** lösen.
* [ ] Sie können an der **Diskriminante** die Anzahl der reellen Lösungen
  ablesen.
* [ ] Sie können Gleichungen mit dem **Satz vom Nullprodukt** lösen.
* [ ] Sie können Gleichungen wie $x^4 - 6x^2 + 8 = 0$ durch **Substitution**
  lösen.
```

## Was ist die quadratische Ergänzung?

Wir versuchen es zuerst mit einer binomischen Formel. Der Term $x^2 + 6x + 8$
sieht fast so aus wie $x^2 + 6x + 9 = (x+3)^2$, ihm fehlt nur eine $1$. Wir
schreiben die $8$ deshalb als $9 - 1$ und fassen die ersten drei Summanden zu
einem Quadrat zusammen:

\begin{equation*}
x^2 + 6x + 8 = x^2 + 6x + 9 - 1 = (x+3)^2 - 1.
\end{equation*}

Aus der Gleichung $x^2 + 6x + 8 = 0$ wird damit $(x+3)^2 = 1$. *Welche Zahlen
ergeben quadriert $1$?* Das sind $1$ und $-1$, also muss $x + 3$ einer dieser
beiden Werte sein. Den ganzen Lösungsweg schreiben wir Zeile für Zeile auf.
Rechts hinter dem Strich notieren wir jeweils, welche Operation uns zur
nächsten Zeile führt:

\begin{align*}
& x^2 + 6x + 8 = 0 && \mid \text{quadratische Ergänzung}\\
\Rightarrow\quad & (x+3)^2 - 1 = 0 && \mid +1\\
\Rightarrow\quad & (x+3)^2 = 1 && \mid \text{Wurzel ziehen, beide Vorzeichen}\\
\Rightarrow\quad & x + 3 = 1 \;\text{ oder }\; x + 3 = -1 && \mid -3\\
\Rightarrow\quad & x = -2 \;\text{ oder }\; x = -4.
\end{align*}

Der Pfeil $\Rightarrow$ bedeutet: Erfüllt eine Zahl $x$ die obere Gleichung,
dann erfüllt sie auch die untere. Unterwegs geht also keine Lösung verloren.
In der Kette kommen zwei Arten von Schritten vor. In der ersten Zeile haben
wir nur den Term auf der linken Seite durch einen gleichen Term ersetzt. In
den übrigen Zeilen haben wir mit beiden Seiten der Gleichung dasselbe
gemacht.

```{admonition} Was ist ... eine Äquivalenzumformung?
:class: note
Bei einer **Termumformung** ersetzen wir einen Term durch einen gleichen Term,
etwa durch Ausmultiplizieren, Faktorisieren oder quadratische Ergänzung.
Zwischen den beiden Termen steht das Gleichheitszeichen.

Bei einer **Äquivalenzumformung** wenden wir auf beide Seiten einer Gleichung
dieselbe Operation an, ohne dass sich die Lösungen ändern. Erlaubt sind etwa

* auf beiden Seiten dieselbe Zahl addieren oder subtrahieren,
* beide Seiten mit derselben Zahl ungleich null multiplizieren oder durch sie
  teilen.

Zwischen zwei Gleichungen steht ein Pfeil, niemals ein Gleichheitszeichen.
```

In unserer Kette ist die quadratische Ergänzung eine Termumformung. Die
Addition von $1$, das Wurzelziehen mit beiden Vorzeichen und die Subtraktion
von $3$ sind Äquivalenzumformungen. Bei ihnen gilt sogar die Rückrichtung, und
$-2$ und $-4$ sind tatsächlich Lösungen. Trotzdem machen wir immer die Probe.
Sie deckt Rechenfehler auf und ist unverzichtbar, sobald ein Schritt keine
Äquivalenzumformung ist. Wir setzen beide Werte in die ursprüngliche
Gleichung ein:

\begin{align*}
x = -2:\quad & (-2)^2 + 6 \cdot (-2) + 8 = 4 - 12 + 8 = 0,\\
x = -4:\quad & (-4)^2 + 6 \cdot (-4) + 8 = 16 - 24 + 8 = 0.
\end{align*}

```{admonition} Stolperfalle: Gleichheitszeichen statt Pfeil
:class: danger
Oft werden die Schritte einfach mit Gleichheitszeichen aneinandergereiht:

\begin{equation*}
x^2 + 6x + 8 = 0 = (x+3)^2 = 1 = x + 3 = \pm 1.
\end{equation*}

Wörtlich gelesen behauptet diese Kette unter anderem $0 = 1$. Ebenso falsch
ist $x^2 + 6x + 8 \Rightarrow (x+3)^2 - 1$, denn zwei Terme sind keine
Aussagen, und aus einem Term folgt nichts. Das Gleichheitszeichen verbindet
Terme, der Pfeil verbindet Gleichungen.
```

Der entscheidende Schritt war, aus $x^2 + 6x$ ein vollständiges Quadrat zu
machen. Die Abbildung zeigt, wie das geht. Wir teilen $6x$ in zwei Rechtecke
mit den Seiten $x$ und $3$ und legen sie an das Quadrat $x^2$ an. Zum großen
Quadrat mit der Seitenlänge $x + 3$ fehlt dann nur noch die rote Ecke mit der
Fläche $3^2 = 9$. Diese Ecke ergänzen wir und ziehen sie gleich wieder ab,
damit sich der Wert des Terms nicht ändert.

```{figure} pics/quadratische_ergaenzung.svg
:name: fig_quadratische_ergaenzung
:width: 50%

Darstellung von $x^2 + 6x$ als Quadrat mit zwei angelegten Rechtecken, denen
zum Quadrat $(x+3)^2$ eine Ecke fehlt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Unsere Gleichung enthält die Variable $x$ im Quadrat, aber in keiner höheren
Potenz. Bringen wir alle Summanden auf eine Seite, bleibt auf der anderen Seite
die Null stehen. Solche Gleichungen bekommen einen eigenen Namen.

```{admonition} Was ist ... eine quadratische Gleichung?
:class: note
Eine **quadratische Gleichung** ist eine Gleichung der Form

\begin{equation*}
a x^2 + b x + c = 0
\end{equation*}

mit reellen Zahlen $a$, $b$, $c$ und $a \neq 0$. Die Zahlen $a$, $b$ und $c$
heißen **Koeffizienten** der Gleichung.
```

In unserer Gleichung $x^2 + 6x + 8 = 0$ sind die Koeffizienten $a = 1$,
$b = 6$ und $c = 8$. Die Bedingung $a \neq 0$ sorgt dafür, dass $x^2$
tatsächlich vorkommt. Ist $a$ nicht $1$, teilen wir die Gleichung zuerst durch
$a$. Das ist eine Äquivalenzumformung, denn wir teilen durch eine Zahl
ungleich null. So wird aus $2x^2 + 12x + 16 = 0$ wieder $x^2 + 6x + 8 = 0$, und
beide Gleichungen haben die Lösungen $-2$ und $-4$. Den Trick mit der fehlenden Ecke können wir nun für
jeden Koeffizienten vor $x$ formulieren.

```{admonition} Quadratische Ergänzung
:class: note
Für alle reellen Zahlen $x$ und $b$ gilt

\begin{equation*}
x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \left(\frac{b}{2}\right)^2.
\end{equation*}

Diese Umformung heißt **quadratische Ergänzung**. Wir halbieren den
Koeffizienten vor $x$, ergänzen sein Quadrat und ziehen es wieder ab.
```

Für unser Beispiel ist $b = 6$, die Hälfte davon $3$ und ihr Quadrat $9$. Die
Regel liefert $x^2 + 6x = (x+3)^2 - 9$, also

\begin{equation*}
x^2 + 6x + 8 = (x+3)^2 - 9 + 8 = (x+3)^2 - 1.
\end{equation*}

Das ist genau die Umformung vom Anfang des Abschnitts. Zur Probe
multiplizieren wir aus: $(x+3)^2 - 1 = x^2 + 6x + 9 - 1 = x^2 + 6x + 8$.

```{admonition} Stolperfalle: Die negative Lösung vergessen
:class: danger
Die Gleichung $(x+3)^2 = 1$ hat zwei Lösungen. Wer nur
$x + 3 = \sqrt{1} = 1$ rechnet, findet $x = -2$ und verliert $x = -4$. Zwar ist
$\sqrt{1}$ nur die positive Zahl $1$, aber auch $(-1)^2 = 1$. Richtig ist
deshalb $x + 3 = \pm 1$.
```

## Gibt es eine Formel für alle quadratischen Gleichungen?

Die quadratische Ergänzung funktioniert immer, ist aber bei krummen
Koeffizienten mühsam. *Können wir die Rechnung nicht ein für alle Mal
erledigen?* Dazu führen wir dieselben Schritte wie im ersten Abschnitt mit
Buchstaben statt mit Zahlen durch:

\begin{align*}
& ax^2 + bx + c = 0 && \mid :a, \text{ erlaubt wegen } a \neq 0\\
\Rightarrow\quad & x^2 + \frac{b}{a} \, x + \frac{c}{a} = 0 && \mid \text{quadratische Ergänzung}\\
\Rightarrow\quad & \left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a^2} + \frac{c}{a} = 0 && \mid + \frac{b^2}{4a^2} - \frac{c}{a}\\
\Rightarrow\quad & \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}.
\end{align*}

In der letzten Zeile haben wir die beiden Brüche auf der rechten Seite auf den
Hauptnenner $4a^2$ gebracht. Wie im ersten Abschnitt ziehen wir nun die Wurzel
und berücksichtigen beide Vorzeichen. Das geht allerdings nur, wenn der Term
$b^2 - 4ac$ unter der Wurzel nicht negativ ist. Die Wurzel aus $4a^2$ ist $2a$
oder $-2a$, je nach Vorzeichen von $a$. Weil wir ohnehin beide Vorzeichen
nehmen, spielt das keine Rolle:

\begin{align*}
& \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2} && \mid \text{Wurzel ziehen, nur für } b^2 - 4ac \geq 0\\
\Rightarrow\quad & x + \frac{b}{2a} = \pm \frac{\sqrt{b^2 - 4ac}}{2a} && \mid - \frac{b}{2a}\\
\Rightarrow\quad & x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
\end{align*}

Im letzten Schritt haben wir die beiden Brüche auf der rechten Seite zu einem
zusammengefasst.

```{admonition} abc-Formel
:class: note
Die quadratische Gleichung $ax^2 + bx + c = 0$ mit $a \neq 0$ und
$b^2 - 4ac \geq 0$ hat die Lösungen

\begin{equation*}
x_{1,2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
\end{equation*}

Das Pluszeichen liefert $x_1$, das Minuszeichen $x_2$.
```

Für $x^2 + 6x + 8 = 0$ setzen wir $a = 1$, $b = 6$ und $c = 8$ ein:

\begin{equation*}
x_{1,2} = \frac{-6 \pm \sqrt{36 - 32}}{2} = \frac{-6 \pm 2}{2}.
\end{equation*}

Mit dem Pluszeichen erhalten wir $x_1 = -2$, mit dem Minuszeichen
$x_2 = -4$. Das sind dieselben Lösungen wie im ersten Abschnitt, die Probe
haben wir dort schon gemacht.

*Was ändert sich, wenn wir die Konstante $8$ durch $9$ oder durch $10$
ersetzen?* Für $x^2 + 6x + 9 = 0$ steht unter der Wurzel $36 - 36 = 0$. Plus
und Minus liefern dann dasselbe Ergebnis $x = \frac{-6}{2} = -3$. Das passt,
denn $x^2 + 6x + 9 = (x+3)^2$ ist nur für $x = -3$ null. Für
$x^2 + 6x + 10 = 0$ steht unter der Wurzel $36 - 40 = -4$, und die abc-Formel
lässt sich nicht anwenden. Die quadratische Ergänzung zeigt, warum. Mit ihr
und der Subtraktion von $1$ wird aus $x^2 + 6x + 10 = 0$ die Gleichung
$(x+3)^2 = -1$, aber das Quadrat einer reellen Zahl ist nie negativ. Die Gleichung hat also keine reelle Lösung.

```{admonition} Was ist ... die Diskriminante?
:class: note
Der Term $D = b^2 - 4ac$ unter der Wurzel der abc-Formel heißt
**Diskriminante** der quadratischen Gleichung $ax^2 + bx + c = 0$. An ihrem
Vorzeichen lesen wir die Anzahl der reellen Lösungen ab.

* $D > 0$: zwei verschiedene Lösungen $x_1$ und $x_2$
* $D = 0$: genau eine Lösung $x = -\frac{b}{2a}$
* $D < 0$: keine reelle Lösung
```

Unsere drei Gleichungen decken alle drei Fälle ab. Für $x^2 + 6x + 8 = 0$ ist
$D = 4 > 0$, und wir haben die zwei Lösungen $-2$ und $-4$ gefunden. Für
$x^2 + 6x + 9 = 0$ ist $D = 0$ mit der einzigen Lösung
$-\frac{6}{2 \cdot 1} = -3$. Für $x^2 + 6x + 10 = 0$ ist $D = -4 < 0$, und es
gibt keine reelle Lösung. Es lohnt sich also, zuerst $D$ auszurechnen, bevor
wir die ganze Formel auswerten.

```{admonition} Stolperfalle: Negatives $b$
:class: danger
In $x^2 - 6x + 8 = 0$ ist $b = -6$. Dann ist $-b = 6$ und
$b^2 = (-6)^2 = 36$, nicht $-36$. Wir erhalten

\begin{equation*}
x_{1,2} = \frac{6 \pm \sqrt{36 - 32}}{2} = \frac{6 \pm 2}{2},
\end{equation*}

also $x_1 = 4$ und $x_2 = 2$. Die Probe bestätigt es: $16 - 24 + 8 = 0$ und
$4 - 12 + 8 = 0$. Negative Koeffizienten setzen wir deshalb immer in Klammern
ein.
```

## Wann geht es ohne abc-Formel?

Wir kennen jetzt die Lösungen $-2$ und $-4$ der Gleichung $x^2 + 6x + 8 = 0$.
*Steckt in ihnen vielleicht eine Faktorisierung des Terms?* Wir probieren das
Produkt $(x+2) \cdot (x+4)$ aus, dessen Faktoren genau für diese beiden Werte
null werden. Ausmultiplizieren ergibt

\begin{equation*}
(x+2) \cdot (x+4) = x^2 + 4x + 2x + 8 = x^2 + 6x + 8.
\end{equation*}

Hätten wir diese Faktorisierung vorher gekannt, hätten wir die Lösungen ohne
jede Formel ablesen können. Ein Produkt ist nämlich nur dann null, wenn einer
seiner Faktoren null ist. Diese Regel ist so nützlich, dass sie einen eigenen
Namen hat.

```{admonition} Satz vom Nullprodukt
:class: note
Für alle reellen Zahlen $p$ und $q$ gilt

\begin{equation*}
p \cdot q = 0 \quad \Leftrightarrow \quad p = 0 \;\text{ oder }\; q = 0.
\end{equation*}

Dieser Zusammenhang heißt **Satz vom Nullprodukt**. Er gilt nur, wenn auf
einer Seite der Gleichung die Null steht.
```

Besonders schnell hilft der Satz, wenn die Konstante $c$ fehlt. In
$x^2 + 6x = 0$ enthalten beide Summanden den Faktor $x$. Wir klammern ihn aus
und wenden dann den Satz vom Nullprodukt an:

\begin{align*}
& x^2 + 6x = 0 && \mid x \text{ ausklammern}\\
\Rightarrow\quad & x \cdot (x + 6) = 0 && \mid \text{Satz vom Nullprodukt, rechts steht } 0\\
\Rightarrow\quad & x = 0 \;\text{ oder }\; x + 6 = 0 && \mid -6\\
\Rightarrow\quad & x = 0 \;\text{ oder }\; x = -6.
\end{align*}

Die Probe ergibt $0 + 0 = 0$ und $36 - 36 = 0$. Genauso zerfällt
$x^2 - 9 = 0$ nach der dritten binomischen Formel in $(x+3) \cdot (x-3) = 0$
mit den Lösungen $-3$ und $3$.

```{admonition} Stolperfalle: Durch $x$ teilen
:class: danger
Es ist verlockend, $x^2 + 6x = 0$ durch $x$ zu teilen. Dann bleibt $x + 6 = 0$
übrig, und wir finden nur $x = -6$. Die Lösung $x = 0$ geht verloren. Der
Schritt $\mid :x$ ist nämlich keine Äquivalenzumformung, denn $x$ könnte null
sein, und durch null dürfen wir nicht teilen. Diesen Fehler findet auch die
Probe nicht, denn sie prüft nur die Lösungen, die wir gefunden haben. Statt
durch $x$ zu teilen, klammern wir $x$ aus.
```

Manchmal versteckt sich eine quadratische Gleichung in einer Gleichung mit
höheren Potenzen. In $x^4 - 6x^2 + 8 = 0$ kommt $x$ nur in den Potenzen $x^4$
und $x^2$ vor, und es gilt $x^4 = (x^2)^2$. Ersetzen wir $x^2$ durch eine neue
Variable $u$, entsteht eine quadratische Gleichung. Haben wir sie gelöst,
setzen wir wieder $x^2$ für $u$ ein:

\begin{align*}
& x^4 - 6x^2 + 8 = 0 && \mid x^2 \text{ durch } u \text{ ersetzen}\\
\Rightarrow\quad & u^2 - 6u + 8 = 0 && \mid \text{abc-Formel}\\
\Rightarrow\quad & u = 4 \;\text{ oder }\; u = 2 && \mid u \text{ durch } x^2 \text{ ersetzen}\\
\Rightarrow\quad & x^2 = 4 \;\text{ oder }\; x^2 = 2 && \mid \text{Wurzel ziehen, beide Vorzeichen}\\
\Rightarrow\quad & x = \pm 2 \;\text{ oder }\; x = \pm \sqrt{2}.
\end{align*}

Die Gleichung für $u$ kennen wir schon aus der Stolperfalle des zweiten
Abschnitts. Die Gleichung vierten Grades hat also vier Lösungen. Zur Probe setzen wir
$x = 2$ und $x = \sqrt{2}$ ein:

\begin{align*}
x = 2:\quad & 2^4 - 6 \cdot 2^2 + 8 = 16 - 24 + 8 = 0,\\
x = \sqrt{2}:\quad & (\sqrt{2})^4 - 6 \cdot (\sqrt{2})^2 + 8 = 4 - 12 + 8 = 0.
\end{align*}

Für $-2$ und $-\sqrt{2}$ ergibt sich dasselbe, weil nur gerade Potenzen
vorkommen.

```{admonition} Substitution
:class: note
Kommt die Variable $x$ nur in den Potenzen $x^4$ und $x^2$ vor, lösen wir die
Gleichung durch **Substitution** in drei Schritten.

* Wir ersetzen $x^2$ durch $u$ und erhalten eine quadratische Gleichung für
  $u$.
* Wir lösen diese Gleichung, etwa mit der abc-Formel.
* Für jede Lösung $u \geq 0$ liefert die Rücksubstitution $x^2 = u$ die
  Lösungen $x = \pm \sqrt{u}$. Eine Lösung $u < 0$ liefert kein reelles $x$.

Dieselbe Idee funktioniert immer, wenn in einer Gleichung ein Ausdruck einmal
einfach und einmal quadriert vorkommt. Wir ersetzen ihn durch $u$ und lösen
zuerst die quadratische Gleichung für $u$.
```

Der letzte Schritt ist wichtig, wie die Gleichung $x^4 + 6x^2 + 8 = 0$ zeigt.
Mit $u = x^2$ wird aus ihr $u^2 + 6u + 8 = 0$, also unsere Gleichung aus dem
ersten Abschnitt mit den Lösungen $u = -2$ und $u = -4$. Beide sind negativ,
und weder $x^2 = -2$ noch $x^2 = -4$ hat eine reelle Lösung. Die Gleichung
$x^4 + 6x^2 + 8 = 0$ ist also unlösbar, obwohl die Gleichung für $u$ zwei
Lösungen hat. Das sehen wir auch direkt, denn für jedes reelle $x$ ist
$x^4 + 6x^2 + 8$ mindestens $8$.

## Zusammenfassung und Ausblick

Die Gleichung $x^2 + 6x + 8 = 0$ haben wir auf drei Wegen gelöst: mit der
quadratischen Ergänzung, mit der abc-Formel und über die Faktorisierung
$(x+2) \cdot (x+4)$ mit dem Satz vom Nullprodukt. Die Diskriminante hat uns
gezeigt, dass $x^2 + 6x + 9 = 0$ nur eine und $x^2 + 6x + 10 = 0$ gar keine
reelle Lösung hat. Mit der Substitution $u = x^2$ haben wir Gleichungen vierten
Grades auf quadratische Gleichungen zurückgeführt. Jeden Schritt haben wir
begründet und dabei Termumformungen von Äquivalenzumformungen unterschieden.

*Und was passiert, wenn $x$ unter einer Wurzel steht, wie in
$\sqrt{x+6} = x$?* Quadrieren führt auch hier auf eine quadratische Gleichung.
Im nächsten Kapitel sehen wir, warum danach die Probe unverzichtbar ist.
