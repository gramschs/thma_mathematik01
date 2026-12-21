---
authors:
  - name: Simone Gramsch
---

# 1.6 Ungleichungen

Im vorherigen Kapitel haben wir die beiden Zahlen gefunden, die auf der
Zahlengeraden von der $1$ genau den Abstand $2$ haben. Jetzt fragen wir nach
allen Zahlen, deren Abstand höchstens $2$ ist, und statt einzelner Lösungen
erhalten wir ein ganzes Intervall. Im Maschinenbau steht eine solche Bedingung
hinter jedem Festigkeitsnachweis: Die Spannung in einem Bauteil darf einen
zulässigen Wert nicht überschreiten.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können **lineare Ungleichungen** lösen und die **Lösungsmenge** als
  Intervall angeben.
* [ ] Sie können $|x - a| < r$ als **Intervall** schreiben.
* [ ] Sie können **quadratische Ungleichungen** über **Nullstellen** und
  Vorzeichen lösen.
```

## Wann dreht sich das Ungleichheitszeichen um?

Wir suchen alle reellen Zahlen $x$, für die $2x + 3 \leq 9$ gilt. Durch
Ausprobieren finden wir schnell einige. Für $x = 0$ steht links $3$, für
$x = 1$ steht dort $5$, und beides ist höchstens $9$. Für $x = 5$ erhalten wir
dagegen $13$, das ist zu groß. *Wie finden wir alle passenden Zahlen auf
einmal?* Wir formen um wie bei einer Gleichung:

\begin{align*}
& 2x + 3 \leq 9 && \mid -3\\
\Leftrightarrow\quad & 2x \leq 6 && \mid :2\\
\Leftrightarrow\quad & x \leq 3.
\end{align*}

Alle Zahlen bis einschließlich $3$ sind Lösungen. Das sind unendlich viele, und
wir können nicht mit jeder einzelnen die Probe machen. Deshalb steht hier der
Doppelpfeil $\Leftrightarrow$. Er sagt, dass jeder Schritt auch rückwärts gilt.
Von oben nach unten geht dann keine Lösung verloren, und von unten nach oben
kommt keine falsche hinzu.

```{admonition} Was ist ... eine Ungleichung?
:class: note
Eine **Ungleichung** vergleicht zwei Terme mit einem der Zeichen $<$, $\leq$,
$>$ oder $\geq$. Die Menge aller Zahlen, die eine Ungleichung oder eine
Gleichung erfüllen, heißt **Lösungsmenge** und wird mit $\mathbb{L}$
bezeichnet.
```

Die Ungleichung $2x + 3 \leq 9$ hat also die Lösungsmenge

\begin{equation*}
\mathbb{L} = \{x \in \mathbb{R} \mid x \leq 3\} = (-\infty, 3].
\end{equation*}

Als Nächstes betrachten wir $5 - 2x \leq 7$. Hier steht vor dem $x$ ein
Minuszeichen. Wir bringen $2x$ auf die rechte Seite, damit es positiv wird:

\begin{align*}
& 5 - 2x \leq 7 && \mid +2x\\
\Leftrightarrow\quad & 5 \leq 7 + 2x && \mid -7\\
\Leftrightarrow\quad & -2 \leq 2x && \mid :2\\
\Leftrightarrow\quad & -1 \leq x.
\end{align*}

Die Lösungen sind alle Zahlen ab ${-1}$. *Geht es nicht kürzer, wenn wir gleich
${5}$ subtrahieren und durch ${-2}$ teilen?* Aus $-2x \leq 2$ würde dann
$x \leq -1$. Das widerspricht aber unserem Ergebnis. Die Zahl ${0}$ ist zum
Beispiel eine Lösung, denn $5 - 2 \cdot 0 = 5 \leq 7$, aber ${0}$ ist nicht
kleiner als ${-1}$.

Was schiefgeht, sehen wir schon an zwei Zahlen. Es gilt $1 < 2$, aber
$-1 > -2$. Multiplizieren wir mit ${-1}$, wird die Zahlengerade an der ${0}$
gespiegelt. Was vorher links lag, liegt danach rechts, und deshalb dreht sich
das Ungleichheitszeichen um.

```{admonition} Äquivalenzumformungen bei Ungleichungen
:class: note
Die Lösungsmenge einer Ungleichung ändert sich nicht, wenn wir

* auf beiden Seiten dieselbe Zahl oder denselben Term addieren oder
  subtrahieren,
* beide Seiten mit derselben positiven Zahl multiplizieren oder durch sie
  teilen,
* beide Seiten mit derselben negativen Zahl multiplizieren oder durch sie
  teilen und dabei das Ungleichheitszeichen umdrehen.
```

Mit der dritten Regel gelingt auch der kurze Weg:

\begin{align*}
& 5 - 2x \leq 7 && \mid -5\\
\Leftrightarrow\quad & -2x \leq 2 && \mid :(-2), \text{ Zeichen umdrehen wegen } -2 < 0\\
\Leftrightarrow\quad & x \geq -1.
\end{align*}

Die Lösungsmenge ist $\mathbb{L} = [-1, \infty)$, genau wie zuvor. Zur
Kontrolle prüfen wir den Randpunkt und je eine Zahl auf beiden Seiten davon:

\begin{align*}
x = -1:\quad & 5 - 2 \cdot (-1) = 7 \leq 7 && \text{stimmt},\\
x = 0:\quad & 5 - 2 \cdot 0 = 5 \leq 7 && \text{stimmt},\\
x = -2:\quad & 5 - 2 \cdot (-2) = 9 \leq 7 && \text{stimmt nicht}.
\end{align*}

Das passt, denn ${-1}$ und ${0}$ liegen in $\mathbb{L}$, ${-2}$ dagegen nicht. Diese
drei Werte ersetzen keine Begründung, aber ein falsch herum stehendes
Ungleichheitszeichen fällt sofort auf.

*Welche Zahlen erfüllen beide Ungleichungen gleichzeitig?* Sie müssen
mindestens ${-1}$ und höchstens ${3}$ sein. Gesucht ist also die Schnittmenge

\begin{equation*}
(-\infty, 3] \cap [-1, \infty) = [-1, 3].
\end{equation*}

Dieses Intervall begleitet uns durch das restliche Kapitel.

## Welche Zahlen sind höchstens $2$ von $1$ entfernt?

Jetzt beantworten wir die Frage vom Anfang. Der Abstand von $x$ zur ${1}$ ist
$|x - 1|$, gesucht sind also die Lösungen der Ungleichung $|x - 1| \leq 2$. Wir
gehen von der ${1}$ aus höchstens zwei Schritte nach rechts oder nach links.
Dabei erreichen wir jede Zahl von ${-1}$ bis ${3}$ und keine andere.

Dasselbe Ergebnis erhalten wir durch Rechnen. Der Betrag einer Zahl ist
höchstens ${2}$, wenn die Zahl zwischen ${-2}$ und ${2}$ liegt. Hier ist diese Zahl
die Differenz $x - 1$:

\begin{align*}
& |x - 1| \leq 2 && \mid \text{Betrag auflösen}\\
\Leftrightarrow\quad & -2 \leq x - 1 \leq 2 && \mid +1\\
\Leftrightarrow\quad & -1 \leq x \leq 3.
\end{align*}

Die Doppelungleichung in der zweiten Zeile ist eine Kurzschreibweise für
$-2 \leq x - 1$ und $x - 1 \leq 2$. Wir dürfen beide gleichzeitig umformen,
wenn wir jede Operation auf alle drei Teile anwenden. Die Lösungsmenge ist
$\mathbb{L} = [-1, 3]$, also das Intervall aus dem ersten Abschnitt.

*Und welche Zahlen sind weiter als ${2}$ von der ${1}$ entfernt?* Das sind alle
übrigen. Sie liegen links von ${-1}$ oder rechts von ${3}$, und die Randpunkte
gehören nicht dazu, denn ihr Abstand ist genau ${2}$. Die Lösungsmenge von
$|x - 1| > 2$ besteht deshalb aus zwei Teilen:

\begin{equation*}
\mathbb{L} = (-\infty, -1) \cup (3, \infty).
\end{equation*}

Die Abbildung zeigt beide Lösungsmengen. Ausgefüllte Punkte gehören dazu, nicht
ausgefüllte nicht.

```{figure} pics/betragsungleichung_zahlengerade.svg
:name: fig_betragsungleichung_zahlengerade
:width: 100%

Darstellung der Lösungsmengen von $|x - 1| \leq 2$ und $|x - 1| > 2$ auf der
Zahlengeraden.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Für jeden anderen Mittelpunkt $a$ und jeden anderen Abstand $r$ gehen wir
genauso vor.

```{admonition} Betragsungleichungen als Intervalle
:class: note
Für reelle Zahlen $a$ und $r$ mit $r > 0$ gilt

\begin{align*}
|x - a| < r \quad & \Leftrightarrow \quad a - r < x < a + r,\\
|x - a| > r \quad & \Leftrightarrow \quad x < a - r \;\text{ oder }\; x > a + r.
\end{align*}

Die Lösungsmenge von $|x - a| < r$ ist das offene Intervall $(a - r, a + r)$
mit dem Mittelpunkt $a$. Die Lösungsmenge von $|x - a| > r$ ist
$(-\infty, a - r) \cup (a + r, \infty)$. Bei $\leq$ und $\geq$ gehören die
Randpunkte dazu.
```

In unserem Beispiel ist $a = 1$ und $r = 2$, und die Randpunkte sind
$1 - 2 = -1$ und $1 + 2 = 3$. Für die Ungleichung $|x + 3| < 2$ schreiben wir
die Summe zuerst als Differenz, $|x + 3| = |x - (-3)|$. Der Mittelpunkt ist
also $a = -3$, und wir erhalten

\begin{equation*}
\mathbb{L} = (-3 - 2, -3 + 2) = (-5, -1).
\end{equation*}

Zur Kontrolle prüfen wir den Mittelpunkt, einen Randpunkt und eine Zahl
außerhalb:

\begin{align*}
x = -3:\quad & |-3 + 3| = 0 < 2 && \text{stimmt},\\
x = -1:\quad & |-1 + 3| = 2 < 2 && \text{stimmt nicht},\\
x = 0:\quad & |0 + 3| = 3 < 2 && \text{stimmt nicht}.
\end{align*}

```{admonition} Stolperfalle: Zwei Bereiche in einer Doppelungleichung
:class: danger
Die Lösungen von $|x - 1| > 2$ werden oft als $3 < x < -1$ notiert. Wörtlich
gelesen soll $x$ dann größer als ${3}$ und zugleich kleiner als ${-1}$ sein, und
eine solche Zahl gibt es nicht. Eine Doppelungleichung bedeutet immer „und“.
Für zwei getrennte Bereiche brauchen wir „oder“, also $x < -1$ oder $x > 3$.
```

## Wo ist $x^2 - 2x - 3$ negativ?

Nun kommt $x$ im Quadrat vor. Wir suchen die Lösungen der Ungleichung
$x^2 - 2x - 3 \leq 0$. Für $x = 0$ hat der Term links den Wert ${-3}$, für
$x = 4$ den Wert ${5}$. Irgendwo dazwischen muss er sein Vorzeichen wechseln.
*Aber wo genau?* Wir suchen zuerst die Stellen, an denen er null ist. Die
abc-Formel liefert

\begin{equation*}
x_{1,2} = \frac{2 \pm \sqrt{4 + 12}}{2} = \frac{2 \pm 4}{2},
\end{equation*}

also $x_1 = 3$ und $x_2 = -1$. Solche Stellen, an denen ein Term den Wert null
hat, heißen **Nullstellen** des Terms. Mit ihnen können wir ihn faktorisieren,
und Ausmultiplizieren bestätigt das Ergebnis:

\begin{equation*}
(x + 1) \cdot (x - 3) = x^2 - 3x + x - 3 = x^2 - 2x - 3.
\end{equation*}

Das Vorzeichen eines Produkts kennen wir, sobald wir die Vorzeichen der beiden
Faktoren kennen. Bei gleichen Vorzeichen ist es positiv, bei verschiedenen
negativ. Der Faktor $x + 1$ ist links von ${-1}$ negativ und rechts davon
positiv. Der Faktor $x - 3$ wechselt sein Vorzeichen bei ${3}$. Die beiden
Nullstellen teilen die Zahlengerade also in drei Bereiche, die wir in einer
**Vorzeichentabelle** sammeln:

| | $x < -1$ | $x = -1$ | $-1 < x < 3$ | $x = 3$ | $x > 3$ |
| :-- | :-: | :-: | :-: | :-: | :-: |
| $x + 1$ | $-$ | ${0}$ | $+$ | $+$ | $+$ |
| $x - 3$ | $-$ | $-$ | $-$ | ${0}$ | $+$ |
| $(x + 1) \cdot (x - 3)$ | $+$ | ${0}$ | $-$ | ${0}$ | $+$ |

In der letzten Zeile lesen wir die Antwort ab. Der Term ist zwischen den
Nullstellen negativ und an den Nullstellen null. Die Ungleichung
$x^2 - 2x - 3 \leq 0$ hat also die Lösungsmenge $\mathbb{L} = [-1, 3]$.
Dieselbe Tabelle beantwortet auch die umgekehrte Frage. Für
$x^2 - 2x - 3 > 0$ ist $\mathbb{L} = (-\infty, -1) \cup (3, \infty)$.

*Ist es Zufall, dass wir wieder das Intervall $[-1, 3]$ erhalten?* Die
quadratische Ergänzung zeigt, dass mehr dahintersteckt:

\begin{align*}
& x^2 - 2x - 3 \leq 0 && \mid \text{quadratische Ergänzung}\\
\Leftrightarrow\quad & (x - 1)^2 - 4 \leq 0 && \mid +4\\
\Leftrightarrow\quad & (x - 1)^2 \leq 4 && \mid \text{Wurzel ziehen, beide Seiten sind nicht negativ}\\
\Leftrightarrow\quad & |x - 1| \leq 2.
\end{align*}

Im letzten Schritt haben wir $\sqrt{(x-1)^2} = |x - 1|$ benutzt. Die
quadratische Ungleichung fragt also nach denselben Zahlen wie der zweite
Abschnitt, nämlich nach allen, die höchstens $2$ von der $1$ entfernt sind.

```{admonition} Quadratische Ungleichungen lösen
:class: note
Eine **quadratische Ungleichung** lösen wir in vier Schritten.

1. Wir bringen alle Summanden auf eine Seite, sodass auf der anderen Seite die
   Null steht. Dann teilen wir durch den Koeffizienten vor $x^2$. Ist er
   negativ, drehen wir das Ungleichheitszeichen um.
2. Wir bestimmen die Nullstellen $x_1$ und $x_2$ des Terms und faktorisieren
   ihn zu $(x - x_1) \cdot (x - x_2)$. Gibt es keine Nullstellen, ist der Term
   nach Schritt 1 überall positiv, und wir sind sofort bei Schritt 4.
3. Wir stellen die Vorzeichentabelle auf.
4. Wir lesen die Lösungsmenge ab. Bei $\leq$ und $\geq$ gehören die
   Nullstellen dazu, bei $<$ und $>$ nicht.
```

Wir wenden die vier Schritte auf die Ungleichung $8 - 2x^2 \geq 0$ an.

**Schritt 1: Ungleichung vorbereiten.** Rechts steht schon die Null. Vor $x^2$
steht ${-2}$, also teilen wir durch ${-2}$:

\begin{align*}
& 8 - 2x^2 \geq 0 && \mid :(-2), \text{ Zeichen umdrehen wegen } -2 < 0\\
\Leftrightarrow\quad & x^2 - 4 \leq 0.
\end{align*}

**Schritt 2: Nullstellen bestimmen und faktorisieren.** Die dritte binomische
Formel liefert $x^2 - 4 = (x + 2) \cdot (x - 2)$. Die Nullstellen sind ${-2}$ und
${2}$.

**Schritt 3: Vorzeichentabelle aufstellen.**

| | $x < -2$ | $x = -2$ | $-2 < x < 2$ | $x = 2$ | $x > 2$ |
| :-- | :-: | :-: | :-: | :-: | :-: |
| $x + 2$ | $-$ | ${0}$ | $+$ | $+$ | $+$ |
| $x - 2$ | $-$ | $-$ | $-$ | ${0}$ | $+$ |
| $(x + 2) \cdot (x - 2)$ | $+$ | ${0}$ | $-$ | ${0}$ | $+$ |

**Schritt 4: Lösungsmenge ablesen.** Gesucht sind die Zahlen, für die das
Produkt negativ oder null ist, also $\mathbb{L} = [-2, 2]$.

Zur Kontrolle setzen wir einen Randpunkt, eine Zahl innerhalb und eine Zahl
außerhalb in die ursprüngliche Ungleichung ein:

\begin{align*}
x = 2:\quad & 8 - 2 \cdot 2^2 = 0 \geq 0 && \text{stimmt},\\
x = 0:\quad & 8 - 2 \cdot 0^2 = 8 \geq 0 && \text{stimmt},\\
x = 3:\quad & 8 - 2 \cdot 3^2 = -10 \geq 0 && \text{stimmt nicht}.
\end{align*}

```{admonition} Stolperfalle: Wurzelziehen ohne Betrag
:class: danger
Wer aus $x^2 \leq 4$ sofort $x \leq 2$ macht, hält auch ${-3}$ für eine Lösung.
Es ist aber $(-3)^2 = 9$, und das ist größer als ${4}$. Beim Wurzelziehen
entsteht ein Betrag: Aus $x^2 \leq 4$ wird $|x| \leq 2$, also
$-2 \leq x \leq 2$.
```

*Und wenn der Term keine Nullstellen hat?* Bei $x^2 - 2x + 2 \leq 0$ ist die
Diskriminante $4 - 8 = -4$ negativ. Die quadratische Ergänzung hilft weiter,
denn sie liefert $x^2 - 2x + 2 = (x - 1)^2 + 1$. Dieser Term ist für jedes $x$
mindestens $1$, also nie negativ oder null. Die Lösungsmenge ist leer,
$\mathbb{L} = \emptyset$. Umgekehrt erfüllt jede reelle Zahl die Ungleichung
$x^2 - 2x + 2 > 0$, und es gilt $\mathbb{L} = \mathbb{R}$.

## Zusammenfassung und Ausblick

Das Intervall $[-1, 3]$ haben wir auf drei Wegen erhalten: als Schnittmenge der
Lösungen von zwei linearen Ungleichungen, über den Abstand von der $1$ und mit
der Vorzeichentabelle eines quadratischen Terms.

| Ungleichung | Lösungsmenge |
| :-- | :-- |
| $2x + 3 \leq 9$ und $5 - 2x \leq 7$ | $[-1, 3]$ |
| $\lvert x - 1 \rvert \leq 2$ | $[-1, 3]$ |
| $x^2 - 2x - 3 \leq 0$ | $[-1, 3]$ |
| $\lvert x - 1 \rvert > 2$ | $(-\infty, -1) \cup (3, \infty)$ |
| $x^2 - 2x - 3 > 0$ | $(-\infty, -1) \cup (3, \infty)$ |

Beim Umformen müssen wir vor allem daran denken, das Ungleichheitszeichen
umzudrehen, wenn wir mit einer negativen Zahl multiplizieren oder durch sie
teilen.

Damit haben wir das Handwerkszeug für das Rechnen mit Zahlen und Gleichungen
beisammen. *Aber wie berechnen wir eine Länge oder einen Winkel, den wir nicht
messen können?* Im nächsten Kapitel hilft uns dabei das rechtwinklige Dreieck.
