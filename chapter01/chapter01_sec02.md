---
authors:
  - name: Simone Gramsch
---

# 1.2 Reelle Zahlen

Im letzten Kapitel haben wir gesehen, dass Mengen ineinander liegen können wie
eine Bohrung in einer Platte. Jetzt schauen wir uns die wichtigsten Mengen der
Mathematik an, die Zahlenbereiche, und frischen dabei die Rechenregeln für
Potenzen und Wurzeln auf. Im Maschinenbau brauchen wir diese Werkzeuge ständig,
etwa bei Toleranzangaben in technischen Zeichnungen oder bei Einheiten wie
Mikrometer und Millimeter, die sich um den Faktor $10^3$ unterscheiden.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Zahlen in die **Zahlenbereiche** $\mathbb{N}$, $\mathbb{Z}$,
  $\mathbb{Q}$ und $\mathbb{R}$ einordnen.
* [ ] Sie können Terme mit **Kommutativgesetz**, **Assoziativgesetz** und
  **Distributivgesetz** umformen.
* [ ] Sie können die **Potenzgesetze** anwenden und Wurzeln als Potenzen
  schreiben.
* [ ] Sie können **Intervalle** angeben und auf der Zahlengeraden einzeichnen.
```

## Welche Zahlen stecken in einem Blatt Papier?

Ein Blatt DIN A4 kennen wir alle. *Aber warum ist es ausgerechnet 210 mm breit
und 297 mm lang?* Die Antwort steckt in der Norm DIN 476 von 1922, heute
international ISO 216. Der größte Bogen A0 hat im Idealfall genau 1 m² Fläche.
Halbieren wir ihn quer zur langen Seite, entsteht A1, halbieren wir A1, entsteht
A2, und so weiter. Ein A4-Blatt ist also ein viermal halbierter A0-Bogen. Wir
rechnen zunächst mit diesen idealen Maßen. Erst die Norm rundet sie auf ganze
Millimeter.

```{figure} pics/din_a_aufteilung.svg
:name: fig_din_a_aufteilung
:width: 80%

Darstellung der Aufteilung eines A0-Bogens in kleinere DIN-A-Formate.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die Formatnummern $0, 1, 2, 3, 4$ zählen, wie oft wir halbiert haben. Auch die
Anzahl der Blätter ist eine Zählzahl: Aus einem A0-Bogen erhalten wir 2 Blätter
A1, 4 Blätter A2 und 16 Blätter A4. DIN 476 kennt aber auch Formate, die größer
sind als A0, nämlich 2A0 mit 2 m² und 4A0 mit 4 m². Zählen wir die
Formatnummer rückwärts weiter, erhält 2A0 die Nummer ${-1}$ und 4A0 die Nummer
${-2}$. Negative Nummern stehen hier für Verdoppeln statt Halbieren.

Teilen wir die Länge eines A4-Blattes durch seine Breite, erhalten wir sein
Seitenverhältnis:

\begin{equation*}
\frac{297}{210} = \frac{99}{70} = 1.4\overline{142857}.
\end{equation*}

Der Strich markiert die Periode, die Ziffernfolge $142857$ wiederholt sich
endlos. Das ist typisch für Brüche: Ihre Dezimaldarstellung bricht ab oder wird
periodisch.

*Warum aber gerade dieses Verhältnis?* Es soll sich beim Halbieren nicht
ändern. Hat ein Blatt die kurze Seite $b$ und die lange Seite $a$, so hat die
Hälfte die kurze Seite $\frac{a}{2}$ und die lange Seite $b$. Gleiches
Verhältnis bedeutet

\begin{equation*}
\frac{a}{b} = \frac{b}{a/2}
\quad\Leftrightarrow\quad a^2 = 2b^2
\quad\Leftrightarrow\quad \frac{a}{b} = \sqrt{2}.
\end{equation*}

Die Äquivalenzpfeile sagen, dass jede Umformung in beide
Richtungen gilt (wir dürfen das, weil $a$ und $b$ positiv sind). Das ideale
Seitenverhältnis ist also $\sqrt{2} = 1.41421356\ldots$ Diese Zahl lässt sich
nicht als Bruch schreiben, ihre Nachkommastellen brechen nie ab und werden nie
periodisch. Die Norm rundet die Seiten auf ganze Millimeter und landet so beim
Bruch $\frac{99}{70}$, der erst in der fünften Nachkommastelle von $\sqrt{2}$
abweicht.

```{admonition} Was sind ... die Zahlenbereiche?
:class: note
* Die **natürlichen Zahlen** sind $\mathbb{N} = \{0, 1, 2, 3, \ldots\}$. In
  diesem Skript gehört die $0$ dazu.
* Die **ganzen Zahlen** sind $\mathbb{Z} = \{\ldots, -2, -1, 0, 1, 2, \ldots\}$.
* Die **rationalen Zahlen** sind die Brüche
  \begin{equation*}
  \mathbb{Q} = \left\{\frac{p}{q} \;\middle|\; p, q \in \mathbb{Z},\ q \neq 0\right\}.
  \end{equation*}
* Die **reellen Zahlen** $\mathbb{R}$ umfassen alle Punkte der Zahlengeraden.
  Reelle Zahlen, die nicht rational sind, heißen **irrational**.

Es gilt $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq
\mathbb{R}$.
```

Für unser Papier heißt das: Die Formatnummer ${4}$ von A4 liegt in $\mathbb{N}$.
Die Nummer ${-1}$ von 2A0 liegt in $\mathbb{Z}$, aber nicht in $\mathbb{N}$. Das
Seitenverhältnis $\frac{99}{70}$ liegt in $\mathbb{Q}$, aber nicht in
$\mathbb{Z}$, und $\sqrt{2}$ liegt in der Differenzmenge
$\mathbb{R} \setminus \mathbb{Q}$. Jede Teilmengenbeziehung ist eine
Implikation: Ist eine Zahl natürlich, dann ist sie auch ganz, rational und
reell.

```{dropdown} Video "Wichtige Mengen I" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/GBdeyJy7iKA"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie rechnen wir mit Potenzen und Wurzeln?

Bevor wir die Maße von A4 ausrechnen, halten wir fest, welche Umformungen
erlaubt sind. Zwei A5-Blätter nebeneinander ergeben ein A4-Blatt. Hat A4 die
Seiten $a$ und $b$, so hat jedes A5-Blatt die Seiten $b$ und $\frac{a}{2}$. Für
die Fläche beider A5-Blätter zusammen gilt

\begin{equation*}
b \cdot \frac{a}{2} + b \cdot \frac{a}{2}
= b \cdot \left(\frac{a}{2} + \frac{a}{2}\right)
= b \cdot a
= a \cdot b.
\end{equation*}

```{admonition} Rechengesetze
:class: note
Für alle reellen Zahlen $a$, $b$, $c$ gelten

* das **Kommutativgesetz**: $a + b = b + a$ und $a \cdot b = b \cdot a$,
* das **Assoziativgesetz**: $(a + b) + c = a + (b + c)$ und
  $(a \cdot b) \cdot c = a \cdot (b \cdot c)$,
* das **Distributivgesetz**: $a \cdot (b + c) = a \cdot b + a \cdot c$.
```

Oben haben wir $b$ mit dem Distributivgesetz ausgeklammert und im letzten
Schritt mit dem Kommutativgesetz $b \cdot a = a \cdot b$ vertauscht. Heraus
kommt die Fläche von A4, wie es sein muss. Das Assoziativgesetz erlaubt uns,
lange Produkte ohne Klammern zu schreiben: Jedes Halbieren halbiert die
Fläche, also hat A4 die Fläche

\begin{equation*}
1~\text{m}^2 \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{1}{2}
= \frac{1}{2^4}~\text{m}^2 = \frac{1}{16}~\text{m}^2.
\end{equation*}

Allgemein hat A$n$ die Fläche $\frac{1}{2^n}$ m². *Und 2A0 mit der Nummer
${-1}$?* Dann müsste $\frac{1}{2^{-1}} = 2$ herauskommen. Das passt, sobald wir
negative Exponenten so erklären, dass $2^{-n} = \frac{1}{2^n}$ gilt. Dann hat
A$n$ die Fläche $2^{-n}$ m², und zwar für jede ganze Zahl $n$.

```{admonition} Potenzen und Potenzgesetze
:class: note
Für eine reelle Zahl $a$ und $n \in \mathbb{N}$ ist die **Potenz** $a^n$ das
Produkt aus $n$ Faktoren $a$. Wir setzen $a^0 = 1$ und für $a \neq 0$ auch
$a^{-n} = \frac{1}{a^n}$. Dabei heißt $a$ **Basis** und $n$ **Exponent**. Für
reelle Zahlen $a, b \neq 0$ und ganzzahlige Exponenten $m$, $n$ gelten die
**Potenzgesetze**

\begin{equation*}
a^m \cdot a^n = a^{m+n}, \qquad
\frac{a^m}{a^n} = a^{m-n}, \qquad
\left(a^m\right)^n = a^{m \cdot n}, \qquad
a^n \cdot b^n = (a \cdot b)^n.
\end{equation*}
```

Wir prüfen die Flächenformel $2^{-n}$ m²: A0 hat $2^0 = 1$ m², A4 hat
$2^{-4} = \frac{1}{16}$ m², 2A0 hat $2^{1} = 2$ m² und 4A0 hat $2^2 = 4$ m².
Alle Werte stimmen. Auch dass zwei A5-Blätter ein A4-Blatt ergeben, folgt aus
dem ersten Potenzgesetz: $2^{-5} + 2^{-5} = 2^1 \cdot 2^{-5} = 2^{-4}$.

```{admonition} Stolperfalle: Negativer Exponent heißt nicht negative Zahl
:class: danger
${2^{-4}}$ ist nicht ${-16}$, sondern $\frac{1}{16}$. Ein negativer Exponent
bedeutet „Kehrwert“. Weil die Basis ${2}$ positiv ist, bleibt auch das Ergebnis
positiv. Kein Blatt hat eine negative Fläche.
```

Nun zu den Seitenlängen von A0. Ist $b$ die kurze Seite, so ist die lange Seite
$\sqrt{2} \cdot b$. Aus der Fläche $\sqrt{2} \cdot b^2 = 1$ folgt
$b^2 = \frac{1}{\sqrt{2}}$. Um $b$ zu bestimmen, müssen wir aus einer Wurzel
noch einmal die Wurzel ziehen. Das gelingt elegant, wenn wir Wurzeln als
Potenzen schreiben. Die Zahl $\sqrt{2}$ ist die positive Zahl, deren Quadrat
$2$ ist. Für $2^{1/2}$ liefert das dritte Potenzgesetz
$\left(2^{1/2}\right)^2 = 2^1 = 2$. Also ist $\sqrt{2} = 2^{1/2}$.

```{admonition} Wurzeln als Potenzen
:class: note
Für $a \geq 0$ und $n \in \mathbb{N}$, $n \geq 2$, ist die **$n$-te Wurzel**
$\sqrt[n]{a}$ die nichtnegative Zahl, deren $n$-te Potenz $a$ ergibt. Wir
schreiben $\sqrt[n]{a} = a^{1/n}$. Für $a > 0$ und $m \in \mathbb{Z}$ gilt

\begin{equation*}
\sqrt[n]{a^m} = a^{m/n}.
\end{equation*}

Für $a, b > 0$ gelten die Potenzgesetze auch für rationale Exponenten.
```

Damit wird aus $b^2 = \frac{1}{\sqrt{2}} = 2^{-1/2}$ sofort

\begin{align*}
\text{kurze Seite:}\quad & b = \left(2^{-1/2}\right)^{1/2} = 2^{-1/4}~\text{m},\\
\text{lange Seite:}\quad & \sqrt{2} \cdot b = 2^{1/2} \cdot 2^{-1/4}
= 2^{1/4}~\text{m}.
\end{align*}

Der Taschenrechner liefert $2^{1/4} \approx 1.1892$, also misst A0 etwa
$1189$ mm mal $841$ mm, genau wie in der Abbildung. Beim Halbieren wird die
alte kurze Seite $2^{-1/4}$ m zur neuen langen Seite, und die halbe lange
Seite wird zur neuen kurzen Seite:

\begin{equation*}
\frac{1}{2} \cdot 2^{1/4} = 2^{-3/4}~\text{m}.
\end{equation*}

Beide Seiten sind damit um den Faktor $2^{-1/2}$ geschrumpft, denn

\begin{equation*}
2^{-1/4} = 2^{1/4} \cdot 2^{-1/2} \qquad \text{und} \qquad
2^{-3/4} = 2^{-1/4} \cdot 2^{-1/2}.
\end{equation*}

Nach viermaligem Halbieren erhalten wir für A4

\begin{align*}
\text{kurze Seite:}\quad & 2^{-1/4} \cdot \left(2^{-1/2}\right)^4
= 2^{-1/4} \cdot 2^{-2} = 2^{-9/4}~\text{m} \approx 0.2102~\text{m},\\
\text{lange Seite:}\quad & 2^{1/4} \cdot \left(2^{-1/2}\right)^4
= 2^{1/4} \cdot 2^{-2} = 2^{-7/4}~\text{m} \approx 0.2973~\text{m}.
\end{align*}

Gerundet sind das $210$ mm und $297$ mm, die Maße aus der Norm. Zur Probe
rechnen wir Fläche und Seitenverhältnis mit den Potenzgesetzen nach:

\begin{align*}
\text{Fläche:}\quad & 2^{-9/4} \cdot 2^{-7/4} = 2^{-16/4}
= 2^{-4}~\text{m}^2,\\
\text{Seitenverhältnis:}\quad & \frac{2^{-7/4}}{2^{-9/4}} = 2^{2/4} = \sqrt{2}.
\end{align*}

Beides stimmt.

## Wie genau ist 210 mm?

Ein gekauftes A4-Blatt ist nie exakt 210 mm breit, und die ideale Breite von
$210.22$ mm lässt sich ohnehin nicht genau herstellen. Die Norm erlaubt
deshalb eine Toleranz von $\pm 2$ mm. Zulässig ist jede Breite $x$ mit
$208 \leq x \leq 212$. In der Mengensprache ist das die Menge
$\{x \in \mathbb{R} \mid 208 \leq x \leq 212\}$. Solche lückenlosen Abschnitte
der Zahlengeraden kommen so oft vor, dass sie eine eigene Kurzschreibweise
haben: $[208, 212]$.

Die Toleranz hängt allerdings von der Länge ab. Für Maße bis 150 mm sind es
$\pm 1.5$ mm, für Maße über 150 mm bis 600 mm sind es $\pm 2$ mm, darüber
$\pm 3$ mm. *Zu welchem Bereich gehört ein Maß von genau 150 mm?* „Bis 150 mm“
schließt die $150$ ein, „über 150 mm“ schließt sie aus. An den Grenzen kommt
es also darauf an, ob der Randpunkt dazugehört. In der Abbildung markieren wir
das mit Punkten. Ein ausgefüllter Punkt bedeutet, dass der Randpunkt
dazugehört, ein nicht ausgefüllter Punkt, dass er fehlt. Bei $150$ ist der
Punkt des blauen Bereichs ausgefüllt, der des roten nicht.

```{figure} pics/toleranzbereiche_zahlengerade.svg
:name: fig_toleranzbereiche_zahlengerade
:width: 100%

Darstellung der drei Toleranzbereiche für Papiermaße als Intervalle auf der
Zahlengeraden.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

```{admonition} Was ist ... ein Intervall?
:class: note
Für reelle Zahlen $a < b$ heißt

* $[a, b] = \{x \in \mathbb{R} \mid a \leq x \leq b\}$ **abgeschlossenes
  Intervall**,
* $(a, b) = \{x \in \mathbb{R} \mid a < x < b\}$ **offenes Intervall**,
* $[a, b)$ und $(a, b]$ **halboffenes Intervall**, je nachdem, welcher
  Randpunkt dazugehört.

Ist eine Seite unbeschränkt, schreiben wir etwa
$(a, \infty) = \{x \in \mathbb{R} \mid x > a\}$ oder
$(-\infty, b] = \{x \in \mathbb{R} \mid x \leq b\}$. Eine eckige Klammer
bedeutet, dass der Randpunkt dazugehört, eine runde, dass er fehlt. Bei
$\infty$ steht immer eine runde Klammer, denn $\infty$ ist keine Zahl.
Statt $(a, b)$ ist auch $]a, b[$ üblich.
```

Die drei Toleranzbereiche sind damit die Intervalle $(0, 150]$, $(150, 600]$
und $(600, \infty)$. Die Breite von A4 liegt mit $210 \in (150, 600]$ im
mittleren Bereich, das zulässige Intervall ist also $[208, 212]$. Die ideale
Breite erfüllt $208 \leq 210.22 \leq 212$ und liegt darin. Spannender ist A5:
Die Norm legt die kurze Seite mit $148$ mm fest, weil sie die Hälfte von
$297$ mm, also $148.5$ mm, abrundet. Wegen $148 \in (0, 150]$ gilt hier
$\pm 1.5$ mm, zulässig ist also $[146.5, 149.5]$. Die ideale Seite
$2^{-11/4}$ m $\approx 148.65$ mm liegt ebenfalls darin.

Ungenau ist übrigens nicht nur das Papier. *Wie genau ist eigentlich der
Taschenrechner, mit dem wir $2^{1/4}$ berechnet haben?* Er zeigt
$1.189207115$, also nur eine Näherung mit zehn Stellen. Die Fläche von A4
erscheint als $6.25 \cdot 10^{-2}$ m².

```{admonition} Was ist ... die Gleitkommadarstellung?
:class: note
In der **Gleitkommadarstellung** schreiben wir eine Zahl ungleich null als
$m \cdot 10^e$ mit einer **Mantisse** $m$, für die $1 \leq |m| < 10$ gilt, und
einem ganzzahligen **Exponenten** $e$.
```

Da ein Rechner nur endlich viele Stellen der Mantisse speichert, ist jede
angezeigte Zahl rational, und $2^{1/4}$ kennt er nur als
$1.189207115 \cdot 10^0$. Der Rundungsfehler ist aber millionenfach kleiner
als die Toleranz von einigen Millimetern.

## Zusammenfassung und Ausblick

Im DIN-A-Format stecken alle vier Zahlenbereiche: natürliche Formatnummern,
ganzzahlige Nummern für 2A0 und 4A0, das rationale Verhältnis
$\frac{99}{70}$ und das irrationale Ideal $\sqrt{2}$. Mit Rechengesetzen und
Potenzgesetzen haben wir aus „A0 hat 1 m²“ und „Halbieren erhält die Form“ die
Maße $210$ mm mal $297$ mm hergeleitet. Mit Intervallen haben wir beschrieben,
wie genau diese Maße sein müssen.

Für die DIN-A-Maße kamen wir mit Rechen- und Potenzgesetzen aus. *Was tun
wir, wenn eine Summe quadriert wird oder eine Variable im Nenner steht?* Dafür
brauchen wir binomische Formeln, Ausklammern und Bruchterme, die Werkzeuge des
nächsten Kapitels.
