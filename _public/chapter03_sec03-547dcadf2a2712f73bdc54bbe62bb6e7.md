---
authors:
  - name: Simone Gramsch
---

# 3.3 Vektorprodukt

Mit dem Skalarprodukt können wir prüfen, ob zwei Vektoren senkrecht aufeinander stehen.
Offen geblieben ist, wie wir eine Richtung finden, die auf zwei Vektoren zugleich
senkrecht steht. Dafür lernen wir jetzt das Vektorprodukt kennen. Im Gegensatz zum
Skalarprodukt ist das Ergebnis dieser Verknüpfung ein Vektor. Im Maschinenbau berechnen
wir mit ihm zum Beispiel Drehmomente.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können das **Vektorprodukt** in Komponenten berechnen.
* [ ] Sie kennen die Rechenregeln des Vektorprodukts, insbesondere
  $\vec{a} \times \vec{b} = -\vec{b} \times \vec{a}$.
* [ ] Sie können Richtung und Länge von $\vec{a} \times \vec{b}$ geometrisch
  deuten.
```

## Von wo sehen wir beide Wege unverzerrt?

Der Greifer fährt mit $\vec{u}$ von $P$ zur Prüfstation $Q$ und mit $\vec{v}$ weiter zur
Ablage $A$. Der direkte Weg von $P$ nach $A$ ist $\vec{w}$. In Metern gilt

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}, \quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}, \quad
\vec{w} = \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

Eine zweite Kamera soll beide Wege so filmen, dass alle Längen und Winkel unverzerrt zu
sehen sind. Dafür muss sie senkrecht auf das Dreieck $PQA$ schauen. *In welcher Richtung
müssen wir sie aufstellen?* Wir suchen einen Vektor $\vec{n}$, der sowohl auf $\vec{u}$
als auch auf $\vec{v}$ senkrecht steht.

```{figure} pics/blickrichtung_kamera.svg
:name: fig_blickrichtung_kamera
:width: 90%

Darstellung der Kamera, die in der Richtung $\vec{n}$ steht und senkrecht auf das Dreieck
$PQA$ schaut.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Beide Skalarprodukte müssen null sein, also $\vec{u} \cdot \vec{n} = 0$ und
$\vec{v} \cdot \vec{n} = 0$. Das sind zwei Gleichungen für die drei Komponenten von
$\vec{n}$. Weil es uns nur auf die Richtung ankommt und nicht auf die Länge, probieren
wir es mit der ersten Komponente $n_x = 2$. Die erste Gleichung liefert dann $n_y$:

\begin{align*}
& 0.6 \cdot 2 + 0.2 \cdot n_y + 0 \cdot n_z = 0 && \mid \text{ausrechnen}\\
\Rightarrow\quad & 1.2 + 0.2 n_y = 0 && \mid -1.2\\
\Rightarrow\quad & 0.2 n_y = -1.2 && \mid :0.2\\
\Rightarrow\quad & n_y = -6.
\end{align*}

Damit gehen wir in die zweite Gleichung und erhalten $n_z$:

\begin{align*}
& -0.2 \cdot 2 + 0.4 \cdot (-6) + 0.4 \cdot n_z = 0 && \mid \text{ausrechnen}\\
\Rightarrow\quad & -2.8 + 0.4 n_z = 0 && \mid +2.8\\
\Rightarrow\quad & 0.4 n_z = 2.8 && \mid :0.4\\
\Rightarrow\quad & n_z = 7.
\end{align*}

Zur Probe setzen wir alle drei Komponenten in beide Gleichungen ein:

\begin{align*}
\vec{u} \cdot \vec{n} &= 0.6 \cdot 2 + 0.2 \cdot (-6) + 0 \cdot 7 = 1.2 - 1.2 + 0 = 0,\\
\vec{v} \cdot \vec{n} &= -0.2 \cdot 2 + 0.4 \cdot (-6) + 0.4 \cdot 7 = -0.4 - 2.4 + 2.8 = 0.
\end{align*}

Die Kamera steht also von $Q$ aus gesehen etwas weiter rechts, ein Stück näher bei uns
und oberhalb des Tisches. Jedes Vielfache von $\vec{n}$ außer dem Nullvektor steht
ebenfalls senkrecht auf beiden Wegen.

*Müssen wir dafür jedes Mal Gleichungen lösen?* Nein, wir können eine passende Richtung
direkt aus den Komponenten von $\vec{u}$ und $\vec{v}$ berechnen. Für jede neue
Komponente nehmen wir die Zahlen aus den beiden anderen Zeilen, multiplizieren sie über
Kreuz und subtrahieren:

\begin{equation*}
\begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} \times
\begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix}
0.2 \cdot 0.4 - 0 \cdot 0.4 \\
0 \cdot (-0.2) - 0.6 \cdot 0.4 \\
0.6 \cdot 0.4 - 0.2 \cdot (-0.2)
\end{pmatrix}
= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix}
= 0.04 \cdot \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix}.
\end{equation*}

Das Ergebnis ist ein Vielfaches von $\vec{n}$ und hat damit genau die gesuchte Richtung.

```{admonition} Was ist ... das Vektorprodukt?
:class: note
Das **Vektorprodukt** $\vec{a} \times \vec{b}$ zweier Vektoren $\vec{a}$ und $\vec{b}$ im
Raum ist der Vektor

\begin{equation*}
\vec{a} \times \vec{b}
= \begin{pmatrix} a_x \\ a_y \\ a_z \end{pmatrix} \times
\begin{pmatrix} b_x \\ b_y \\ b_z \end{pmatrix}
= \begin{pmatrix}
a_y \cdot b_z - a_z \cdot b_y \\
a_z \cdot b_x - a_x \cdot b_z \\
a_x \cdot b_y - a_y \cdot b_x
\end{pmatrix}.
\end{equation*}

Wegen des Zeichens $\times$ heißt es auch **Kreuzprodukt**. Das Vektorprodukt gibt es nur
im Raum, nicht in der Ebene.
```

Die Formel ist leider nicht ganz einfach zu merken. Statt sie auswendig zu lernen, nutzen
wir ein Schema. Wir schreiben $\vec{u}$ und $\vec{v}$ nebeneinander und wiederholen
darunter die erste und die zweite Zeile. Dann beginnen wir in der zweiten Zeile und
multiplizieren dreimal über Kreuz. Das Produkt von links oben nach rechts unten zählt
positiv, das Produkt von links unten nach rechts oben ziehen wir ab.

```{figure} pics/rechenschema_vektorprodukt.svg
:name: fig_rechenschema_vektorprodukt
:width: 90%

Darstellung des Rechenschemas für $\vec{u} \times \vec{v}$ mit einem Kreuz für jede
Komponente.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

```{admonition} Stolperfalle: Das Vorzeichen in der mittleren Zeile
:class: danger
In der mittleren Zeile beginnen wir mit $a_z \cdot b_x$ und nicht mit $a_x \cdot b_z$.
Vertauschen wir die beiden Produkte, erhalten wir ${0.24}$ statt ${-0.24}$. Den Fehler finden
wir mit dem Skalarprodukt, denn

\begin{equation*}
0.6 \cdot 0.08 + 0.2 \cdot 0.24 + 0 \cdot 0.28 = 0.048 + 0.048 + 0 = 0.096
\end{equation*}

ist nicht null. Diese Probe mit beiden Vektoren lohnt sich nach jedem Vektorprodukt.
```

Im folgenden Video werden zwei Merkregeln vorgestellt. Dort ist vom Kreuzprodukt die
Rede, gemeint ist dasselbe.

```{dropdown} Video "Kreuzprodukt zweier Vektoren" von VisualX
<iframe width="560" height="315" src="https://www.youtube.com/embed/tg9oiUPdrFc"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Dürfen wir die Reihenfolge vertauschen?

Für das Vektorprodukt gelten einige Rechenregeln, die zuerst ungewohnt sind. *Was
passiert zum Beispiel, wenn wir mit $\vec{v}$ beginnen?* Wir rechnen es nach:

\begin{equation*}
\vec{v} \times \vec{u}
= \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix} \times
\begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
= \begin{pmatrix}
0.4 \cdot 0 - 0.4 \cdot 0.2 \\
0.4 \cdot 0.6 - (-0.2) \cdot 0 \\
-0.2 \cdot 0.2 - 0.4 \cdot 0.6
\end{pmatrix}
= \begin{pmatrix} -0.08 \\ 0.24 \\ -0.28 \end{pmatrix}.
\end{equation*}

Das ist der Gegenvektor zu $\vec{u} \times \vec{v}$. Auch er steht senkrecht auf beiden
Wegen, aber seine dritte Komponente ist negativ. Eine Kamera in dieser Richtung würde von
unten gegen die Tischplatte schauen. Das Minuszeichen ist kein Zufall. Vertauschen wir
die Vektoren, tauschen in jeder Komponente die beiden Produkte ihre Plätze, und aus der
Differenz wird ihr Negatives.

*Und was passiert, wenn wir statt $\vec{v}$ den direkten Weg $\vec{w}$ nehmen?* Wir
erhalten

\begin{equation*}
\vec{u} \times \vec{w}
= \begin{pmatrix}
0.2 \cdot 0.4 - 0 \cdot 0.6 \\
0 \cdot 0.4 - 0.6 \cdot 0.4 \\
0.6 \cdot 0.6 - 0.2 \cdot 0.4
\end{pmatrix}
= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix},
\end{equation*}

also dasselbe wie $\vec{u} \times \vec{v}$. Das liegt daran, dass der direkte Weg die
Summe der beiden Teilwege ist, $\vec{w} = \vec{u} + \vec{v}$. Wir dürfen die Klammer
ausmultiplizieren, und das Vektorprodukt von $\vec{u}$ mit sich selbst ist der
Nullvektor:

\begin{equation*}
\vec{u} \times \vec{w}
= \vec{u} \times (\vec{u} + \vec{v})
= \vec{u} \times \vec{u} + \vec{u} \times \vec{v}
= \vec{0} + \vec{u} \times \vec{v}.
\end{equation*}

```{admonition} Rechenregeln für das Vektorprodukt
:class: note
Für alle Vektoren $\vec{a}$, $\vec{b}$ und $\vec{c}$ im Raum und alle reellen Zahlen $s$
gilt

\begin{align*}
\vec{a} \times \vec{b} &= -\vec{b} \times \vec{a},\\
\vec{a} \times (\vec{b} + \vec{c}) &= \vec{a} \times \vec{b} + \vec{a} \times \vec{c},\\
(s \cdot \vec{a}) \times \vec{b} &= \vec{a} \times (s \cdot \vec{b}) = s \cdot (\vec{a} \times \vec{b}),\\
\vec{a} \times \vec{a} &= \vec{0}.
\end{align*}

Die erste Regel heißt **Antikommutativgesetz**.
```

Die dritte Regel hilft uns, die vielen Dezimalzahlen loszuwerden. Aus $\vec{u}$ und
$\vec{v}$ ziehen wir jeweils den Faktor ${0.2}$ heraus und rechnen dann nur noch mit ganzen
Zahlen:

\begin{align*}
\vec{u} \times \vec{v}
&= \left(0.2 \cdot \begin{pmatrix} 3 \\ 1 \\ 0 \end{pmatrix}\right) \times
\left(0.2 \cdot \begin{pmatrix} -1 \\ 2 \\ 2 \end{pmatrix}\right)
= 0.2 \cdot 0.2 \cdot
\begin{pmatrix}
1 \cdot 2 - 0 \cdot 2 \\
0 \cdot (-1) - 3 \cdot 2 \\
3 \cdot 2 - 1 \cdot (-1)
\end{pmatrix}\\[1ex]
&= 0.04 \cdot \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix}.
\end{align*}

Das stimmt mit dem Ergebnis aus dem ersten Abschnitt überein. Brauchen wir nur die
Richtung, können wir den Faktor ${0.04}$ sogar weglassen.

```{admonition} Stolperfalle: Klammern versetzen
:class: danger
Ein Assoziativgesetz gibt es auch für das Vektorprodukt nicht. Es ist
$(\vec{u} \times \vec{u}) \times \vec{v} = \vec{0} \times \vec{v} = \vec{0}$, aber

\begin{equation*}
\vec{u} \times (\vec{u} \times \vec{v})
= \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} \times
\begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix}
= \begin{pmatrix} 0.056 \\ -0.168 \\ -0.16 \end{pmatrix}.
\end{equation*}

Bei mehreren Vektorprodukten müssen wir also immer Klammern setzen.
```

## Wohin zeigt das Vektorprodukt, und wie lang ist es?

Für den Greifer steht $\vec{u} \times \vec{v}$ senkrecht auf beiden Wegen. Das könnte auch
Zufall gewesen sein. Schauen wir uns also allgemein an, was das Skalarprodukt von
$\vec{a}$ und $\vec{a} \times \vec{b}$ ergibt:

\begin{align*}
\vec{a} \cdot (\vec{a} \times \vec{b})
&= a_x \cdot (a_y b_z - a_z b_y) + a_y \cdot (a_z b_x - a_x b_z) + a_z \cdot (a_x b_y - a_y b_x)\\
&= a_x a_y b_z - a_x a_z b_y + a_y a_z b_x - a_x a_y b_z + a_x a_z b_y - a_y a_z b_x\\
&= 0.
\end{align*}

Jeder Term kommt einmal mit Plus und einmal mit Minus vor, deshalb bleibt nichts übrig.
Die Rechnung mit $\vec{b}$ funktioniert genauso und ergibt ebenfalls null.

Senkrecht auf beiden Wegen stehen allerdings zwei Richtungen, eine nach oben und eine nach
unten. *Welche davon liefert uns $\vec{u} \times \vec{v}$?* Das verrät die rechte Hand. Der
Daumen zeigt in Richtung des ersten Vektors $\vec{u}$ und der Zeigefinger in Richtung des
zweiten Vektors $\vec{v}$. Der Mittelfinger, den wir senkrecht zu beiden abspreizen, zeigt
dann in Richtung von $\vec{u} \times \vec{v}$.

```{figure} pics/rechte_hand_regel.svg
:name: fig_rechte_hand_regel
:width: 80%

Darstellung der beiden Richtungen, die senkrecht auf $\vec{u}$ und $\vec{v}$ stehen, mit
der Zuordnung der Finger der rechten Hand.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Das passt zu den Koordinatenachsen. Zeigt der Daumen in Richtung der $x$-Achse und der
Zeigefinger in Richtung der $y$-Achse, dann zeigt der Mittelfinger in Richtung der
$z$-Achse. Die Formel liefert dasselbe:

\begin{equation*}
\vec{e}_x \times \vec{e}_y
= \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} \times
\begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}
= \begin{pmatrix} 0 \cdot 0 - 0 \cdot 1 \\ 0 \cdot 0 - 1 \cdot 0 \\ 1 \cdot 1 - 0 \cdot 0 \end{pmatrix}
= \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}
= \vec{e}_z.
\end{equation*}

Jetzt fehlt noch die Länge. Aus den Komponenten erhalten wir

\begin{equation*}
|\vec{u} \times \vec{v}| = \sqrt{0.08^2 + (-0.24)^2 + 0.28^2} = \sqrt{0.1424} \approx 0.377.
\end{equation*}

*Hängt diese Zahl mit den Längen von $\vec{u}$ und $\vec{v}$ und mit ihrem Winkel
zusammen?* Beim Skalarprodukt haben wir die beiden Längen mit dem Kosinus des Winkels
multipliziert. Wir probieren dasselbe mit dem Sinus. Die Längen sind
$|\vec{u}| = \sqrt{0.4}$ und $|\vec{v}| = 0.6$, und die beiden Vektoren schließen einen
Winkel von $96.05^\circ$ ein:

\begin{equation*}
|\vec{u}| \cdot |\vec{v}| \cdot \sin(96.05^\circ)
\approx \sqrt{0.4} \cdot 0.6 \cdot 0.9944 \approx 0.377.
\end{equation*}

Beide Ergebnisse stimmen überein. Das gilt nicht nur für den Greifer, sondern für alle
Vektoren im Raum. Den allgemeinen Nachweis lassen wir hier weg.

```{admonition} Geometrische Bedeutung des Vektorprodukts
:class: note
Die Vektoren $\vec{a} \neq \vec{0}$ und $\vec{b} \neq \vec{0}$ schließen den Winkel
$\varphi$ ein. Für die Länge ihres Vektorprodukts gilt

\begin{equation*}
|\vec{a} \times \vec{b}| = |\vec{a}| \cdot |\vec{b}| \cdot \sin(\varphi).
\end{equation*}

Ist $\vec{a} \times \vec{b}$ nicht der Nullvektor, dann gilt für seine Richtung:

* $\vec{a} \times \vec{b}$ steht senkrecht auf $\vec{a}$ und senkrecht auf $\vec{b}$.
* $\vec{a}$, $\vec{b}$ und $\vec{a} \times \vec{b}$ bilden in dieser Reihenfolge ein
  Rechtssystem.
```

Bei festen Längen ist das Vektorprodukt am längsten, wenn die beiden Vektoren senkrecht
aufeinander stehen, denn $\sin(90^\circ) = 1$. Der Greifer kommt diesem Fall mit
$96.05^\circ$ schon sehr nahe. Zeigen die Vektoren in dieselbe oder in entgegengesetzte
Richtungen, ist der Sinus null. Dann ist das Vektorprodukt der Nullvektor. Das muss so
sein, denn in diesem Fall gibt es sehr viele Richtungen, die auf beiden senkrecht stehen,
und keine davon ist ausgezeichnet.

```{admonition} Stolperfalle: Den Winkel mit dem Vektorprodukt berechnen
:class: danger
Lösen wir die Formel für die Länge nach dem Winkel auf, erhalten wir für $\vec{u}$ und
$\vec{v}$

\begin{equation*}
\arcsin\left(\frac{\sqrt{0.1424}}{\sqrt{0.4} \cdot 0.6}\right) \approx 83.95^\circ.
\end{equation*}

Richtig sind aber $96.05^\circ$. Beide Winkel haben denselben Sinus, und der Taschenrechner
zeigt immer den spitzen Winkel an. Winkel zwischen Vektoren berechnen wir deshalb mit dem
Skalarprodukt.
```

## Zusammenfassung und Ausblick

Das Vektorprodukt macht aus zwei Vektoren im Raum einen neuen Vektor, der auf beiden
senkrecht steht. Damit wissen wir, wo wir die zweite Kamera aufstellen müssen. Die
Tabelle stellt die beiden Produkte gegenüber.

| | Skalarprodukt $\vec{a} \cdot \vec{b}$ | Vektorprodukt $\vec{a} \times \vec{b}$ |
| :-- | :-- | :-- |
| Ergebnis | Zahl | Vektor |
| Vertauschen | $\vec{b} \cdot \vec{a} = \vec{a} \cdot \vec{b}$ | $\vec{b} \times \vec{a} = -\vec{a} \times \vec{b}$ |
| Mit sich selbst | $\vec{a} \cdot \vec{a} = \lvert\vec{a}\rvert^2$ | $\vec{a} \times \vec{a} = \vec{0}$ |
| Winkel | $\vec{a} \cdot \vec{b} = \lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert \cdot \cos(\varphi)$ | $\lvert\vec{a} \times \vec{b}\rvert = \lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert \cdot \sin(\varphi)$ |

Eine Kleinigkeit haben wir bisher übergangen. Beim Vektorprodukt multiplizieren wir Meter
mit Metern, also hat seine Länge die Einheit Quadratmeter. *Welche Fläche ist
$0.377~\text{m}^2$ groß?* Das klären wir im nächsten Kapitel.
