---
authors:
  - name: Simone Gramsch
---

# 4.6 Abstand Punkt-Gerade

Im letzten Kapitel hat uns der Normalenvektor den kürzesten Weg von einem Punkt zu einer Ebene
gezeigt. Offen geblieben ist, wie wir den kürzesten Weg zu einer Geraden finden, denn auf ihr stehen
unendlich viele Richtungen senkrecht. Das klären wir jetzt und schließen damit auch das Dreieck $PQR$
ab. Im Maschinenbau brauchen wir diesen Abstand zum Beispiel, wenn wir messen, wie weit ein Punkt von
der Achse einer Welle entfernt ist.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können den **Lotfußpunkt** eines Punktes auf einer Geraden bestimmen.
* [ ] Sie können den Abstand eines Punktes von einer Geraden berechnen.
* [ ] Sie können Höhe und Fläche eines Dreiecks im Raum berechnen.
```

## Welche senkrechte Richtung ist die richtige?

Wir betrachten wieder das Dreieck mit den Ecken $P = (1 \mid 1 \mid 4)$, $Q = (3 \mid 2 \mid 2)$ und
$R = (3 \mid 0 \mid 4)$. Die Gerade $g$ durch $P$ und $Q$ hat die Parameterdarstellung

\begin{equation*}
g: X = P + s \cdot \vec{u}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

*Wie weit ist die Ecke $R$ von dieser Geraden entfernt?* Der kürzeste Weg steht senkrecht auf $g$.
Senkrechte Richtungen gibt es aber rundherum, so wie die Speichen eines Rades in alle Richtungen von
der Achse abstehen. Wir suchen die eine Richtung, die genau zu $R$ führt.

Dafür starten wir in $P$ und zerlegen den Vektor nach $R$,

\begin{equation*}
\overrightarrow{PR} = \begin{pmatrix} 3 - 1 \\ 0 - 1 \\ 4 - 4 \end{pmatrix}
= \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix},
\end{equation*}

in zwei Teile. Der erste Teil verläuft entlang der Geraden, der zweite steht senkrecht auf ihr. Den
Teil entlang der Geraden liefert die Projektion auf $\vec{u}$:

\begin{equation*}
\overrightarrow{PR}_\parallel
= \frac{\vec{u} \cdot \overrightarrow{PR}}{\vec{u} \cdot \vec{u}} \cdot \vec{u}
= \frac{4 - 1 + 0}{4 + 1 + 4} \cdot \vec{u}
= \frac{1}{3} \cdot \vec{u}.
\end{equation*}

Wir laufen also von $P$ aus ein Drittel des Weges nach $Q$ und erreichen den Punkt

\begin{equation*}
P + \frac{1}{3} \cdot \vec{u}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\frac{1}{3} \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
= \frac{1}{3} \cdot \begin{pmatrix} 5 \\ 4 \\ 10 \end{pmatrix}.
\end{equation*}

Das ist der Lotfußpunkt $F = \left(\frac{5}{3} \mid \frac{4}{3} \mid \frac{10}{3}\right)$. Von dort
führt der senkrechte Teil zu $R$:

\begin{equation*}
\overrightarrow{FR} = \overrightarrow{PR} - \overrightarrow{PR}_\parallel
= \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix} -
\frac{1}{3} \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
= \frac{1}{3} \cdot \begin{pmatrix} 4 \\ -4 \\ 2 \end{pmatrix}.
\end{equation*}

```{figure} pics/lot_punkt_gerade.svg
:name: fig_lot_punkt_gerade
:width: 80%

Darstellung der Zerlegung von $\overrightarrow{PR}$ in einen Teil entlang der Geraden $g$ und einen
Teil senkrecht dazu, mit Blick senkrecht auf das Dreieck $PQR$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Zur Probe berechnen wir das Skalarprodukt mit $\vec{u}$:

\begin{equation*}
\vec{u} \cdot \overrightarrow{FR}
= \frac{1}{3} \cdot (2 \cdot 4 + 1 \cdot (-4) + (-2) \cdot 2) = 0.
\end{equation*}

Der Vektor $\overrightarrow{FR}$ steht also wirklich senkrecht auf der Geraden. Seine Länge ist der
gesuchte Abstand:

\begin{equation*}
d(R, g) = |\overrightarrow{FR}|
= \frac{1}{3} \cdot \sqrt{16 + 16 + 4} = \frac{6}{3} = 2.
\end{equation*}

Jeder andere Weg von $R$ zur Geraden ist die Hypotenuse eines rechtwinkligen Dreiecks und deshalb
länger.

```{admonition} Lotfußpunkt und Abstand bei einer Geraden
:class: note
Die Länge des Lots von einem Punkt $A$ auf eine Gerade $g: X = P + s \cdot \vec{u}$ ist der **Abstand**
$d(A, g)$ des Punktes von der Geraden. So berechnen wir ihn:

1. Wir berechnen den Parameter $s = \dfrac{\vec{u} \cdot \overrightarrow{PA}}{\vec{u} \cdot \vec{u}}$.
2. Wir setzen $s$ in die Geradengleichung ein und erhalten den Lotfußpunkt $F = P + s \cdot \vec{u}$.
3. Wir berechnen den Abstand $d(A, g) = |\overrightarrow{FA}|$.
```

Für die Ecke $R$ sind das $s = \frac{1}{3}$, der Lotfußpunkt $F$ mit den Dritteln und der Abstand
$d(R, g) = 2$.

```{dropdown} Video "Abstand eines Punktes von einer Geraden" von Flip the Classroom
<iframe width="560" height="315" src="https://www.youtube.com/embed/0q796DzcXVU"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Geht es auch hier ohne Lotfußpunkt?

Brauchen wir nur den Abstand, hilft uns eine Fläche weiter. Die Vektoren $\vec{u}$ und
$\overrightarrow{PR}$ spannen ein Parallelogramm auf.

```{figure} pics/abstand_parallelogramm.svg
:name: fig_abstand_parallelogramm
:width: 80%

Darstellung des Parallelogramms mit der Grundseite auf der Geraden $g$ und dem Abstand $d(R, g)$ als
Höhe.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Seine Grundseite liegt auf $g$ und hat die Länge $|\vec{u}| = 3$. Die zugehörige Höhe ist genau der
Abstand von $R$ zur Geraden. Den Flächeninhalt kennen wir aber auch ohne die Höhe, denn er ist die
Länge des Vektorprodukts:

\begin{equation*}
|\vec{u} \times \overrightarrow{PR}|
= \left| \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} \times
\begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix} \right|
= \left| \begin{pmatrix} -2 \\ -4 \\ -4 \end{pmatrix} \right|
= \sqrt{4 + 16 + 16} = 6.
\end{equation*}

*Wie hoch ist ein Parallelogramm mit der Fläche ${6}$ und der Grundseite ${3}$?* Wir teilen und
erhalten $d(R, g) = \frac{6}{3} = 2$, genau wie im ersten Abschnitt.

```{admonition} Abstand mit dem Vektorprodukt
:class: note
Ein Punkt $A$ hat von der Geraden $g: X = P + s \cdot \vec{u}$ den Abstand

\begin{equation*}
d(A, g) = \frac{|\vec{u} \times \overrightarrow{PA}|}{|\vec{u}|}.
\end{equation*}
```

Wir wenden die Formel auf den Punkt $T = (4 \mid 4 \mid 4)$ an. Mit dem Vektor von $P$ nach $T$ ist

\begin{equation*}
\vec{u} \times \overrightarrow{PT}
= \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} \times \begin{pmatrix} 3 \\ 3 \\ 0 \end{pmatrix}
= \begin{pmatrix} 6 \\ -6 \\ 3 \end{pmatrix}
\quad\text{ und }\quad
d(T, g) = \frac{\sqrt{36 + 36 + 9}}{3} = \frac{9}{3} = 3.
\end{equation*}

Den gleichen Abstand hat $T$ auch von der Ebene, in der das Dreieck liegt. Das liegt daran, dass der
Lotfußpunkt in der Ebene der Punkt $Q$ ist, und der liegt auf der Geraden $g$. Im Allgemeinen ist ein
Punkt von einer Geraden der Ebene weiter entfernt als von der Ebene selbst.

```{dropdown} Video "Abstand zwischen Punkt und Gerade" von MathePeter
<iframe width="560" height="315" src="https://www.youtube.com/embed/sURUSsz7O9s"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie hoch ist ein Dreieck im Raum?

Mit dem Abstand $d(R, g) = 2$ kennen wir auch eine Höhe im Dreieck $PQR$. Die Grundseite $PQ$ hat die
Länge ${3}$, also ist die Fläche

\begin{equation*}
F_{\text{Dreieck}} = \frac{1}{2} \cdot 3 \cdot 2 = 3.
\end{equation*}

Zur Kontrolle nehmen wir die Hälfte des Parallelogramms und erhalten ebenfalls $\frac{6}{2} = 3$.

*Was passiert, wenn wir eine andere Seite als Grundseite wählen?* Die Fläche bleibt gleich, aber die
Höhe ändert sich. Die Seite $PR$ hat die Länge $|\overrightarrow{PR}| = \sqrt{4 + 1 + 0} = \sqrt{5}$.
Die Höhe auf dieser Seite ist der Abstand der Ecke $Q$ von der Geraden durch $P$ und $R$. Wir teilen
die Fläche des Parallelogramms jetzt also durch $\sqrt{5}$:

\begin{equation*}
h = \frac{6}{\sqrt{5}} \approx 2.68.
\end{equation*}

Die neue Grundseite ist kürzer, dafür ist die Höhe größer. Die Fläche ist wieder
$\frac{1}{2} \cdot \sqrt{5} \cdot \frac{6}{\sqrt{5}} = 3$.

```{admonition} Höhe und Fläche eines Dreiecks im Raum
:class: note
Für ein Dreieck mit den Ecken $A$, $B$ und $C$ gilt:

* Fläche: $F_{\text{Dreieck}} = \dfrac{1}{2} \cdot |\overrightarrow{AB} \times \overrightarrow{AC}|$
* Höhe auf der Seite $AB$:
  $h = \dfrac{|\overrightarrow{AB} \times \overrightarrow{AC}|}{|\overrightarrow{AB}|}$
```

## Zusammenfassung und Ausblick

Den kürzesten Weg von einem Punkt zu einer Geraden finden wir, indem wir den Teil entlang der Geraden
abziehen. Übrig bleibt der senkrechte Teil, und seine Länge ist der Abstand. Die Tabelle stellt die
beiden Abstände in diesem Teil gegenüber.

| | Abstand zur Ebene $E$ | Abstand zur Geraden $g$ |
| :-- | :-- | :-- |
| Lotfußpunkt von $A$ | Gerade $X = A + s \cdot \vec{n}$ mit $E$ schneiden | $F = P + s \cdot \vec{u}$ mit $s = \dfrac{\vec{u} \cdot \overrightarrow{PA}}{\vec{u} \cdot \vec{u}}$ |
| Abstand ohne Lotfußpunkt | $\lvert\vec{e}_n \cdot \overrightarrow{PA}\rvert$ | $\dfrac{\lvert\vec{u} \times \overrightarrow{PA}\rvert}{\lvert\vec{u}\rvert}$ |
| Anwendung | Höhe einer Pyramide | Höhe eines Dreiecks |

Bisher hatten wir es immer mit einer einzigen Ebene zu tun. *Welche Punkte liegen in zwei Ebenen
gleichzeitig?* Ihre Koordinaten müssen zwei Gleichungen zugleich erfüllen. Wie wir mit mehreren
Gleichungen und mehreren Unbekannten umgehen, sehen wir im nächsten Kapitel.
