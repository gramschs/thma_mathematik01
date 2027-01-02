---
authors:
  - name: Simone Gramsch
---

# 4.5 Abstand Punkt-Ebene

Im letzten Kapitel sind wir auf einer Geraden vom Punkt $T$ zur Ebene $E$ gelaufen. Der Weg war
ungefähr $5.2$ lang, und offen geblieben ist, ob es auch kürzer geht. Jetzt suchen wir den kürzesten
Weg und berechnen damit den Abstand eines Punktes von einer Ebene. Im Maschinenbau wird so zum
Beispiel geprüft, wie weit ein Messpunkt von einer ebenen Bauteilfläche abweicht.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können den **Lotfußpunkt** eines Punktes auf einer Ebene bestimmen.
* [ ] Sie können die **Hessesche Normalform** einer Ebene aufstellen.
* [ ] Sie können den Abstand eines Punktes von einer Ebene berechnen.
* [ ] Sie können Höhe und Volumen einer Pyramide berechnen.
```

## Was ist der kürzeste Weg zur Ebene?

Wir bleiben beim Punkt $T = (4 \mid 4 \mid 4)$ und der Ebene

\begin{equation*}
E: x + 2y + 2z = 11
\quad\text{ mit dem Normalenvektor }\quad
\vec{n} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

*In welche Richtung müssen wir laufen, damit der Weg möglichst kurz wird?* Lassen wir einen Stein
fallen, nimmt er den kürzesten Weg zum waagerechten Boden, und der steht senkrecht auf dem Boden.
Genauso laufen wir von $T$ aus senkrecht auf die Ebene zu, also entlang des Normalenvektors. Die
passende Gerade ist

\begin{equation*}
\ell: X = T + s \cdot \vec{n}
= \begin{pmatrix} 4 \\ 4 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

Um ihren Schnittpunkt mit $E$ zu finden, setzen wir $x = 4 + s$, $y = 4 + 2s$ und $z = 4 + 2s$ in die
Koordinatenform ein:

\begin{align*}
& (4 + s) + 2 \cdot (4 + 2s) + 2 \cdot (4 + 2s) \overset{!}{=} 11 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & 20 + 9s = 11 && \mid -20\\
\Rightarrow\quad & 9s = -9 && \mid :9\\
\Rightarrow\quad & s = -1
\end{align*}

Wir laufen also einen Schritt entgegen der Richtung von $\vec{n}$ und landen im Punkt

\begin{equation*}
T + (-1) \cdot \vec{n}
= \begin{pmatrix} 4 - 1 \\ 4 - 2 \\ 4 - 2 \end{pmatrix}
= \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

Das ist der Punkt $Q = (3 \mid 2 \mid 2)$, und die Probe $3 + 2 \cdot 2 + 2 \cdot 2 = 11$ bestätigt,
dass er in $E$ liegt. Der Weg von $T$ nach $Q$ hat die Länge

\begin{equation*}
|\overrightarrow{TQ}|
= \left| \begin{pmatrix} -1 \\ -2 \\ -2 \end{pmatrix} \right|
= \sqrt{1 + 4 + 4} = 3.
\end{equation*}

```{figure} pics/lot_punkt_ebene.svg
:name: fig_lot_punkt_ebene
:width: 90%

Darstellung von zwei Wegen von $T$ zur Ebene $E$, einmal senkrecht nach $Q$ und einmal schräg nach
$S = (7 \mid 1 \mid 1)$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

*Ist das wirklich der kürzeste Weg?* Jeder andere Punkt der Ebene, zum Beispiel $S$, bildet mit $T$
und $Q$ ein Dreieck mit einem rechten Winkel bei $Q$. Der schräge Weg von $T$ nach $S$ ist die
Hypotenuse dieses Dreiecks und deshalb immer länger als die Kathete von $T$ nach $Q$.

```{admonition} Was ist ... der Abstand eines Punktes von einer Ebene?
:class: note
Die Strecke, die von einem Punkt $A$ senkrecht auf eine Ebene $E$ führt, heißt **Lot**. Sie endet im
**Lotfußpunkt** $F$. Die Länge des Lots ist der **Abstand** des Punktes $A$ von der Ebene $E$:

\begin{equation*}
d(A, E) = |\overrightarrow{AF}|.
\end{equation*}
```

Der Lotfußpunkt von $T$ ist hier die Ecke $Q$, und der Abstand ist $d(T, E) = 3$. Liegt ein Punkt
selbst in der Ebene, ist er sein eigener Lotfußpunkt und hat den Abstand null.

```{dropdown} Video "Abstand eines Punktes von einer Ebene" von Flip the Classroom
<iframe width="560" height="315" src="https://www.youtube.com/embed/lmA1nLcsrbo"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Geht es auch ohne Lotfußpunkt?

Oft interessiert uns nur der Abstand und nicht der Lotfußpunkt. *Können wir uns den Schnittpunkt dann
sparen?* Wir starten diesmal nicht in $T$, sondern in einem Punkt der Ebene, zum Beispiel in
$P = (1 \mid 1 \mid 4)$. Der Vektor

\begin{equation*}
\overrightarrow{PT} = \begin{pmatrix} 4 - 1 \\ 4 - 1 \\ 4 - 4 \end{pmatrix}
= \begin{pmatrix} 3 \\ 3 \\ 0 \end{pmatrix}
\end{equation*}

führt schräg aus der Ebene heraus. Für den Abstand zählt nur, wie weit er uns in Richtung des
Normalenvektors bringt. Gesucht ist also die Länge der Projektion von $\overrightarrow{PT}$ auf
$\vec{n}$. Am einfachsten berechnen wir sie mit dem Einheitsvektor in Richtung von $\vec{n}$:

\begin{equation*}
\vec{e}_n = \frac{1}{|\vec{n}|} \cdot \vec{n}
= \frac{1}{3} \cdot \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

Das Skalarprodukt liefert dann direkt

\begin{equation*}
\vec{e}_n \cdot \overrightarrow{PT}
= \frac{1}{3} \cdot (1 \cdot 3 + 2 \cdot 3 + 2 \cdot 0) = \frac{9}{3} = 3.
\end{equation*}

Das ist derselbe Abstand wie im ersten Abschnitt, aber ohne Gleichung und ohne Lotfußpunkt.

```{figure} pics/abstand_projektion.svg
:name: fig_abstand_projektion
:width: 70%

Darstellung der Projektion von $\overrightarrow{PT}$ auf die Richtung des Normalenvektors mit Blick
entlang der Ebene $E$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Nutzen wir in der Normalenform einer Ebene den Vektor $\vec{e}_n$, steckt der Abstand also schon in
der Ebenengleichung.

```{admonition} Was ist ... die Hessesche Normalform?
:class: note
Ist $P$ ein Punkt der Ebene $E$ und $\vec{e}_n$ ein Normalenvektor mit der Länge ${1}$, dann heißt

\begin{equation*}
E: \vec{e}_n \cdot (X - P) = 0
\end{equation*}

die **Hessesche Normalform** der Ebene. Ein beliebiger Punkt $A$ hat von der Ebene den Abstand

\begin{equation*}
d(A, E) = |\vec{e}_n \cdot (A - P)|.
\end{equation*}
```

Für unsere Ebene multiplizieren wir das Skalarprodukt allgemein aus:

\begin{equation*}
\vec{e}_n \cdot (X - P)
= \frac{1 \cdot (x - 1) + 2 \cdot (y - 1) + 2 \cdot (z - 4)}{3}
= \frac{x + 2y + 2z - 11}{3}.
\end{equation*}

Wir bringen in der Koordinatenform also alles auf eine Seite und teilen durch $|\vec{n}| = 3$. In
diesen Term können wir jeden Punkt einsetzen. Für $T$ und den Ursprung $O = (0 \mid 0 \mid 0)$
erhalten wir

\begin{align*}
T: \quad & \frac{4 + 2 \cdot 4 + 2 \cdot 4 - 11}{3} = \frac{9}{3} = 3,\\
O: \quad & \frac{0 + 2 \cdot 0 + 2 \cdot 0 - 11}{3} = -\frac{11}{3}.
\end{align*}

*Was bedeutet das Minuszeichen?* Der Punkt $T$ liegt auf der Seite der Ebene, zu der $\vec{n}$ zeigt,
der Ursprung liegt auf der anderen Seite. Ein Abstand ist nie negativ, deshalb nehmen wir den Betrag.
Der Ursprung hat von der Ebene den Abstand $d(O, E) = \frac{11}{3} \approx 3.7$.

```{admonition} Stolperfalle: Normieren vergessen
:class: danger
Mit $\vec{n}$ statt $\vec{e}_n$ erhalten wir für $T$ den Wert ${9}$ statt ${3}$. Das Ergebnis ist nur
dann der Abstand, wenn der Normalenvektor die Länge ${1}$ hat.
```

```{dropdown} Video "Kürzester Abstand Punkt Ebene berechnen" von MathePeter
<iframe width="560" height="315" src="https://www.youtube.com/embed/Z5OZ3QKUAWE"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie groß ist eine Pyramide?

Mit dem Abstand können wir auch die Höhe einer Pyramide berechnen. Die Grundfläche unserer Pyramide
ist das Dreieck mit den Ecken $K = (3 \mid 0 \mid 0)$, $L = (0 \mid 3 \mid 0)$ und
$M = (0 \mid 0 \mid 6)$, und die Spitze liegt im Ursprung $O$.

```{figure} pics/pyramide_hoehe.svg
:name: fig_pyramide_hoehe
:width: 80%

Darstellung der Pyramide mit der Höhe $h$, so gedreht, dass die Grundfläche $KLM$ unten liegt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

*Wie groß ist ihr Volumen?* Für jede Pyramide gilt $V = \frac{1}{3} \cdot G \cdot h$. Wir brauchen
also die Grundfläche $G$ und die Höhe $h$. Beides steckt im Vektorprodukt der Kantenvektoren
$\overrightarrow{KL}$ und $\overrightarrow{KM}$:

\begin{equation*}
\overrightarrow{KL} \times \overrightarrow{KM}
= \begin{pmatrix} -3 \\ 3 \\ 0 \end{pmatrix} \times \begin{pmatrix} -3 \\ 0 \\ 6 \end{pmatrix}
= \begin{pmatrix} 18 \\ 18 \\ 9 \end{pmatrix}
= 9 \cdot \begin{pmatrix} 2 \\ 2 \\ 1 \end{pmatrix}.
\end{equation*}

Der Vektor ganz rechts hat die Länge $\sqrt{4 + 4 + 1} = 3$, das Vektorprodukt hat also die Länge
$9 \cdot 3 = 27$. Das Dreieck ist halb so groß wie das Parallelogramm, somit ist

\begin{equation*}
G = \frac{1}{2} \cdot |\overrightarrow{KL} \times \overrightarrow{KM}| = \frac{27}{2} = 13.5.
\end{equation*}

Die Höhe ist der Abstand der Spitze $O$ von der Ebene, in der das Dreieck liegt. Mit dem normierten
Normalenvektor und dem Punkt $K$ der Ebene erhalten wir

\begin{equation*}
h = |\vec{e}_n \cdot (O - K)|
= \left| \frac{1}{3} \cdot \begin{pmatrix} 2 \\ 2 \\ 1 \end{pmatrix} \cdot
\begin{pmatrix} -3 \\ 0 \\ 0 \end{pmatrix} \right|
= \left| \frac{-6}{3} \right| = 2.
\end{equation*}

Die Pyramide hat das Volumen $V = \frac{1}{3} \cdot 13.5 \cdot 2 = 9$. Zur Kontrolle kippen wir sie in
Gedanken und nehmen das rechtwinklige Dreieck $OKL$ als Grundfläche. Seine Fläche ist
$\frac{1}{2} \cdot 3 \cdot 3 = 4.5$, und die Höhe bis zur Spitze $M$ ist ${6}$. Wieder ist
$V = \frac{1}{3} \cdot 4.5 \cdot 6 = 9$.

```{admonition} Höhe und Volumen einer Pyramide
:class: note
Eine Pyramide hat als Grundfläche das Dreieck $ABC$ in der Ebene $E$ und die Spitze $D$. Dann gilt:

* Grundfläche: $G = \frac{1}{2} \cdot |\overrightarrow{AB} \times \overrightarrow{AC}|$
* Höhe: $h = d(D, E)$
* Volumen: $V = \frac{1}{3} \cdot G \cdot h$

Das Volumen ist ein Sechstel des Spatvolumens:

\begin{equation*}
V = \frac{1}{6} \cdot |(\overrightarrow{AB} \times \overrightarrow{AC}) \cdot \overrightarrow{AD}|.
\end{equation*}
```

Der Faktor $\frac{1}{6}$ entsteht aus dem $\frac{1}{3}$ der Pyramide und dem $\frac{1}{2}$ des Dreiecks.
Brauchen wir die Höhe gar nicht, ist diese Formel am schnellsten. Bei unserer Pyramide führt der dritte
Vektor von $K$ zur Spitze $O$, und wir erhalten

\begin{equation*}
V = \frac{1}{6} \cdot \left| \begin{pmatrix} 18 \\ 18 \\ 9 \end{pmatrix} \cdot
\begin{pmatrix} -3 \\ 0 \\ 0 \end{pmatrix} \right|
= \frac{|-54|}{6} = 9.
\end{equation*}

## Zusammenfassung und Ausblick

Der kürzeste Weg von einem Punkt zu einer Ebene steht senkrecht auf der Ebene. Seine Länge erhalten
wir mit einem einzigen Skalarprodukt, wenn der Normalenvektor die Länge ${1}$ hat.

| Gesucht | So gehen wir vor |
| :-- | :-- |
| Lotfußpunkt von $A$ | Gerade $X = A + s \cdot \vec{n}$ mit $E$ schneiden |
| Abstand von $A$ und $E$ | $d(A, E) = \lvert\vec{e}_n \cdot (A - P)\rvert$ |
| Höhe einer Pyramide | Abstand der Spitze von der Grundflächenebene |
| Volumen einer Pyramide | $V = \frac{1}{3} \cdot G \cdot h$ |

Bei einer Ebene gibt uns der Normalenvektor die Richtung des kürzesten Weges vor. *Wie finden wir den
kürzesten Weg von einem Punkt zu einer Geraden?* Im Raum stehen unendlich viele Richtungen senkrecht
auf einer Geraden. Welche davon die richtige ist, klären wir im nächsten Kapitel.
