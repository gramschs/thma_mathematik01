---
authors:
  - name: Simone Gramsch
---

# 4.3 Normalenform der Ebene

Im letzten Kapitel haben wir eine Ebene mit einem Punkt und zwei Spannvektoren beschrieben. Um zu
prüfen, ob ein Punkt in der Ebene liegt, mussten wir jedes Mal zwei Parameter bestimmen. Jetzt
beschreiben wir dieselbe Ebene mit nur einem Vektor, der senkrecht auf ihr steht. Im Maschinenbau
kommt diese Richtung zum Beispiel beim Bohren senkrecht zu einer Werkstückfläche vor.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können die **Normalenform** einer Ebene mit dem Vektorprodukt
  aufstellen.
* [ ] Sie können die **Koordinatenform** einer Ebene angeben und für die
  Punktprobe nutzen.
* [ ] Sie können Parameterform und Normalenform ineinander umrechnen.
```

## Reicht ein einziger Vektor für eine Ebene?

Wir bleiben bei der Ebene $E$ durch die Punkte $P = (1 \mid 1 \mid 4)$, $Q = (3 \mid 2 \mid 2)$ und
$R = (3 \mid 0 \mid 4)$ mit der Parameterform

\begin{equation*}
E: X = P + s \cdot \vec{u} + t \cdot \vec{v}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} +
t \cdot \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}, \quad s, t \in \mathbb{R}.
\end{equation*}

Legen wir ein Blatt Papier auf den Tisch und stellen einen Stift senkrecht darauf, gibt der Stift
vor, wie das Blatt im Raum liegt. Kippen wir den Stift, muss das Blatt mitkippen. *Welcher Vektor
steht senkrecht auf unserer Ebene?* Er muss auf beiden Spannvektoren senkrecht stehen, also
berechnen wir das Vektorprodukt:

\begin{equation*}
\vec{u} \times \vec{v}
= \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} \times
\begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}
= \begin{pmatrix}
1 \cdot 0 - (-2) \cdot (-1) \\
(-2) \cdot 2 - 2 \cdot 0 \\
2 \cdot (-1) - 1 \cdot 2
\end{pmatrix}
= \begin{pmatrix} -2 \\ -4 \\ -4 \end{pmatrix}
= -2 \cdot \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

Auf den Faktor ${-2}$ kommt es nicht an, denn wir brauchen nur die Richtung. Am bequemsten rechnen
wir mit

\begin{equation*}
\vec{n} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

Die Probe mit den Skalarprodukten geht auf, denn $\vec{n} \cdot \vec{u} = 2 + 2 - 4 = 0$ und
$\vec{n} \cdot \vec{v} = 2 - 2 + 0 = 0$.

*Was verrät uns $\vec{n}$ über einzelne Punkte?* Wir nehmen die Punkte $C = (1 \mid 3 \mid 2)$ und
$D = (3 \mid 3 \mid 2)$. Mit der Parameterform haben wir schon herausgefunden, dass $C$ in der Ebene
$E$ liegt und $D$ nicht. Jetzt berechnen wir die Verbindungsvektoren von $P$ aus,

\begin{equation*}
\overrightarrow{PC} = \begin{pmatrix} 1 - 1 \\ 3 - 1 \\ 2 - 4 \end{pmatrix}
= \begin{pmatrix} 0 \\ 2 \\ -2 \end{pmatrix}
\quad\text{ und }\quad
\overrightarrow{PD} = \begin{pmatrix} 3 - 1 \\ 3 - 1 \\ 2 - 4 \end{pmatrix}
= \begin{pmatrix} 2 \\ 2 \\ -2 \end{pmatrix},
\end{equation*}

und bilden die Skalarprodukte mit $\vec{n}$:

\begin{align*}
\vec{n} \cdot \overrightarrow{PC} &= 1 \cdot 0 + 2 \cdot 2 + 2 \cdot (-2) = 0,\\
\vec{n} \cdot \overrightarrow{PD} &= 1 \cdot 2 + 2 \cdot 2 + 2 \cdot (-2) = 2.
\end{align*}

Der Vektor $\overrightarrow{PC}$ steht senkrecht auf $\vec{n}$, der Vektor $\overrightarrow{PD}$
nicht.

```{figure} pics/normalenvektor_ebene.svg
:name: fig_normalenvektor_ebene
:width: 80%

Darstellung der Ebene $E$ mit dem Vektor $\vec{n}$. Der Punkt $C$ liegt in der Ebene, der Punkt $D$
schwebt darüber.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Das ist kein Zufall. Liegt ein Punkt $X$ in der Ebene, verläuft der Vektor $\overrightarrow{PX}$
innerhalb der Ebene und steht deshalb senkrecht auf $\vec{n}$. Liegt $X$ nicht in der Ebene, führt
$\overrightarrow{PX}$ aus ihr heraus, und der rechte Winkel geht verloren. Die Ebene besteht also
genau aus den Punkten $X$, für die das Skalarprodukt von $\vec{n}$ und $\overrightarrow{PX} = X - P$
null ist.

```{admonition} Was ist ... die Normalenform einer Ebene?
:class: note
Ein Vektor $\vec{n} \neq \vec{0}$, der senkrecht auf der Ebene $E$ steht, heißt **Normalenvektor**
der Ebene. Ist $P$ ein Punkt der Ebene, dann ist

\begin{equation*}
E = \{X \mid \vec{n} \cdot (X - P) = 0\}.
\end{equation*}

Dafür schreiben wir kurz

\begin{equation*}
E: \vec{n} \cdot (X - P) = 0
\end{equation*}

und nennen das die **Normalenform** der Ebene. Sind $\vec{u}$ und $\vec{v}$ Spannvektoren der Ebene,
dann ist $\vec{u} \times \vec{v}$ ein Normalenvektor.
```

In unserem Beispiel lautet die Normalenform

\begin{equation*}
E: \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} \cdot
\left(X - \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix}\right) = 0.
\end{equation*}

Zur Kontrolle setzen wir die beiden anderen Ecken des Dreiecks ein. Für $X = Q$ steht in der Klammer
der Vektor $\overrightarrow{PQ} = \vec{u}$, für $X = R$ der Vektor $\overrightarrow{PR} = \vec{v}$.
Beide Skalarprodukte mit $\vec{n}$ sind null, also liegen $Q$ und $R$ in der Ebene.

Auch die Normalenform ist nicht eindeutig. Statt $P$ dürfen wir jeden anderen Punkt der Ebene nehmen
und statt $\vec{n}$ jedes Vielfache außer dem Nullvektor.

Im folgenden Video wird die Normalenform noch einmal erklärt. Punkte und Vektoren werden dort nicht
strikt unterschieden.

```{dropdown} Video "Normalendarstellung Ebene" von Prof. Hoever
<iframe width="560" height="315" src="https://www.youtube.com/embed/GoqI8uG6PYI"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Geht die Punktprobe in einer Zeile?

Mit der Normalenform müssen wir für jeden Punkt zuerst einen Verbindungsvektor berechnen. *Können
wir uns das auch noch sparen?* Wir schreiben den Punkt $X$ mit seinen Koordinaten als
$X = (x \mid y \mid z)$ und rechnen das Skalarprodukt ein einziges Mal allgemein aus. Die Normalenform
wird zu

\begin{equation*}
\begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} \cdot
\begin{pmatrix} x - 1 \\ y - 1 \\ z - 4 \end{pmatrix} = 0.
\end{equation*}

Jetzt berechnen wir das Skalarprodukt und bringen alle Zahlen ohne Koordinate auf die rechte Seite:

\begin{align*}
& 1 \cdot (x - 1) + 2 \cdot (y - 1) + 2 \cdot (z - 4) = 0 && \mid \text{ausmultiplizieren}\\
\Rightarrow\quad & x - 1 + 2y - 2 + 2z - 8 = 0 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & x + 2y + 2z - 11 = 0 && \mid +11\\
\Rightarrow\quad & x + 2y + 2z = 11
\end{align*}

Übrig bleibt eine einzige Gleichung für die drei Koordinaten. Vor $x$, $y$ und $z$ stehen die
Komponenten des Normalenvektors. Die Zahl ${11}$ auf der rechten Seite erhalten wir auch direkt, wenn
wir die Koordinaten von $P$ links einsetzen, denn $1 + 2 \cdot 1 + 2 \cdot 4 = 11$.

```{admonition} Was ist ... die Koordinatenform einer Ebene?
:class: note
Die Ebene durch den Punkt $P = (P_x \mid P_y \mid P_z)$ mit dem Normalenvektor $\vec{n}$ hat die
**Koordinatenform**

\begin{equation*}
E: n_x \cdot x + n_y \cdot y + n_z \cdot z = d
\end{equation*}

mit der Zahl

\begin{equation*}
d = n_x \cdot P_x + n_y \cdot P_y + n_z \cdot P_z.
\end{equation*}

Ein Punkt liegt genau dann in der Ebene, wenn seine Koordinaten die Gleichung erfüllen.
```

Damit wird die Punktprobe kurz. Wir setzen die Koordinaten von $C = (1 \mid 3 \mid 2)$ und
$D = (3 \mid 3 \mid 2)$ in die linke Seite ein und vergleichen mit ${11}$:

\begin{align*}
C: \quad & 1 + 2 \cdot 3 + 2 \cdot 2 = 11,\\
D: \quad & 3 + 2 \cdot 3 + 2 \cdot 2 = 13 \neq 11.
\end{align*}

Der Punkt $C$ liegt in $E$, der Punkt $D$ nicht. Das passt zu unseren bisherigen Ergebnissen, aber
diesmal hat eine Zeile pro Punkt genügt.

*Hat auch die Zahl ${13}$ eine Bedeutung?* Alle Punkte mit $x + 2y + 2z = 13$ bilden wieder eine Ebene,
und $D$ liegt in ihr. Sie hat denselben Normalenvektor wie $E$ und verläuft deshalb parallel zu $E$.

```{figure} pics/parallele_ebenen.svg
:name: fig_parallele_ebenen
:width: 90%

Darstellung der Ebene $E$ und der parallelen Ebene durch $D$ mit Blick entlang der Ebenen, die dabei
als Linien erscheinen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Aus der Koordinatenform können wir den Normalenvektor sofort ablesen. Als Beispiel nehmen wir die
Ebene $F$ mit der Gleichung $2x - z = 3$. Die Koordinate $y$ kommt nicht vor, also steht vor ihr eine
Null. Ausführlich lautet die Gleichung $2 \cdot x + 0 \cdot y + (-1) \cdot z = 3$, und ein
Normalenvektor ist

\begin{equation*}
\vec{n}_F = \begin{pmatrix} 2 \\ 0 \\ -1 \end{pmatrix}.
\end{equation*}

## Wie kommen wir zurück zur Parameterform?

Jetzt drehen wir die Aufgabe um. Wir stellen uns vor, dass wir von der Ebene $E$ nur die
Koordinatenform $x + 2y + 2z = 11$ kennen. *Woher bekommen wir einen Punkt und zwei Spannvektoren?*

Einen Punkt finden wir, indem wir zwei Koordinaten selbst wählen und die dritte ausrechnen. Die
dritte muss dafür in der Gleichung vorkommen. Am einfachsten ist $y = 0$ und $z = 0$. Dann bleibt
$x = 11$ übrig, und der Punkt $(11 \mid 0 \mid 0)$ liegt in der Ebene.

Die Spannvektoren müssen senkrecht auf $\vec{n}$ stehen. Wir suchen also zwei Vektoren, deren
Skalarprodukt mit $\vec{n}$ null ist. Dafür gibt es einen Trick. Wir setzen eine Komponente auf null,
vertauschen die beiden anderen Komponenten von $\vec{n}$ und ändern bei einer davon das Vorzeichen.
Mit einer Null in der dritten Komponente erhalten wir

\begin{equation*}
\vec{a} = \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}
\quad\text{ mit }\quad
\vec{n} \cdot \vec{a} = 1 \cdot 2 + 2 \cdot (-1) + 2 \cdot 0 = 0.
\end{equation*}

Durch das Vertauschen entsteht zweimal dasselbe Produkt, und wegen des geänderten Vorzeichens hebt es
sich auf. Für den zweiten Vektor setzen wir die erste Komponente auf null und vertauschen die zweite
und die dritte. Weil die Länge keine Rolle spielt, nehmen wir vom Ergebnis nur die Hälfte:

\begin{equation*}
\vec{b} = \frac{1}{2} \cdot \begin{pmatrix} 0 \\ -2 \\ 2 \end{pmatrix}
= \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}
\quad\text{ mit }\quad
\vec{n} \cdot \vec{b} = 1 \cdot 0 + 2 \cdot (-1) + 2 \cdot 1 = 0.
\end{equation*}

Die beiden Vektoren sind nicht parallel, denn die dritte Komponente von $\vec{a}$ ist null, die von
$\vec{b}$ aber nicht. Damit haben wir eine Parameterform gefunden:

\begin{equation*}
E: X = \begin{pmatrix} 11 \\ 0 \\ 0 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix} +
t \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}, \quad s, t \in \mathbb{R}.
\end{equation*}

Die Parameterform sieht anders aus als am Anfang des Kapitels, beschreibt aber dieselbe Ebene. Zur
Probe suchen wir den Punkt $P$. Die dritte Zeile verlangt $t = 4$, die erste $s = -5$, und damit
stimmt auch die zweite Zeile:

\begin{equation*}
\begin{pmatrix} 11 \\ 0 \\ 0 \end{pmatrix} +
(-5) \cdot \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix} +
4 \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}
= \begin{pmatrix} 11 - 10 + 0 \\ 0 + 5 - 4 \\ 0 + 0 + 4 \end{pmatrix}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix}.
\end{equation*}

*Was machen wir, wenn der Normalenvektor selbst schon eine Null enthält?* Dann wird es sogar
einfacher. Bei der Ebene $F$ mit $2x - z = 3$ ist die zweite Komponente von $\vec{n}_F$ null. Ein
Spannvektor ist deshalb der Einheitsvektor in $y$-Richtung, und den anderen liefert der Trick:

\begin{equation*}
\begin{pmatrix} 2 \\ 0 \\ -1 \end{pmatrix} \cdot \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} = 0
\quad\text{ und }\quad
\begin{pmatrix} 2 \\ 0 \\ -1 \end{pmatrix} \cdot \begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix}
= 2 + 0 - 2 = 0.
\end{equation*}

Wir fassen beide Richtungen zusammen.

```{admonition} Umrechnen zwischen Parameterform und Normalenform
:class: note
Von der Parameterform $E: X = P + s \cdot \vec{u} + t \cdot \vec{v}$ zur Normalenform und zur
Koordinatenform:

1. Wir berechnen $\vec{n} = \vec{u} \times \vec{v}$ und kürzen, wenn möglich.
2. Wir stellen mit dem Punkt $P$ die Normalenform $\vec{n} \cdot (X - P) = 0$ auf.
3. Wir multiplizieren aus und erhalten die Koordinatenform.

Von der Koordinatenform oder der Normalenform zur Parameterform:

1. Wir lesen den Normalenvektor $\vec{n}$ ab.
2. Wir lesen einen Punkt der Ebene aus der Normalenform ab oder berechnen ihn aus der
   Koordinatenform.
3. Wir suchen zwei Vektoren, die nicht parallel sind und deren Skalarprodukt mit $\vec{n}$ null ist.
```

In den beiden folgenden Videos wird das Umrechnen noch einmal erklärt.

```{dropdown} Video "Umwandlung Parameter- zur Normalendarstellung" von Prof. Hoever
<iframe width="560" height="315" src="https://www.youtube.com/embed/0Hg56BoiHq0"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

```{dropdown} Video "Parameterform Koordinatenform" von MathePeter
<iframe width="560" height="315" src="https://www.youtube.com/embed/xv1UOakv3XI"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Eine Ebene können wir mit zwei Spannvektoren oder mit einem einzigen Normalenvektor beschreiben. Alle
drei Formen gehören zu derselben Ebene, aber jede hat ihre eigenen Stärken.

| Form | Gleichung | Besonders geeignet, um |
| :-- | :-- | :-- |
| Parameterform | $X = P + s \cdot \vec{u} + t \cdot \vec{v}$ | Punkte der Ebene zu berechnen |
| Normalenform | $\vec{n} \cdot (X - P) = 0$ | die Ebene aus Punkt und Normalenvektor aufzustellen |
| Koordinatenform | $n_x \cdot x + n_y \cdot y + n_z \cdot z = d$ | die Punktprobe durchzuführen und $\vec{n}$ abzulesen |

Bisher haben wir einzelne Punkte in die Koordinatenform eingesetzt. *Was passiert, wenn wir eine ganze
Gerade einsetzen?* Im nächsten Kapitel finden wir damit heraus, ob und wo eine Gerade eine Ebene
trifft.
