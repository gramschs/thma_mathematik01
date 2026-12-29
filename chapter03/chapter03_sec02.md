---
authors:
  - name: Simone Gramsch
---

# 3.2 Orthogonalität und Projektion

Im letzten Kapitel haben wir am Vorzeichen des Skalarprodukts erkannt, ob zwei
Vektoren einen spitzen oder einen stumpfen Winkel einschließen. Übrig geblieben ist
der Fall, dass das Skalarprodukt null ist. Mit ihm finden wir rechte Winkel und
können Vektoren in zwei zueinander senkrechte Teile zerlegen. Im Maschinenbau
zerlegen wir auf diese Weise zum Beispiel Kräfte.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können prüfen, ob zwei Vektoren **orthogonal** sind.
* [ ] Sie können die **senkrechte Projektion** eines Vektors auf einen anderen
  berechnen.
* [ ] Sie können die **Richtungswinkel** eines Vektors berechnen.
```

## Wann biegt der Greifer rechtwinklig ab?

Der Greifer fährt mit $\vec{u}$ von $P$ zur Prüfstation $Q$ und von dort mit
$\vec{v}$ weiter zur Ablage $A$. In Metern gilt

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Bei $Q$ ändert er seine Richtung um ungefähr $96^\circ$, also um etwas mehr als einen
rechten Winkel. *In welche Richtung müsste er losfahren, um genau rechtwinklig
abzubiegen?* Wir ändern nur die mittlere Komponente von $\vec{v}$ und nennen den
neuen Vektor $\vec{r}$:

\begin{equation*}
\vec{r} = \begin{pmatrix} -0.2 \\ t \\ 0.4 \end{pmatrix}.
\end{equation*}

Gesucht ist die Zahl $t$, für die $\vec{u}$ und $\vec{r}$ einen Winkel von
$90^\circ$ einschließen. Wegen $\cos(90^\circ) = 0$ ist dann

\begin{equation*}
\vec{u} \cdot \vec{r} = |\vec{u}| \cdot |\vec{r}| \cdot \cos(90^\circ) = 0.
\end{equation*}

Wir berechnen das Skalarprodukt aus den Komponenten und lösen nach $t$ auf:

\begin{align*}
& 0.6 \cdot (-0.2) + 0.2 \cdot t + 0 \cdot 0.4 = 0 && \mid \text{ausrechnen}\\
\Rightarrow\quad & -0.12 + 0.2t = 0 && \mid +0.12\\
\Rightarrow\quad & 0.2t = 0.12 && \mid :0.2\\
\Rightarrow\quad & t = 0.6.
\end{align*}

Die Probe geht auf, denn $0.6 \cdot (-0.2) + 0.2 \cdot 0.6 = -0.12 + 0.12 = 0$. Der
Greifer müsste also stärker nach hinten fahren, $0.6~\text{m}$ statt
$0.4~\text{m}$.

```{figure} pics/rechtwinklig_abbiegen.svg
:name: fig_rechtwinklig_abbiegen
:width: 65%

Darstellung des Wegs $\vec{v}$ zur Ablage und der Richtung $\vec{r}$, in die der
Greifer bei $Q$ rechtwinklig abbiegt, von oben gesehen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

*Gilt das auch umgekehrt, verrät uns also ein Skalarprodukt von null immer einen
rechten Winkel?* Wenn beide Vektoren eine Länge haben, kann das Produkt
$|\vec{a}| \cdot |\vec{b}| \cdot \cos(\varphi)$ nur null werden, wenn der Kosinus null
ist. Zwischen $0^\circ$ und $180^\circ$ passiert das nur bei $90^\circ$. Wir müssen den
Winkel also gar nicht ausrechnen, das Skalarprodukt genügt.

```{admonition} Was sind ... orthogonale Vektoren?
:class: note
Zwei Vektoren $\vec{a}$ und $\vec{b}$ heißen **orthogonal**, wenn ihr Skalarprodukt
null ist. Wir schreiben dafür $\vec{a} \perp \vec{b}$:

\begin{equation*}
\vec{a} \perp \vec{b} \quad\Leftrightarrow\quad \vec{a} \cdot \vec{b} = 0.
\end{equation*}

Ist keiner der beiden der Nullvektor, dann stehen sie senkrecht aufeinander, sie
schließen also einen Winkel von $90^\circ$ ein.
```

Für den Greifer gilt $\vec{u} \perp \vec{r}$, aber wegen
$\vec{u} \cdot \vec{v} = -0.04$ nicht $\vec{u} \perp \vec{v}$. Die Länge spielt für
den rechten Winkel keine Rolle. Fährt der Greifer nur halb so weit in Richtung
$\vec{r}$, ist das Skalarprodukt $\frac{1}{2} \cdot 0 = 0$.

Auch die Höhe können wir frei wählen. Weil $\vec{u}$ flach auf dem Tisch liegt, wird
die dritte Komponente von $\vec{r}$ mit null multipliziert. Im
Raum gibt es also viele verschiedene Richtungen, die auf $\vec{u}$ senkrecht stehen.

```{admonition} Stolperfalle: Das Skalarprodukt ist null, die Vektoren sind es nicht
:class: danger
Ist das Produkt zweier Zahlen null, dann muss mindestens eine der beiden Zahlen null
sein. Für das Skalarprodukt gilt das nicht. Es ist $\vec{u} \cdot \vec{r} = 0$,
obwohl weder $\vec{u}$ noch $\vec{r}$ der Nullvektor ist.
```

## Wie weit fährt die Kamera mit?

Eine Kamera soll den Greifer filmen. Sie bewegt sich auf einer Schiene, die von $P$
nach $Q$ führt, und schaut immer rechtwinklig zur Schiene. Jetzt fährt der Greifer
auf dem direkten Weg von $P$ nach $A$, also um

\begin{equation*}
\vec{w} = \overrightarrow{PA} = \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

*Wo steht die Kamera, wenn der Greifer bei $A$ ankommt?* Auf der Schiene kann sie sich
nur in Richtung von $\vec{u}$ bewegen. Ihr Standort $L$ ist also
$L = P + s \cdot \vec{u}$ mit einer Zahl $s$, die wir noch nicht kennen.

```{figure} pics/projektion_kamera.svg
:name: fig_projektion_kamera
:width: 90%

Darstellung der Schiene und des Kamerastandorts $L$, von dem aus $A$ rechtwinklig zur
Schiene liegt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Von der Kamera zum Greifer führt der Vektor $\vec{w} - s \cdot \vec{u}$. Weil die
Kamera rechtwinklig zur Schiene schaut, muss er orthogonal zu $\vec{u}$ sein. Das
Skalarprodukt der beiden ist also null. Mit $\vec{u} \cdot \vec{w} = 0.36$ und
$\vec{u} \cdot \vec{u} = 0.4$ erhalten wir

\begin{align*}
& \vec{u} \cdot (\vec{w} - s \cdot \vec{u}) = 0 && \mid \text{ausmultiplizieren}\\
\Rightarrow\quad & \vec{u} \cdot \vec{w} - s \cdot (\vec{u} \cdot \vec{u}) = 0 && \mid \text{einsetzen}\\
\Rightarrow\quad & 0.36 - 0.4s = 0 && \mid +0.4s\\
\Rightarrow\quad & 0.36 = 0.4s && \mid :0.4\\
\Rightarrow\quad & s = 0.9.
\end{align*}

Die Kamera hat dann genau ${90}$ Prozent der Schiene zurückgelegt. Den Weg des
Greifers haben wir damit in zwei Teile zerlegt. Der erste Teil verläuft parallel zur
Schiene, und wir nennen ihn $\vec{w}_\parallel$. Der zweite Teil steht senkrecht
darauf und heißt $\vec{w}_\perp$:

\begin{align*}
\vec{w}_\parallel &= 0.9 \cdot \vec{u}
= \begin{pmatrix} 0.54 \\ 0.18 \\ 0 \end{pmatrix},\\[1ex]
\vec{w}_\perp &= \vec{w} - \vec{w}_\parallel
= \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix} -
\begin{pmatrix} 0.54 \\ 0.18 \\ 0 \end{pmatrix}
= \begin{pmatrix} -0.14 \\ 0.42 \\ 0.4 \end{pmatrix}.
\end{align*}

Zur Probe prüfen wir den rechten Winkel:

\begin{equation*}
\vec{u} \cdot \vec{w}_\perp
= 0.6 \cdot (-0.14) + 0.2 \cdot 0.42 + 0 \cdot 0.4
= -0.084 + 0.084 + 0 = 0.
\end{equation*}

Den Standort der Kamera erhalten wir, indem wir $P = (0.8 \mid 0.3 \mid 0)$ um
$\vec{w}_\parallel$ verschieben:

\begin{equation*}
P + \vec{w}_\parallel
= \begin{pmatrix} 0.8 \\ 0.3 \\ 0 \end{pmatrix} +
\begin{pmatrix} 0.54 \\ 0.18 \\ 0 \end{pmatrix}
= \begin{pmatrix} 1.34 \\ 0.48 \\ 0 \end{pmatrix}.
\end{equation*}

Die Kamera steht also im Punkt $L = (1.34 \mid 0.48 \mid 0)$, kurz vor der
Prüfstation. Der Faktor ${0.9}$ ist der Quotient aus $\vec{u} \cdot \vec{w}$ und
$\vec{u} \cdot \vec{u}$. Genauso gehen wir bei anderen Vektoren vor.

```{admonition} Was ist ... die senkrechte Projektion?
:class: note
Die **senkrechte Projektion** $\vec{b}_\parallel$ eines Vektors $\vec{b}$ auf einen
Vektor $\vec{a} \neq \vec{0}$ ist der Teil von $\vec{b}$, der parallel zu $\vec{a}$
verläuft:

\begin{equation*}
\vec{b}_\parallel = \frac{\vec{a} \cdot \vec{b}}{\vec{a} \cdot \vec{a}} \cdot \vec{a}.
\end{equation*}

Der Rest

\begin{equation*}
\vec{b}_\perp = \vec{b} - \vec{b}_\parallel
\end{equation*}

ist orthogonal zu $\vec{a}$. Zusammen ergeben beide Teile wieder den ganzen Vektor,
also $\vec{b} = \vec{b}_\parallel + \vec{b}_\perp$.
```

Manchmal steht die Formel auch mit dem Einheitsvektor $\vec{e}_a$ in Richtung von
$\vec{a}$ da. Sie lautet dann
$\vec{b}_\parallel = (\vec{e}_a \cdot \vec{b}) \cdot \vec{e}_a$ und liefert dasselbe
Ergebnis.

*Was macht die Kamera, wenn der Greifer stattdessen über die Prüfstation fährt?* Bis
$Q$ begleitet sie ihn über die ganze Schiene. Danach fährt der Greifer mit $\vec{v}$
weiter, und wir projizieren diesen Vektor auf die Schiene:

\begin{equation*}
\vec{v}_\parallel = \frac{\vec{u} \cdot \vec{v}}{\vec{u} \cdot \vec{u}} \cdot \vec{u}
= \frac{-0.04}{0.4} \cdot \vec{u} = -0.1 \cdot \vec{u}.
\end{equation*}

Der Faktor ist negativ, die Kamera fährt also ein Stück zurück. Das passt zum
stumpfen Winkel zwischen $\vec{u}$ und $\vec{v}$. Sie legt zuerst die ganze Schiene
zurück und dann ein Zehntel davon in die Gegenrichtung. Am Ende steht sie wegen
$1 - 0.1 = 0.9$ wieder im Punkt $L$. So muss es sein, denn auch der Greifer kommt auf
beiden Wegen bei $A$ an.

```{admonition} Stolperfalle: Welcher Vektor steht im Nenner?
:class: danger
Im Nenner und ganz rechts in der Formel steht der Vektor, auf den wir projizieren.
Vertauschen wir $\vec{u}$ und $\vec{w}$, erhalten wir

\begin{equation*}
\frac{\vec{u} \cdot \vec{w}}{\vec{w} \cdot \vec{w}} \cdot \vec{w}
= \frac{0.36}{0.68} \cdot \vec{w} \approx 0.53 \cdot \vec{w}.
\end{equation*}

Das ist ein Vielfaches von $\vec{w}$ und liegt nicht auf der Schiene. Eine kurze
Kontrolle hilft: Das Ergebnis muss immer ein Vielfaches des Vektors sein, auf den wir
projizieren.
```

## Wie steil geht es zur Ablage hinauf?

Auf dem Weg von $Q$ nach $A$ hebt der Greifer die Platte an. *Welchen Winkel bildet
seine Bewegung $\vec{v}$ mit der Senkrechten?* Die Senkrechte ist die Richtung der
$z$-Achse, also des Einheitsvektors $\vec{e}_z$. Den Winkel zwischen $\vec{v}$ und
$\vec{e}_z$ nennen wir $\gamma$. Mit $|\vec{v}| = 0.6$ und $|\vec{e}_z| = 1$ gilt

\begin{align*}
& \cos(\gamma) = \frac{\vec{v} \cdot \vec{e}_z}{|\vec{v}| \cdot |\vec{e}_z|}
= \frac{-0.2 \cdot 0 + 0.4 \cdot 0 + 0.4 \cdot 1}{0.6 \cdot 1}
= \frac{2}{3} && \mid \arccos \text{ anwenden}\\[1ex]
\Rightarrow\quad & \gamma \approx 48.19^\circ.
\end{align*}

Das Skalarprodukt mit $\vec{e}_z$ greift aus $\vec{v}$ einfach die dritte Komponente
heraus. Mit $\vec{e}_x$ und $\vec{e}_y$ ist es genauso, dort bleiben die erste und die
zweite Komponente übrig. Die Winkel zu den Achsen berechnen wir deshalb, indem wir
jede Komponente durch die Länge des Vektors teilen.

```{admonition} Was sind ... die Richtungswinkel?
:class: note
Die **Richtungswinkel** $\alpha$, $\beta$ und $\gamma$ eines Vektors
$\vec{v} \neq \vec{0}$ sind seine Winkel mit den Richtungen der $x$-Achse, der
$y$-Achse und der $z$-Achse. Es gilt

\begin{equation*}
\cos(\alpha) = \frac{v_x}{|\vec{v}|}, \quad
\cos(\beta) = \frac{v_y}{|\vec{v}|}, \quad
\cos(\gamma) = \frac{v_z}{|\vec{v}|}.
\end{equation*}
```

Für die beiden anderen Winkel des Greifers erhalten wir

\begin{align*}
\cos(\alpha) &= \frac{-0.2}{0.6} = -\frac{1}{3}, \quad\text{ also }\quad \alpha \approx 109.47^\circ,\\[1ex]
\cos(\beta) &= \frac{0.4}{0.6} = \frac{2}{3}, \quad\text{ also }\quad \beta \approx 48.19^\circ.
\end{align*}

Der Winkel $\alpha$ ist stumpf, denn der Greifer bewegt sich entgegen der $x$-Achse.
Die Winkel $\beta$ und $\gamma$ sind gleich, weil es genauso weit nach hinten wie nach
oben geht.

```{figure} pics/richtungswinkel.svg
:name: fig_richtungswinkel
:width: 70%

Darstellung der drei Richtungswinkel von $\vec{v}$, wobei die $x$-Achse auf uns zu
zeigt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die drei Kosinuswerte $-\frac{1}{3}$, $\frac{2}{3}$ und $\frac{2}{3}$ sind die
Komponenten des Einheitsvektors $\vec{e}_v$. Das muss so sein, denn auch beim
Normieren teilen wir jede Komponente durch die Länge. Daraus ergibt sich eine einfache
Probe. Die Quadrate der drei Werte müssen zusammen ${1}$ ergeben:

\begin{equation*}
\cos^2(\alpha) + \cos^2(\beta) + \cos^2(\gamma)
= \frac{1}{9} + \frac{4}{9} + \frac{4}{9} = 1.
\end{equation*}

```{admonition} Stolperfalle: Winkel zur Achse oder Winkel zum Tisch?
:class: danger
Der Richtungswinkel $\gamma$ wird von der $z$-Achse aus gemessen, nicht vom Tisch
aus. Der Weg zur Ablage steigt gegenüber dem Tisch also nicht um $48.19^\circ$ an,
sondern um

\begin{equation*}
90^\circ - 48.19^\circ = 41.81^\circ.
\end{equation*}
```

Damit ist auch unsere Frage beantwortet. Mit ungefähr $42^\circ$ geht es zur Ablage
fast so steil hinauf wie auf der Diagonalen eines Quadrats.

## Zusammenfassung und Ausblick

Rechte Winkel erkennen wir daran, dass das Skalarprodukt null ist. Damit können wir
Vektoren in einen parallelen und einen senkrechten Teil zerlegen. Die Winkel zu den
Achsen lesen wir fast direkt aus den Komponenten ab.

| Gesucht | Formel |
| :-- | :-- |
| Sind $\vec{a}$ und $\vec{b}$ orthogonal? | $\vec{a} \cdot \vec{b} = 0$ prüfen |
| Projektion von $\vec{b}$ auf $\vec{a}$ | $\vec{b}_\parallel = \dfrac{\vec{a} \cdot \vec{b}}{\vec{a} \cdot \vec{a}} \cdot \vec{a}$ |
| senkrechter Teil von $\vec{b}$ | $\vec{b}_\perp = \vec{b} - \vec{b}_\parallel$ |
| Richtungswinkel, hier für die $x$-Achse | $\cos(\alpha) = \dfrac{v_x}{\lvert\vec{v}\rvert}$ |

Zu $\vec{u}$ allein gibt es im Raum viele orthogonale Richtungen. *Aber wie finden wir
eine Richtung, die auf $\vec{u}$ und $\vec{v}$ zugleich senkrecht steht?* Dafür lernen
wir im nächsten Kapitel ein zweites Produkt von Vektoren kennen, und diesmal ist das
Ergebnis wieder ein Vektor.
