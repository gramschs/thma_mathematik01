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
Ablage $A$. In Metern gilt

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Eine zweite Kamera soll diese Wege unverzerrt filmen. Dafür muss sie senkrecht auf das
Dreieck $PQA$ schauen. *In welcher Richtung müssen wir sie aufstellen?* Wir suchen einen
Vektor $\vec{n}$, der auf $\vec{u}$ und auf $\vec{v}$ senkrecht steht.

```{figure} pics/blickrichtung_kamera.svg
:name: fig_blickrichtung_kamera
:width: 90%

Darstellung der Kamera, die in der Richtung $\vec{n}$ steht und senkrecht auf das Dreieck
$PQA$ schaut, von links gesehen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Beide Skalarprodukte müssen null sein. Weil es nur auf die Richtung ankommt, probieren wir
es mit der ersten Komponente $n_x = 2$. Aus $\vec{u} \cdot \vec{n} = 0$ folgt dann $n_y$ und
damit aus $\vec{v} \cdot \vec{n} = 0$ auch $n_z$:

\begin{align*}
& 0.6 \cdot 2 + 0.2 \cdot n_y = 0 && \mid -1.2 \text{, dann } :0.2\\
\Rightarrow\quad & n_y = -6,\\[1ex]
& -0.2 \cdot 2 + 0.4 \cdot (-6) + 0.4 \cdot n_z = 0 && \mid +2.8 \text{, dann } :0.4\\
\Rightarrow\quad & n_z = 7.
\end{align*}

Die Probe geht auf, denn $1.2 - 1.2 = 0$ und $-0.4 - 2.4 + 2.8 = 0$. *Müssen wir dafür
jedes Mal Gleichungen lösen?* Nein, eine passende Richtung können wir direkt berechnen. Für
jede neue Komponente multiplizieren wir die Zahlen aus den beiden anderen Zeilen über Kreuz
und subtrahieren:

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

Das ist ein Vielfaches von $\vec{n}$ und hat damit genau die gesuchte Richtung.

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

Die Formel ist leider nicht ganz einfach zu merken. Uns hilft ein Schema: Wir wiederholen
unter den Vektoren die erste und die zweite Zeile, beginnen in der zweiten Zeile und
multiplizieren dreimal über Kreuz.

```{figure} pics/rechenschema_vektorprodukt.svg
:name: fig_rechenschema_vektorprodukt
:width: 90%

Darstellung des Rechenschemas für $\vec{u} \times \vec{v}$ mit einem Kreuz für jede
Komponente.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Viele Rechenfehler deckt eine schnelle Probe auf. Das Skalarprodukt des Ergebnisses mit
beiden Vektoren muss null sein:

\begin{align*}
\vec{u} \cdot (\vec{u} \times \vec{v}) &= 0.048 - 0.048 + 0 = 0,\\
\vec{v} \cdot (\vec{u} \times \vec{v}) &= -0.016 - 0.096 + 0.112 = 0.
\end{align*}

Die Probe prüft nur die rechten Winkel. Einen falschen Faktor oder ein Ergebnis mit
umgekehrtem Vorzeichen bemerkt sie nicht.

```{dropdown} Video "Kreuzprodukt zweier Vektoren" von VisualX
<iframe width="560" height="315" src="https://www.youtube.com/embed/tg9oiUPdrFc"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Dürfen wir die Reihenfolge vertauschen?

Beginnen wir mit $\vec{v}$ statt mit $\vec{u}$, tauschen in jeder Komponente die beiden
Produkte ihre Plätze. Aus jeder Differenz wird ihr Negatives:

\begin{equation*}
\vec{v} \times \vec{u}
= \begin{pmatrix} -0.08 \\ 0.24 \\ -0.28 \end{pmatrix}
= -\vec{u} \times \vec{v}.
\end{equation*}

Auch dieser Vektor steht senkrecht auf beiden Wegen, aber er zeigt nach unten. Die Kamera
würde von unten gegen die Tischplatte schauen. Auf die Reihenfolge kommt es also an.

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

Mit der dritten Regel werden wir die vielen Dezimalzahlen los. Wir ziehen aus beiden
Vektoren den Faktor ${0.2}$ heraus und rechnen mit ganzen Zahlen:

\begin{equation*}
\vec{u} \times \vec{v}
= 0.2 \cdot 0.2 \cdot
\begin{pmatrix} 3 \\ 1 \\ 0 \end{pmatrix} \times
\begin{pmatrix} -1 \\ 2 \\ 2 \end{pmatrix}
= 0.04 \cdot \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix}.
\end{equation*}

```{admonition} Stolperfalle: Klammern versetzen
:class: danger
Ein Assoziativgesetz gibt es für das Vektorprodukt nicht. Zum Beispiel ist
$(\vec{u} \times \vec{u}) \times \vec{v} = \vec{0}$, aber
$\vec{u} \times (\vec{u} \times \vec{v})$ ist nicht der Nullvektor. Bei mehreren
Vektorprodukten müssen wir also immer Klammern setzen.
```

## Wohin zeigt das Vektorprodukt, und wie lang ist es?

Dass $\vec{u} \times \vec{v}$ senkrecht auf beiden Wegen steht, ist kein Zufall. In
$\vec{a} \cdot (\vec{a} \times \vec{b})$ heben sich immer alle Terme paarweise auf, und mit
$\vec{b}$ ist es genauso. Senkrecht auf beiden Wegen stehen aber zwei Richtungen. *Welche
davon liefert uns $\vec{u} \times \vec{v}$?* Das verrät die rechte Hand. Der Daumen zeigt in
Richtung von $\vec{u}$, der Zeigefinger in Richtung von $\vec{v}$. Der Mittelfinger, senkrecht
zu beiden abgespreizt, zeigt dann in Richtung von $\vec{u} \times \vec{v}$.

```{figure} pics/rechte_hand_regel.svg
:name: fig_rechte_hand_regel
:width: 80%

Darstellung der Ebene, in der $\vec{u}$ und $\vec{v}$ liegen, und der beiden dazu
senkrechten Richtungen mit der Zuordnung der Finger der rechten Hand.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Jetzt fehlt noch die Länge. Beim Skalarprodukt haben wir die beiden Längen mit dem Kosinus
des Winkels multipliziert. Hier ist es der Sinus. Für den Greifer mit $|\vec{u}| = \sqrt{0.4}$,
$|\vec{v}| = 0.6$ und dem Winkel $96.05^\circ$ liefern beide Rechenwege dasselbe:

\begin{align*}
|\vec{u} \times \vec{v}| &= \sqrt{0.08^2 + (-0.24)^2 + 0.28^2} = \sqrt{0.1424} \approx 0.377,\\
|\vec{u}| \cdot |\vec{v}| \cdot \sin(96.05^\circ) &\approx \sqrt{0.4} \cdot 0.6 \cdot 0.9944 \approx 0.377.
\end{align*}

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
  Rechtssystem. Daumen und Zeigefinger der rechten Hand müssen dabei keinen rechten
  Winkel bilden.
```

Bei festen Längen ist das Vektorprodukt am längsten, wenn die Vektoren senkrecht aufeinander
stehen, denn $\sin(90^\circ) = 1$. Zeigen sie in dieselbe oder in entgegengesetzte
Richtungen, ist der Sinus null und das Vektorprodukt der Nullvektor.

```{admonition} Stolperfalle: Den Winkel mit dem Vektorprodukt berechnen
:class: danger
Lösen wir die Formel nach dem Winkel auf, liefert der Arkussinus für $\vec{u}$ und $\vec{v}$
ungefähr $83.95^\circ$. Richtig sind aber $96.05^\circ$. Beide Winkel haben denselben Sinus,
und der Arkussinus liefert hier nie einen Winkel über $90^\circ$. Winkel berechnen wir
deshalb mit dem Skalarprodukt.
```

## Zusammenfassung und Ausblick

Das Vektorprodukt macht aus zwei Vektoren im Raum einen neuen Vektor. Sind die beiden
nicht parallel, steht er senkrecht auf ihnen. So wissen wir, wo wir die zweite Kamera
aufstellen müssen.

| | Skalarprodukt $\vec{a} \cdot \vec{b}$ | Vektorprodukt $\vec{a} \times \vec{b}$ |
| :-- | :-- | :-- |
| Ergebnis | Zahl | Vektor |
| Vertauschen | $\vec{b} \cdot \vec{a} = \vec{a} \cdot \vec{b}$ | $\vec{b} \times \vec{a} = -\vec{a} \times \vec{b}$ |
| Winkel | $\vec{a} \cdot \vec{b} = \lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert \cdot \cos(\varphi)$ | $\lvert\vec{a} \times \vec{b}\rvert = \lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert \cdot \sin(\varphi)$ |

Weil wir Meter mit Metern multiplizieren, hat die Länge des Vektorprodukts die Einheit
Quadratmeter. *Welche Fläche ist $0.377~\text{m}^2$ groß?* Das klären wir im nächsten
Kapitel.
