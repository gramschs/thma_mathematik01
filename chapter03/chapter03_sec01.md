---
authors:
  - name: Simone Gramsch
---

# 3.1 Skalarprodukt

Im letzten Kapitel haben wir berechnet, wie lang die beiden Wege des Greifers sind.
Offen geblieben ist, welchen Winkel sie im Raum einschließen. Dafür lernen wir jetzt
eine neue Rechenart kennen, die aus zwei Vektoren eine Zahl macht. Im Maschinenbau
berechnen wir mit ihr zum Beispiel, welche Arbeit eine Kraft entlang eines Wegs
verrichtet.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können das **Skalarprodukt** berechnen und seine Rechenregeln
  anwenden.
* [ ] Sie können mit
  $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\varphi)$ den
  Winkel zwischen zwei Vektoren berechnen.
* [ ] Sie können am **Vorzeichen** des Skalarprodukts erkennen, ob der Winkel spitz
  oder stumpf ist.
```

## Passen zwei Richtungen zusammen?

Der Greifer startet in $P$. Er kann zuerst zur Prüfstation $Q$ fahren und von dort
weiter zur Ablage $A$, oder er fährt direkt von $P$ nach $A$. Den direkten Weg
nennen wir ab jetzt $\vec{w}$. In Metern gilt

\begin{equation*}
\vec{u} = \overrightarrow{PQ} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}, \quad
\vec{v} = \overrightarrow{QA} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}, \quad
\vec{w} = \overrightarrow{PA} = \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

```{figure} pics/zwei_wege_zur_ablage.svg
:name: fig_zwei_wege_zur_ablage
:width: 80%

Darstellung der beiden Wege von $P$ zur Ablage $A$, die im Punkt $P$ den Winkel
$\varphi$ einschließen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Bevor wir den Winkel $\varphi$ berechnen, stellen wir eine einfachere Frage. *Führen
$\vec{u}$ und $\vec{w}$ ungefähr in dieselbe Richtung oder eher gegeneinander?* Wir
vergleichen sie Achse für Achse und multiplizieren dafür die passenden Komponenten.
In Richtung der $x$-Achse geht es bei beiden nach rechts, und das Produkt
$0.6 \cdot 0.4 = 0.24$ ist positiv. In Richtung der $y$-Achse geht es bei beiden nach
hinten, und auch $0.2 \cdot 0.6 = 0.12$ ist positiv. Nach oben führt nur $\vec{w}$,
also trägt die $z$-Achse mit $0 \cdot 0.4 = 0$ nichts bei. Wir addieren die drei
Beiträge:

\begin{equation*}
0.6 \cdot 0.4 + 0.2 \cdot 0.6 + 0 \cdot 0.4 = 0.24 + 0.12 + 0 = 0.36.
\end{equation*}

Machen wir dasselbe mit $\vec{u}$ und $\vec{v}$, erhalten wir

\begin{equation*}
0.6 \cdot (-0.2) + 0.2 \cdot 0.4 + 0 \cdot 0.4 = -0.12 + 0.08 + 0 = -0.04.
\end{equation*}

In Richtung der $x$-Achse arbeiten die beiden Vektoren gegeneinander, denn
$\vec{u}$ führt nach rechts und $\vec{v}$ nach links. Dieser Beitrag ist negativ,
und er überwiegt. Eine positive Summe bedeutet also, dass die Richtungen eher
zusammenpassen, eine negative Summe, dass sie eher gegeneinander gehen. Diese Summe
bekommt einen eigenen Namen.

```{admonition} Was ist ... das Skalarprodukt?
:class: note
Das **Skalarprodukt** $\vec{a} \cdot \vec{b}$ zweier Vektoren $\vec{a}$ und
$\vec{b}$ ist die Summe der Produkte ihrer Komponenten:

\begin{equation*}
\vec{a} \cdot \vec{b}
= \begin{pmatrix} a_x \\ a_y \\ a_z \end{pmatrix} \cdot
\begin{pmatrix} b_x \\ b_y \\ b_z \end{pmatrix}
= a_x \cdot b_x + a_y \cdot b_y + a_z \cdot b_z.
\end{equation*}

Das Ergebnis ist eine reelle Zahl, also ein Skalar. In der Ebene fällt der letzte
Summand weg.
```

Mit der neuen Schreibweise haben wir oben $\vec{u} \cdot \vec{w} = 0.36$ und
$\vec{u} \cdot \vec{v} = -0.04$ berechnet. Für die dritte Kombination erhalten wir

\begin{equation*}
\vec{v} \cdot \vec{w}
= \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix} \cdot
\begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}
= -0.08 + 0.24 + 0.16 = 0.32.
\end{equation*}

Auch $\vec{v}$ und $\vec{w}$ passen also eher zusammen. Sie führen beide nach hinten
und nach oben.

```{admonition} Stolperfalle: Ein Malpunkt, drei Bedeutungen
:class: danger
Was der Malpunkt bedeutet, hängt davon ab, was links und rechts von ihm steht.

* Zahl mal Zahl ergibt eine Zahl: $3 \cdot 2 = 6$.
* Zahl mal Vektor ergibt einen Vektor: $3 \cdot \vec{u}$ ist dreimal so lang wie
  $\vec{u}$.
* Vektor mal Vektor ergibt eine Zahl: $\vec{u} \cdot \vec{w} = 0.36$.

Ein häufiger Fehler ist, beim Skalarprodukt die drei Produkte untereinander in eine
Spalte zu schreiben. Sie müssen noch addiert werden.
```

```{dropdown} Video "Skalarprodukt berechnen" von Einfach Mathe!
<iframe width="560" height="315" src="https://www.youtube.com/embed/EpOG1alQUz0"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Dürfen wir rechnen wie mit Zahlen?

Der direkte Weg ist die Summe der beiden Teilwege, es gilt
$\vec{w} = \vec{u} + \vec{v}$. *Können wir $\vec{u} \cdot \vec{w}$ dann auch aus den
Teilwegen berechnen?* Bei Zahlen würden wir die Klammer in
$\vec{u} \cdot (\vec{u} + \vec{v})$ einfach ausmultiplizieren. Wir probieren es aus.
Einen der beiden Summanden kennen wir schon, nämlich $\vec{u} \cdot \vec{v} = -0.04$.
Der andere ist

\begin{equation*}
\vec{u} \cdot \vec{u} = 0.6^2 + 0.2^2 + 0^2 = 0.4.
\end{equation*}

Die Summe ist $0.4 + (-0.04) = 0.36$, und das ist tatsächlich
$\vec{u} \cdot \vec{w}$. Das Ausmultiplizieren funktioniert, weil hinter dem
Skalarprodukt nur Produkte und Summen von reellen Zahlen stehen.

Nebenbei haben wir noch etwas entdeckt. In $\vec{u} \cdot \vec{u}$ werden die
Komponenten quadriert und addiert. Genau diese Summe steht beim Betrag unter der
Wurzel. Das Skalarprodukt eines Vektors mit sich selbst ist also das Quadrat seiner
Länge.

```{admonition} Rechenregeln für das Skalarprodukt
:class: note
Für alle Vektoren $\vec{a}$, $\vec{b}$ und $\vec{c}$ und alle reellen Zahlen $s$ gilt

\begin{align*}
\vec{a} \cdot \vec{b} &= \vec{b} \cdot \vec{a},\\
\vec{a} \cdot (\vec{b} + \vec{c}) &= \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c},\\
(s \cdot \vec{a}) \cdot \vec{b} &= s \cdot (\vec{a} \cdot \vec{b}),\\
\vec{a} \cdot \vec{a} &= |\vec{a}|^2.
\end{align*}
```

Die dritte Regel erspart uns Arbeit. Fährt der Greifer nur bis zur Hälfte des
direkten Wegs, müssen wir nicht neu mit Komponenten rechnen. Es ist

\begin{equation*}
\vec{u} \cdot \left(\frac{1}{2} \cdot \vec{w}\right)
= \frac{1}{2} \cdot (\vec{u} \cdot \vec{w}) = \frac{1}{2} \cdot 0.36 = 0.18.
\end{equation*}

Zur Probe rechnen wir mit den halbierten Komponenten nach und erhalten ebenfalls

\begin{equation*}
0.6 \cdot 0.2 + 0.2 \cdot 0.3 + 0 \cdot 0.2 = 0.12 + 0.06 + 0 = 0.18.
\end{equation*}

Mit den Regeln können wir auch das Quadrat der Länge einer Differenz
ausmultiplizieren:

\begin{align*}
|\vec{a} - \vec{b}|^2 &= (\vec{a} - \vec{b}) \cdot (\vec{a} - \vec{b})\\
&= \vec{a} \cdot \vec{a} - \vec{a} \cdot \vec{b} - \vec{b} \cdot \vec{a} + \vec{b} \cdot \vec{b}\\
&= |\vec{a}|^2 - 2 \cdot (\vec{a} \cdot \vec{b}) + |\vec{b}|^2.
\end{align*}

Das Ergebnis sieht aus wie die zweite binomische Formel. Wir brauchen es gleich für
den Winkel.

```{admonition} Stolperfalle: Klammern versetzen
:class: danger
Ein Assoziativgesetz gibt es für das Skalarprodukt nicht. In
$(\vec{u} \cdot \vec{w}) \cdot \vec{v}$ steht in der Klammer eine Zahl, und das
Ergebnis ist $0.36 \cdot \vec{v}$. In $\vec{u} \cdot (\vec{w} \cdot \vec{v})$ ist es
dagegen $0.32 \cdot \vec{u}$. Die beiden Vektoren haben nicht einmal dieselbe
Richtung.
```

```{dropdown} Video "Zusammenhang Skalarprodukt und Länge Vektor" von Mathehoch13
<iframe width="560" height="315" src="https://www.youtube.com/embed/Zjc7aI8cp4o"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Welchen Winkel schließen die beiden Wege ein?

*Verrät uns die Zahl ${0.36}$ schon, wie gut $\vec{u}$ und $\vec{w}$
zusammenpassen?* Noch nicht. Verdoppeln wir $\vec{w}$, verdoppelt sich auch das
Skalarprodukt, obwohl die Richtung gleich bleibt. Das Skalarprodukt hängt also auch
von den Längen ab. Um den Winkel zu finden, müssen wir beides trennen.

Die Punkte $P$, $Q$ und $A$ bilden ein Dreieck. Zwei seiner Seiten sind $\vec{u}$
und $\vec{w}$, und sie schließen den gesuchten Winkel $\varphi$ ein. Die dritte
Seite führt von $Q$ nach $A$ und ist die Differenz $\vec{w} - \vec{u}$. Das Quadrat
ihrer Länge können wir auf zwei Arten angeben, mit dem Kosinussatz und mit den
Rechenregeln für das Skalarprodukt:

\begin{align*}
|\vec{w} - \vec{u}|^2 &= |\vec{w}|^2 + |\vec{u}|^2 - 2 \cdot |\vec{u}| \cdot |\vec{w}| \cdot \cos(\varphi),\\
|\vec{w} - \vec{u}|^2 &= |\vec{w}|^2 + |\vec{u}|^2 - 2 \cdot (\vec{u} \cdot \vec{w}).
\end{align*}

Beide Zeilen stimmen bis auf den letzten Term überein. Also müssen auch die letzten
Terme gleich sein, und es bleibt
$\vec{u} \cdot \vec{w} = |\vec{u}| \cdot |\vec{w}| \cdot \cos(\varphi)$. Wir haben
dabei nur benutzt, dass die beiden Wege ein Dreieck bilden. Die Formel gilt aber auch,
wenn zwei Vektoren in dieselbe oder in entgegengesetzte Richtungen zeigen.

```{admonition} Skalarprodukt und Winkel
:class: note
Zwei Vektoren $\vec{a} \neq \vec{0}$ und $\vec{b} \neq \vec{0}$, die im selben Punkt
beginnen, schließen einen Winkel $\varphi$ mit $0^\circ \leq \varphi \leq 180^\circ$
ein. Es gilt

\begin{equation*}
\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\varphi)
\quad\text{ und damit }\quad
\cos(\varphi) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|}.
\end{equation*}
```

Jetzt berechnen wir den Winkel bei $P$. Wir brauchen dafür das Skalarprodukt
$\vec{u} \cdot \vec{w} = 0.36$ und die beiden Längen $|\vec{u}| = \sqrt{0.4}$ und
$|\vec{w}| = \sqrt{0.4^2 + 0.6^2 + 0.4^2} = \sqrt{0.68}$:

\begin{align*}
& \cos(\varphi) = \frac{0.36}{\sqrt{0.4} \cdot \sqrt{0.68}} \approx 0.6903 && \mid \arccos \text{ anwenden}\\[1ex]
\Rightarrow\quad & \varphi \approx 46.35^\circ.
\end{align*}

Damit ist die Frage beantwortet, die beiden Wege schließen in $P$ einen Winkel von
ungefähr $46^\circ$ ein. Mehrdeutig ist das Ergebnis nicht, denn der Arkuskosinus
liefert immer den Winkel zwischen $0^\circ$ und $180^\circ$, und genau diesen suchen
wir.

An der Prüfstation biegt der Greifer ab. *Wie groß ist die Richtungsänderung bei
$Q$?* Er kommt in Richtung $\vec{u}$ an und fährt in Richtung $\vec{v}$ weiter. Den
Winkel zwischen diesen beiden Richtungen nennen wir $\delta$. Um ihn zu berechnen,
brauchen wir noch die Länge

\begin{equation*}
|\vec{v}| = \sqrt{(-0.2)^2 + 0.4^2 + 0.4^2} = 0.6.
\end{equation*}

Zusammen mit $\vec{u} \cdot \vec{v} = -0.04$ erhalten wir

\begin{align*}
& \cos(\delta) = \frac{-0.04}{\sqrt{0.4} \cdot 0.6} \approx -0.1054 && \mid \arccos \text{ anwenden}\\[1ex]
\Rightarrow\quad & \delta \approx 96.05^\circ.
\end{align*}

Der Greifer ändert seine Richtung um mehr als einen rechten Winkel. Das hat schon
das negative Skalarprodukt angekündigt. Die Längen im Nenner sind immer positiv,
also haben $\vec{a} \cdot \vec{b}$ und $\cos(\varphi)$ dasselbe Vorzeichen.

```{admonition} Vorzeichen des Skalarprodukts
:class: note
* Ist $\vec{a} \cdot \vec{b} > 0$, dann ist $\varphi$ kleiner als $90^\circ$.
* Ist $\vec{a} \cdot \vec{b} < 0$, dann ist $\varphi$ größer als $90^\circ$.
```

Die nächste Abbildung zeigt das Dreieck so, als würden wir senkrecht daraufschauen.
Jetzt sind alle Winkel in ihrer wahren Größe zu sehen. Verlängern wir $\vec{u}$ über
$Q$ hinaus, erkennen wir auch die Richtungsänderung.

```{figure} pics/winkel_im_dreieck.svg
:name: fig_winkel_im_dreieck
:width: 90%

Darstellung des Dreiecks aus $P$, $Q$ und $A$ mit seinen drei Innenwinkeln und der
Richtungsänderung bei $Q$ (rot).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Winkel im Inneren des Dreiecks ist bei $Q$ ein anderer. Wir nennen ihn
$\varphi_Q$. Er liegt zwischen den Wegen von $Q$ nach $P$ und von $Q$ nach $A$, also
zwischen $-\vec{u}$ und $\vec{v}$.
Das Skalarprodukt wechselt dadurch nur sein Vorzeichen:

\begin{align*}
& \cos(\varphi_Q) = \frac{(-\vec{u}) \cdot \vec{v}}{|\vec{u}| \cdot |\vec{v}|} = \frac{0.04}{\sqrt{0.4} \cdot 0.6} \approx 0.1054 && \mid \arccos \text{ anwenden}\\[1ex]
\Rightarrow\quad & \varphi_Q \approx 83.95^\circ.
\end{align*}

```{admonition} Stolperfalle: Vektoren mit verschiedenen Startpunkten
:class: danger
Suchen wir den Innenwinkel eines Dreiecks, müssen beide Vektoren in dieser Ecke
beginnen. Bei $Q$ sind das $\overrightarrow{QP}$ und $\overrightarrow{QA}$. Nehmen
wir stattdessen $\overrightarrow{PQ}$ und $\overrightarrow{QA}$, erhalten wir
$96.05^\circ$ statt $83.95^\circ$. Beide Winkel zusammen ergeben immer $180^\circ$.
```

Für die Probe fehlt uns noch der Winkel $\varphi_A$ bei $A$. Dort beginnen
$-\vec{w}$ und $-\vec{v}$. Die beiden Minuszeichen heben sich im Skalarprodukt auf:

\begin{align*}
& \cos(\varphi_A) = \frac{\vec{v} \cdot \vec{w}}{|\vec{v}| \cdot |\vec{w}|} = \frac{0.32}{0.6 \cdot \sqrt{0.68}} \approx 0.6468 && \mid \arccos \text{ anwenden}\\[1ex]
\Rightarrow\quad & \varphi_A \approx 49.70^\circ.
\end{align*}

Die Winkelsumme im Dreieck stimmt, denn
$46.35^\circ + 83.95^\circ + 49.70^\circ = 180^\circ$.

```{dropdown} Video "Winkel zwischen zwei Vektoren" von Mathematrick
<iframe width="560" height="315" src="https://www.youtube.com/embed/vB9yjxpbDQ4"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Das Skalarprodukt macht aus zwei Vektoren eine Zahl. Wir berechnen es aus den
Komponenten und erhalten daraus Längen und Winkel, ohne etwas zeichnen oder messen
zu müssen.

| Gesucht | Formel |
| :-- | :-- |
| Skalarprodukt | $\vec{a} \cdot \vec{b} = a_x \cdot b_x + a_y \cdot b_y + a_z \cdot b_z$ |
| Betrag | $\lvert\vec{a}\rvert = \sqrt{\vec{a} \cdot \vec{a}}$ |
| Winkel | $\cos(\varphi) = \dfrac{\vec{a} \cdot \vec{b}}{\lvert\vec{a}\rvert \cdot \lvert\vec{b}\rvert}$ |

Ein positives Skalarprodukt gehört zu einem Winkel unter $90^\circ$, ein negatives
zu einem Winkel über $90^\circ$. *Und was bedeutet es, wenn das Skalarprodukt genau
null ist?* Dieser Fall ist so nützlich, dass wir ihm das nächste Kapitel widmen.
