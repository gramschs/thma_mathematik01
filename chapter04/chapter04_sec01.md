---
authors:
  - name: Simone Gramsch
---

# 4.1 Punkte und Geraden

Am Ende des letzten Kapitels stand die Frage, welche Punkte wir von einem Punkt $P$ aus
erreichen, wenn nur Vielfache eines einzigen Vektors $\vec{u}$ erlaubt sind. Diese Punkte bilden
eine Gerade. Jetzt lösen wir uns vom Greifer und beschreiben Geraden im Raum mit einer
Gleichung. Im Maschinenbau stehen Geraden zum Beispiel für Bohrachsen, Werkstückkanten oder
Laserstrahlen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können die **Parameterdarstellung** einer Geraden aus einem Punkt und einem
  **Richtungsvektor** aufstellen.
* [ ] Sie können die Parameterdarstellung einer Geraden durch zwei Punkte aufstellen.
* [ ] Sie können mit der **Punktprobe** prüfen, ob ein Punkt auf einer Geraden
  liegt.
```

## Welche Punkte erreichen wir mit einer einzigen Richtung?

Wir starten im Punkt $P = (1 \mid 1 \mid 4)$ und dürfen uns nur in Richtung des Vektors

\begin{equation*}
\vec{u} = \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
\end{equation*}

bewegen, vorwärts oder rückwärts und beliebig weit. *Wo können wir landen?* Verschieben wir $P$
einmal um $\vec{u}$, kommen wir zum Punkt $Q = (3 \mid 2 \mid 2)$. Mit der Hälfte von $\vec{u}$
bleiben wir auf halber Strecke stehen:

\begin{equation*}
P + 0.5 \cdot \vec{u}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\begin{pmatrix} 1 \\ 0.5 \\ -1 \end{pmatrix}
= \begin{pmatrix} 2 \\ 1.5 \\ 3 \end{pmatrix}.
\end{equation*}

Mit dem Faktor ${-0.5}$ gehen wir von $P$ aus rückwärts und erreichen den Punkt
$(0 \mid 0.5 \mid 5)$.

```{figure} pics/gerade_parameter.svg
:name: fig_gerade_parameter
:width: 90%

Darstellung der Punkte, die wir von $P$ aus mit verschiedenen Vielfachen von $\vec{u}$
erreichen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Alle diese Punkte liegen auf einer Geraden. Umgekehrt erreichen wir jeden Punkt $X$ dieser
Geraden, indem wir bei $P$ starten und ein passendes Vielfaches von $\vec{u}$ addieren. Wir
schreiben

\begin{equation*}
X = P + s \cdot \vec{u}
\end{equation*}

mit einer reellen Zahl $s$. Für jeden Wert von $s$ erhalten wir einen anderen Punkt der Geraden.

```{admonition} Was ist ... die Parameterdarstellung einer Geraden?
:class: note
Eine **Gerade** $g$ durch den Punkt $P$ in Richtung des Vektors $\vec{u} \neq \vec{0}$ ist die
Menge aller Punkte

\begin{equation*}
g = \{X \mid X = P + s \cdot \vec{u}, \; s \in \mathbb{R}\}.
\end{equation*}

Dafür schreiben wir kurz

\begin{equation*}
g: X = P + s \cdot \vec{u}, \quad s \in \mathbb{R},
\end{equation*}

und nennen das die **Parameterdarstellung** der Geraden. Der Vektor $\vec{u}$ heißt
**Richtungsvektor**, die Zahl $s$ heißt **Parameter**.
```

Der Richtungsvektor darf nicht der Nullvektor sein, denn sonst kämen wir von $P$ nicht weg. In
unserem Beispiel lautet die Parameterdarstellung

\begin{equation*}
g: X = \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}, \quad s \in \mathbb{R}.
\end{equation*}

Zur Kontrolle setzen wir zwei Werte ein. Für $s = 0$ erhalten wir den Startpunkt $P$, und für
$s = 1$ ergibt sich

\begin{equation*}
\begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
1 \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
= \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix},
\end{equation*}

also der Punkt $Q$. Der Parameter sagt uns auch, wo auf der Geraden ein Punkt liegt. Für
$0 \leq s \leq 1$ erhalten wir genau die Strecke von $P$ nach $Q$. Für $s > 1$ liegt der Punkt
hinter $Q$ und für $s < 0$ auf der anderen Seite von $P$.

Das folgende Video erklärt die Parameterdarstellung einer Geraden. Für uns genügt der Teil bis zur
Zeitmarke 3:20 min, denn danach geht es um die Lage von Geraden zueinander.

```{dropdown} Video "Geraden im Raum" von Flip the Classroom
<iframe width="560" height="315" src="https://www.youtube.com/embed/qCRN2Qsm0D0"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie legen zwei Punkte eine Gerade fest?

Oft ist kein Richtungsvektor gegeben, sondern wir kennen nur zwei Punkte. Wir nehmen den Punkt
$R = (3 \mid 0 \mid 4)$ hinzu und suchen die Gerade $h$, die durch $Q$ und $R$ geht. *Woher
bekommen wir die Richtung?* Der Verbindungsvektor führt von einem Punkt zum anderen, also zeigt
er entlang der Geraden:

\begin{equation*}
\overrightarrow{QR} = R - Q
= \begin{pmatrix} 3 - 3 \\ 0 - 2 \\ 4 - 2 \end{pmatrix}
= \begin{pmatrix} 0 \\ -2 \\ 2 \end{pmatrix}.
\end{equation*}

Als Startpunkt wählen wir $Q$. Den Parameter nennen wir diesmal $t$, damit wir ihn nicht mit dem
Parameter der Geraden $g$ verwechseln:

\begin{equation*}
h: X = \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix} +
t \cdot \begin{pmatrix} 0 \\ -2 \\ 2 \end{pmatrix}, \quad t \in \mathbb{R}.
\end{equation*}

Für $t = 0$ erhalten wir $Q$ und für $t = 1$ den Punkt $(3 \mid 0 \mid 4)$, also $R$. Beide
Punkte liegen auf der Geraden.

```{figure} pics/geraden_durch_punkte.svg
:name: fig_geraden_durch_punkte
:width: 90%

Darstellung der Geraden $g$ durch $P$ und $Q$ und der Geraden $h$ durch $Q$ und $R$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

So gehen wir bei zwei Punkten immer vor.

```{admonition} Gerade durch zwei Punkte
:class: note
Die Gerade durch zwei verschiedene Punkte $P$ und $Q$ hat die Parameterdarstellung

\begin{equation*}
g: X = P + s \cdot \overrightarrow{PQ}, \quad s \in \mathbb{R}.
\end{equation*}

Für $s = 0$ erhalten wir $P$, für $s = 1$ erhalten wir $Q$.
```

*Hätten wir auch bei $R$ starten können?* Ja, denn jeder Punkt der Geraden eignet sich als
Startpunkt. Auch der Richtungsvektor darf ein anderer sein, solange er parallel zu
$\overrightarrow{QR}$ ist. Mit der Hälfte von $\overrightarrow{QR}$ werden die Zahlen sogar
einfacher:

\begin{equation*}
h: X = \begin{pmatrix} 3 \\ 0 \\ 4 \end{pmatrix} +
r \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}, \quad r \in \mathbb{R}.
\end{equation*}

Das ist dieselbe Gerade, obwohl die Gleichung anders aussieht. Zur Probe suchen wir den Punkt $Q$.
Bisher gehörte zu ihm der Parameter $t = 0$, jetzt ist es $r = -2$:

\begin{equation*}
\begin{pmatrix} 3 \\ 0 \\ 4 \end{pmatrix} +
(-2) \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}
= \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix}.
\end{equation*}

Eine Gerade hat also unendlich viele Parameterdarstellungen. Welcher Parameterwert zu einem Punkt
gehört, hängt davon ab, welche wir gewählt haben.

## Liegt ein Punkt auf der Geraden?

Zurück zur Geraden $g$ durch $P$ und $Q$. Gegeben sind die beiden Punkte
$A = (5 \mid 3 \mid 0)$ und $B = (5 \mid 3 \mid 1)$. *Liegen sie auf $g$?* In der
Parameterdarstellung steht $X$ für einen beliebigen Punkt der Geraden. Wir setzen für $X$ also den
Punkt $A$ ein und suchen den passenden Parameter $s$. Unser Ansatz lautet:

\begin{equation*}
\begin{pmatrix} 5 \\ 3 \\ 0 \end{pmatrix}
\overset{!}{=} \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}.
\end{equation*}

Wir fordern die Gleichheit und wissen noch nicht, ob es ein passendes $s$ gibt. Der Ansatz liefert
drei Gleichungen für eine einzige Zahl $s$. In jeder Zeile bringen wir zuerst die Zahl ohne $s$ auf
die linke Seite und teilen dann durch den Faktor vor $s$:

\begin{align*}
5 &= 1 + 2 \cdot s && \Rightarrow\quad 4 = 2 \cdot s && \Rightarrow\quad s = 2\\
3 &= 1 + 1 \cdot s && \Rightarrow\quad 2 = 1 \cdot s && \Rightarrow\quad s = 2\\
0 &= 4 - 2 \cdot s && \Rightarrow\quad -4 = -2 \cdot s && \Rightarrow\quad s = 2
\end{align*}

Alle drei Zeilen liefern denselben Wert, also liegt $A$ auf der Geraden $g$. Die Probe bestätigt
das:

\begin{equation*}
P + 2 \cdot \vec{u}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\begin{pmatrix} 4 \\ 2 \\ -4 \end{pmatrix}
= \begin{pmatrix} 5 \\ 3 \\ 0 \end{pmatrix}.
\end{equation*}

Wegen $s = 2 > 1$ liegt $A$ hinter $Q$, also nicht auf der Strecke von $P$ nach $Q$.

Der Punkt $B$ unterscheidet sich von $A$ nur in der $z$-Koordinate. Die ersten beiden Zeilen bleiben
deshalb gleich, nur die dritte ändert sich:

\begin{align*}
5 &= 1 + 2 \cdot s && \Rightarrow\quad 4 = 2 \cdot s && \Rightarrow\quad s = 2\\
3 &= 1 + 1 \cdot s && \Rightarrow\quad 2 = 1 \cdot s && \Rightarrow\quad s = 2\\
1 &= 4 - 2 \cdot s && \Rightarrow\quad -3 = -2 \cdot s && \Rightarrow\quad s = 1.5
\end{align*}

Die ersten beiden Zeilen passen zusammen, die dritte nicht. Es gibt also keinen Wert für $s$, der
alle drei Gleichungen erfüllt, und $B$ liegt nicht auf $g$.

```{figure} pics/punktprobe_gerade.svg
:name: fig_punktprobe_gerade
:width: 90%

Darstellung der Punkte $A$ und $B$ und der Geraden $g$ mit ihrer Projektion auf die $xy$-Ebene
(gestrichelt).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die Abbildung zeigt, was passiert ist. Von oben betrachtet sehen wir nur die $x$- und die
$y$-Koordinate, und dann scheint auch $B$ auf der Geraden zu liegen. Erst die dritte Zeile
verrät, dass $B$ über der Geraden schwebt.

```{admonition} Punktprobe bei einer Geraden
:class: note
So prüfen wir, ob ein Punkt $A$ auf der Geraden $g: X = P + s \cdot \vec{u}$ liegt:

1. Wir setzen $A$ für $X$ ein und fordern $A \overset{!}{=} P + s \cdot \vec{u}$.
2. Wir lösen jede Zeile einzeln nach $s$ auf. Kommt $s$ in einer Zeile nicht vor, prüfen wir nur, ob
   sie stimmt.
3. Gibt es einen Wert für $s$, der alle Zeilen erfüllt, liegt $A$ auf $g$. Sonst liegt $A$ nicht
   auf $g$.
```

Zum Schluss prüfen wir, ob $P$ auf der Geraden $h$ durch $Q$ und $R$ liegt. *Was machen wir, wenn
eine Komponente des Richtungsvektors null ist?* Wir verwenden die erste Darstellung von $h$ mit dem
Startpunkt $Q$ und setzen $P$ ein:

\begin{equation*}
\begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix}
\overset{!}{=} \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix} +
t \cdot \begin{pmatrix} 0 \\ -2 \\ 2 \end{pmatrix}.
\end{equation*}

Die erste Zeile lautet $1 = 3 + 0 \cdot t$, also $1 = 3$. Das ist falsch, egal welchen Wert wir für
$t$ wählen. Der Punkt $P$ liegt also nicht auf $h$, und die anderen beiden Zeilen müssen wir gar
nicht mehr prüfen. Bei einem Punkt mit der $x$-Koordinate ${3}$ stünde dort $3 = 3$. Diese Zeile wäre
für jedes $t$ erfüllt, und die anderen beiden Zeilen würden entscheiden.

## Zusammenfassung und Ausblick

Eine Gerade im Raum beschreiben wir mit einem Punkt und einem Richtungsvektor. Jeder Wert des
Parameters gehört zu genau einem Punkt der Geraden. Die Tabelle fasst zusammen, wie wir vorgehen.

| Aufgabe | So gehen wir vor |
| :-- | :-- |
| Gerade aus Punkt $P$ und Richtung $\vec{u}$ | $X = P + s \cdot \vec{u}$ |
| Gerade durch $P$ und $Q$ | $X = P + s \cdot \overrightarrow{PQ}$ |
| Punkt der Geraden berechnen | Wert für $s$ einsetzen |
| Punktprobe für $A$ | $A \overset{!}{=} P + s \cdot \vec{u}$ in allen Zeilen mit demselben $s$ |

Die Punkte $P$, $Q$ und $R$ liegen nicht auf einer gemeinsamen Geraden, sie bilden ein Dreieck.
*Wie beschreiben wir die Ebene, in der dieses Dreieck liegt?* Dafür reicht eine einzige Richtung
nicht mehr aus, und im nächsten Kapitel nehmen wir eine zweite hinzu.
