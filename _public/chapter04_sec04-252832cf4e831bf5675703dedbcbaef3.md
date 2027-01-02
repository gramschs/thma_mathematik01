---
authors:
  - name: Simone Gramsch
---

# 4.4 Lage von Gerade und Ebene

Im letzten Kapitel haben wir einzelne Punkte in die Koordinatenform einer Ebene eingesetzt. Offen
geblieben ist, was passiert, wenn wir eine ganze Gerade einsetzen. Damit finden wir jetzt heraus, ob
und wo eine Gerade eine Ebene trifft. Im Maschinenbau stellt sich diese Frage zum Beispiel, wenn ein
Laserstrahl auf ein Werkstück gerichtet wird.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie kennen die drei möglichen **Lagebeziehungen** von Gerade und Ebene.
* [ ] Sie können am Normalenvektor erkennen, ob eine Gerade eine Ebene schneidet.
* [ ] Sie können den **Schnittpunkt** von Gerade und Ebene berechnen.
```

## Wo trifft eine Gerade die Ebene?

Wir bleiben bei der Ebene $E$ mit der Koordinatenform

\begin{equation*}
E: x + 2y + 2z = 11.
\end{equation*}

Dazu nehmen wir die Gerade $g_1$, die im Punkt $T = (4 \mid 4 \mid 4)$ startet und in Richtung des
Vektors $\vec{w}$ verläuft:

\begin{equation*}
g_1: X = T + s \cdot \vec{w}
= \begin{pmatrix} 4 \\ 4 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 1 \\ -1 \\ -1 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

Der Startpunkt $T$ liegt nicht in der Ebene, denn $4 + 2 \cdot 4 + 2 \cdot 4 = 20 \neq 11$. *Treffen
wir die Ebene, wenn wir die Gerade entlanglaufen?* Dann müsste es einen Wert für $s$ geben, bei dem
die Koordinaten des Geradenpunktes die Gleichung von $E$ erfüllen. Wir lesen aus den drei Zeilen der
Geradengleichung ab, welche Koordinaten der Punkt $X = (x \mid y \mid z)$ zum Parameter $s$ hat:

\begin{align*}
x &= 4 + s,\\
y &= 4 - s,\\
z &= 4 - s.
\end{align*}

Diese Terme setzen wir in die Koordinatenform ein. Übrig bleibt eine Gleichung, in der nur noch $s$
unbekannt ist:

\begin{align*}
& (4 + s) + 2 \cdot (4 - s) + 2 \cdot (4 - s) \overset{!}{=} 11 && \mid \text{ausmultiplizieren}\\
\Rightarrow\quad & 4 + s + 8 - 2s + 8 - 2s = 11 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & 20 - 3s = 11 && \mid -20\\
\Rightarrow\quad & -3s = -9 && \mid :(-3)\\
\Rightarrow\quad & s = 3
\end{align*}

Für $s = 3$ treffen wir die Ebene. Den zugehörigen Punkt berechnen wir mit der Geradengleichung:

\begin{equation*}
T + 3 \cdot \vec{w}
= \begin{pmatrix} 4 \\ 4 \\ 4 \end{pmatrix} +
3 \cdot \begin{pmatrix} 1 \\ -1 \\ -1 \end{pmatrix}
= \begin{pmatrix} 4 + 3 \\ 4 - 3 \\ 4 - 3 \end{pmatrix}
= \begin{pmatrix} 7 \\ 1 \\ 1 \end{pmatrix}.
\end{equation*}

Gerade und Ebene haben also den Punkt $S = (7 \mid 1 \mid 1)$ gemeinsam. Zur Probe setzen wir seine
Koordinaten in die Koordinatenform ein und erhalten $7 + 2 \cdot 1 + 2 \cdot 1 = 11$. Der Punkt $S$
liegt tatsächlich in $E$.

```{figure} pics/schnittpunkt_gerade_ebene.svg
:name: fig_schnittpunkt_gerade_ebene
:width: 90%

Darstellung der Geraden $g_1$, die in $T$ startet und die Ebene $E$ im Punkt $S$ trifft.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Auf jeder anderen Geraden gehen wir genauso vor.

```{admonition} Schnittpunkt von Gerade und Ebene berechnen
:class: note
So berechnen wir den **Schnittpunkt** einer Geraden in Parameterdarstellung mit einer Ebene in
Koordinatenform:

1. Wir lesen $x$, $y$ und $z$ aus den drei Zeilen der Geradengleichung ab.
2. Wir setzen die drei Terme in die Koordinatenform ein und lösen nach $s$ auf.
3. Wir setzen $s$ in die Geradengleichung ein und erhalten den Schnittpunkt.
```

Ist die Ebene in Parameterform gegeben, rechnen wir sie zuerst in die Koordinatenform um.

## Was passiert, wenn der Parameter verschwindet?

Nicht jede Gerade trifft die Ebene in genau einem Punkt. Wir starten noch einmal in $T$, laufen aber
in eine andere Richtung:

\begin{equation*}
g_2: X = T + s \cdot \vec{u}
= \begin{pmatrix} 4 \\ 4 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

Wieder lesen wir die Koordinaten $x = 4 + 2s$, $y = 4 + s$ und $z = 4 - 2s$ ab und setzen sie in die
Koordinatenform ein:

\begin{align*}
& (4 + 2s) + 2 \cdot (4 + s) + 2 \cdot (4 - 2s) \overset{!}{=} 11 && \mid \text{ausmultiplizieren}\\
\Rightarrow\quad & 4 + 2s + 8 + 2s + 8 - 4s = 11 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & 20 = 11
\end{align*}

Der Parameter $s$ ist verschwunden, und übrig bleibt eine falsche Aussage. *Was bedeutet das für die
Gerade?* Egal welchen Wert wir für $s$ wählen, auf der linken Seite steht immer ${20}$ und nie ${11}$.
Kein einziger Punkt von $g_2$ liegt in $E$. Die Gerade verläuft parallel zur Ebene.

Jetzt behalten wir die Richtung $\vec{u}$ bei und ändern nur den Startpunkt. Statt in $T$ starten wir
in $P = (1 \mid 1 \mid 4)$, also in einem Punkt der Ebene:

\begin{equation*}
g_3: X = P + s \cdot \vec{u}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

Mit $x = 1 + 2s$, $y = 1 + s$ und $z = 4 - 2s$ erhalten wir

\begin{align*}
& (1 + 2s) + 2 \cdot (1 + s) + 2 \cdot (4 - 2s) \overset{!}{=} 11 && \mid \text{ausmultiplizieren}\\
\Rightarrow\quad & 1 + 2s + 2 + 2s + 8 - 4s = 11 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & 11 = 11
\end{align*}

Wieder verschwindet der Parameter, aber diesmal ist die Aussage wahr. Jeder Wert für $s$ erfüllt die
Gleichung, also liegt jeder Punkt von $g_3$ in der Ebene. Zur Kontrolle nehmen wir $s = 1$. Das ergibt
den Punkt $Q = (3 \mid 2 \mid 2)$, und $3 + 2 \cdot 2 + 2 \cdot 2 = 11$ stimmt.

```{figure} pics/lagen_gerade_ebene.svg
:name: fig_lagen_gerade_ebene
:width: 100%

Darstellung der drei Geraden mit Blick entlang der Ebene $E$, die dabei als Linie erscheint. Der
Normalenvektor $\vec{n}$ ist jeweils am Startpunkt der Geraden eingezeichnet.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Mehr Möglichkeiten gibt es nicht. Eine Gleichung dieser Art hat entweder genau eine Lösung, keine
Lösung oder unendlich viele Lösungen.

```{admonition} Was ist ... die Lagebeziehung von Gerade und Ebene?
:class: note
Für eine Gerade $g$ und eine Ebene $E$ gibt es drei mögliche **Lagebeziehungen**:

* Die Gerade $g$ **schneidet** $E$ in genau einem Punkt, dem Schnittpunkt.
* Die Gerade $g$ ist **parallel** zu $E$ und hat mit $E$ keinen Punkt gemeinsam.
* Die Gerade $g$ **liegt in** $E$. Alle Punkte von $g$ gehören zur Ebene.
```

In unserem Beispiel schneidet $g_1$ die Ebene $E$ im Punkt $S$, $g_2$ ist parallel zu $E$, und $g_3$
liegt in $E$.

Im folgenden Video werden die drei Lagebeziehungen noch einmal erklärt.

```{dropdown} Video "Gegenseitige Lage von Ebenen und Geraden" von Flip the Classroom
<iframe width="560" height="315" src="https://www.youtube.com/embed/dd1rzxF29Yw"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Können wir die Lage schon vorher erkennen?

Ob der Parameter verschwindet, haben wir bisher erst nach dem Ausmultiplizieren gesehen. *Woran liegt
es, ob er übrig bleibt?* Wir schauen uns die linke Seite für $g_1$ noch einmal an und sortieren sie.
Alle Zahlen ohne $s$ kommen nach vorne, aus dem Rest klammern wir $s$ aus:

\begin{align*}
& (4 + s) + 2 \cdot (4 - s) + 2 \cdot (4 - s)\\
&= (4 + 2 \cdot 4 + 2 \cdot 4) + s \cdot \left(1 \cdot 1 + 2 \cdot (-1) + 2 \cdot (-1)\right)\\
&= 20 + s \cdot (-3).
\end{align*}

In der ersten Klammer stehen die Koordinaten des Startpunktes $T$, eingesetzt in die linke Seite der
Koordinatenform. In der zweiten Klammer steht das Skalarprodukt aus dem Normalenvektor und dem
Richtungsvektor:

\begin{equation*}
\vec{n} \cdot \vec{w}
= \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} \cdot \begin{pmatrix} 1 \\ -1 \\ -1 \end{pmatrix}
= 1 - 2 - 2 = -3.
\end{equation*}

Für die Richtung $\vec{u}$ der beiden anderen Geraden gilt dagegen

\begin{equation*}
\vec{n} \cdot \vec{u}
= \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
= 2 + 2 - 4 = 0.
\end{equation*}

Deshalb ist der Parameter bei $g_2$ und $g_3$ verschwunden. Auch in der Abbildung können wir das
sehen. Steht der Richtungsvektor senkrecht auf $\vec{n}$, kommen wir der Ebene beim Laufen weder näher
noch entfernen wir uns von ihr. Dann entscheidet allein der Startpunkt, ob wir die ganze Zeit in der
Ebene sind oder nie.

```{admonition} Lage mit dem Normalenvektor erkennen
:class: note
Gegeben sind eine Gerade $g$ mit dem Startpunkt $A$ und dem Richtungsvektor $\vec{a}$ sowie eine Ebene
$E$ mit dem Normalenvektor $\vec{n}$.

* Ist $\vec{n} \cdot \vec{a} \neq 0$, dann schneidet $g$ die Ebene $E$ in genau einem Punkt.
* Ist $\vec{n} \cdot \vec{a} = 0$ und liegt $A$ nicht in $E$, dann ist $g$ parallel zu $E$.
* Ist $\vec{n} \cdot \vec{a} = 0$ und liegt $A$ in $E$, dann liegt $g$ in $E$.
```

```{admonition} Stolperfalle: Skalarprodukt null heißt nicht senkrecht zur Ebene
:class: danger
Bei $\vec{n} \cdot \vec{a} = 0$ steht die Gerade senkrecht auf dem Normalenvektor, nicht auf der
Ebene. Senkrecht auf der Ebene steht sie, wenn $\vec{a}$ ein Vielfaches von $\vec{n}$ ist.
```

Wir testen das an einer zweiten Ebene $G$ mit der Gleichung $x + y = 5$. Die Koordinate $z$ kommt
nicht vor, also lautet ein Normalenvektor

\begin{equation*}
\vec{n}_G = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}.
\end{equation*}

*Wie liegen die Geraden $g_1$ und $g_2$ zu dieser Ebene?* Zuerst berechnen wir die beiden
Skalarprodukte:

\begin{align*}
\vec{n}_G \cdot \vec{w} &= 1 \cdot 1 + 1 \cdot (-1) + 0 \cdot (-1) = 0,\\
\vec{n}_G \cdot \vec{u} &= 1 \cdot 2 + 1 \cdot 1 + 0 \cdot (-2) = 3.
\end{align*}

Die Gerade $g_1$ hat also keinen einzelnen Schnittpunkt mit $G$. Ihr Startpunkt
$T = (4 \mid 4 \mid 4)$ liegt wegen $4 + 4 = 8 \neq 5$ nicht in $G$. Damit ist $g_1$ parallel zu $G$,
und wir mussten keine Gleichung lösen.

Die Gerade $g_2$ schneidet $G$, denn das Skalarprodukt ist nicht null. Um den Schnittpunkt zu finden,
setzen wir $x = 4 + 2s$ und $y = 4 + s$ ein:

\begin{align*}
& (4 + 2s) + (4 + s) \overset{!}{=} 5 && \mid \text{zusammenfassen}\\
\Rightarrow\quad & 8 + 3s = 5 && \mid -8\\
\Rightarrow\quad & 3s = -3 && \mid :3\\
\Rightarrow\quad & s = -1
\end{align*}

Der Parameter ist negativ, wir laufen also von $T$ aus entgegen der Richtung von $\vec{u}$:

\begin{equation*}
T + (-1) \cdot \vec{u}
= \begin{pmatrix} 4 \\ 4 \\ 4 \end{pmatrix} -
\begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
= \begin{pmatrix} 2 \\ 3 \\ 6 \end{pmatrix}.
\end{equation*}

Der Schnittpunkt ist $(2 \mid 3 \mid 6)$, und die Probe $2 + 3 = 5$ geht auf. Die beiden Geraden haben
ihre Rollen getauscht. Bei $E$ war $g_2$ parallel und $g_1$ hatte einen Schnittpunkt, bei $G$ ist es
umgekehrt. Ob eine Gerade parallel ist, hängt also immer von Gerade und Ebene gemeinsam ab.

Im folgenden Video geht es noch einmal um den Schnittpunkt. Den Teil zum Winkel zwischen Gerade und
Ebene brauchen wir hier nicht.

```{dropdown} Video "Schnitt und Winkel Gerade und Ebene" von MathePeter
<iframe width="560" height="315" src="https://www.youtube.com/embed/CqBSmBOd4xM"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Setzen wir eine Gerade in die Koordinatenform einer Ebene ein, bleibt eine Gleichung mit der einzigen
Unbekannten $s$ übrig. Wie viele Lösungen sie hat, verrät uns die Lage von Gerade und Ebene.

| Lage | $\vec{n} \cdot \vec{a}$ | Startpunkt | Gleichung für $s$ |
| :-- | :-- | :-- | :-- |
| $g$ schneidet $E$ | nicht null | beliebig | genau eine Lösung |
| $g$ ist parallel zu $E$ | null | liegt nicht in $E$ | keine Lösung |
| $g$ liegt in $E$ | null | liegt in $E$ | unendlich viele Lösungen |

Auf der Geraden $g_1$ haben wir die Ebene $E$ von $T$ aus nach drei Schritten mit $\vec{w}$ erreicht.
Dieser Weg ist $3 \cdot |\vec{w}| = 3 \cdot \sqrt{3} \approx 5.2$ lang. *Gibt es einen kürzeren Weg von
$T$ zur Ebene?* Im nächsten Kapitel suchen wir den kürzesten und berechnen damit den Abstand eines
Punktes von einer Ebene.
