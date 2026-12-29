---
authors:
  - name: Simone Gramsch
---

# 3.4 Anwendungen des Vektorprodukts

Im letzten Kapitel haben wir das Vektorprodukt berechnet und für seine Länge
$0.377~\text{m}^2$ erhalten. Offen geblieben ist, welche Fläche so groß ist. Diese und
zwei weitere Anwendungen in der Geometrie schauen wir uns jetzt an, denn sie vereinfachen
viele Rechnungen deutlich. Im Maschinenbau begegnen sie uns zum Beispiel beim 3D-Druck. Dort
wird die Oberfläche eines Bauteils aus vielen kleinen Dreiecken zusammengesetzt, und zu
jedem Dreieck wird ein Vektor gespeichert, der senkrecht darauf steht.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können die Fläche von Parallelogramm und Dreieck im Raum berechnen.
* [ ] Sie können einen **Normalenvektor** zu zwei Vektoren bestimmen.
* [ ] Sie können prüfen, ob zwei Vektoren **parallel** sind.
```

## Welche Fläche steckt im Vektorprodukt?

Der Greifer kann auf zwei Wegen von $P$ zur Ablage $A$ fahren. Entweder verschiebt er die
Platte zuerst um $\vec{u}$ und dann um $\vec{v}$, oder er vertauscht die Reihenfolge und
kommt am Punkt $R = (0.6 \mid 0.7 \mid 0.4)$ vorbei. In Metern gilt

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}, \quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
\quad\text{ und }\quad
\vec{u} \times \vec{v} = \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix}.
\end{equation*}

Beide Wege zusammen bilden das Parallelogramm $PQAR$. Wir sagen, dass $\vec{u}$ und
$\vec{v}$ dieses Parallelogramm **aufspannen**.

```{figure} pics/parallelogramm_flaeche.svg
:name: fig_parallelogramm_flaeche
:width: 90%

Darstellung des Parallelogramms, das $\vec{u}$ und $\vec{v}$ aufspannen, mit der Höhe $h$
und dem Dreieck $PQA$ (gelb).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

*Wie groß ist seine Fläche?* Die Fläche eines Parallelogramms ist Grundseite mal Höhe. Die
Grundseite hat die Länge $|\vec{u}| = \sqrt{0.4}$. Die Höhe $h$ gehört zu einem
rechtwinkligen Dreieck, in dem $\vec{v}$ die Hypotenuse ist. Mit $|\vec{v}| = 0.6$ und dem
Winkel $83.95^\circ$ bei $Q$ erhalten wir

\begin{align*}
h &= |\vec{v}| \cdot \sin(83.95^\circ) \approx 0.6 \cdot 0.9944 \approx 0.597,\\
|\vec{u}| \cdot h &\approx \sqrt{0.4} \cdot 0.597 \approx 0.377.
\end{align*}

Das ist genau die Länge von $\vec{u} \times \vec{v}$. Zufall ist das nicht. Der Winkel
zwischen $\vec{u}$ und $\vec{v}$ ist zwar $96.05^\circ$, aber beide Winkel haben denselben
Sinus. Grundseite mal Höhe ist also nichts anderes als
$|\vec{u}| \cdot |\vec{v}| \cdot \sin(\varphi)$. Eine Diagonale teilt das Parallelogramm in
zwei gleich große Dreiecke. Deshalb kennen wir auch die Fläche eines Dreiecks.

```{admonition} Fläche von Parallelogramm und Dreieck
:class: note
Die Länge des Vektorprodukts $\vec{a} \times \vec{b}$ ist gleich dem Flächeninhalt des
Parallelogramms, das die beiden Vektoren $\vec{a}$ und $\vec{b}$ aufspannen:

\begin{equation*}
F_{\text{Parallelogramm}} = |\vec{a} \times \vec{b}|.
\end{equation*}

Das Dreieck, das $\vec{a}$ und $\vec{b}$ aufspannen, ist halb so groß:

\begin{equation*}
F_{\text{Dreieck}} = \frac{1}{2} \cdot |\vec{a} \times \vec{b}|.
\end{equation*}
```

Für das Dreieck $PQA$ brauchen wir also weder einen Winkel noch eine Höhe, die Komponenten
genügen:

\begin{equation*}
F = \frac{1}{2} \cdot \sqrt{0.08^2 + (-0.24)^2 + 0.28^2}
= \frac{1}{2} \cdot \sqrt{0.1424} \approx 0.189.
\end{equation*}

Das Dreieck ist ungefähr $0.189~\text{m}^2$ groß. *Hätten wir auch zwei andere Seiten nehmen
können?* Wir machen die Probe mit $\vec{u}$ und dem direkten Weg
$\vec{w} = \overrightarrow{PA}$:

\begin{equation*}
\vec{u} \times \vec{w}
= \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} \times
\begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}
= \begin{pmatrix}
0.2 \cdot 0.4 - 0 \cdot 0.6 \\
0 \cdot 0.4 - 0.6 \cdot 0.4 \\
0.6 \cdot 0.6 - 0.2 \cdot 0.4
\end{pmatrix}
= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix}.
\end{equation*}

Es kommt derselbe Vektor heraus und damit auch dieselbe Fläche. Welche zwei Seiten des
Dreiecks wir nehmen, ist also egal.

Das Vektorprodukt gibt es nur im Raum. Bei einem Dreieck in der Ebene ergänzen wir deshalb als
dritte Komponente eine Null. Schauen wir zum Beispiel von oben auf den Tisch, fällt die Höhe
weg, und das Dreieck $PQA$ erscheint kleiner:

\begin{equation*}
\begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} \times
\begin{pmatrix} -0.2 \\ 0.4 \\ 0 \end{pmatrix}
= \begin{pmatrix} 0 \\ 0 \\ 0.28 \end{pmatrix},
\quad\text{ also }\quad
F = \frac{1}{2} \cdot 0.28 = 0.14.
\end{equation*}

```{admonition} Stolperfalle: Den Faktor ein Halb vergessen
:class: danger
Der Betrag $|\vec{a} \times \vec{b}|$ ist die Fläche des Parallelogramms. Für das Dreieck
müssen wir sie noch halbieren.
```

Dass die Länge des Vektorprodukts immer gleich dem Flächeninhalt des Parallelogramms ist,
weist das folgende Video allgemein nach.

```{dropdown} Video "Kreuzprodukt geometrisch" von VisualX
<iframe width="560" height="315" src="https://www.youtube.com/embed/vhfwxWjHqeI"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wo genau steht die zweite Kamera?

Die zweite Kamera soll senkrecht auf das Dreieck $PQA$ schauen. Die Richtung dafür liefert
uns das Vektorprodukt. Es ist

\begin{equation*}
\vec{u} \times \vec{v} = 0.04 \cdot \vec{n}
\quad\text{ mit }\quad
\vec{n} = \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix}.
\end{equation*}

Sowohl $\vec{u} \times \vec{v}$ als auch $\vec{n}$ stehen senkrecht auf $\vec{u}$ und auf
$\vec{v}$. Auch $2 \cdot \vec{n}$ oder $-\vec{n}$ tun das, denn der Faktor ändert nichts
daran, dass die beiden Skalarprodukte null sind. Alle diese Vektoren haben denselben Namen.

```{admonition} Was ist ... ein Normalenvektor?
:class: note
Ein **Normalenvektor** $\vec{n} \neq \vec{0}$ zu zwei nicht parallelen Vektoren $\vec{a}$ und
$\vec{b}$ ist ein Vektor, der sowohl auf $\vec{a}$ als auch auf $\vec{b}$ senkrecht steht:

\begin{equation*}
\vec{n} \perp \vec{a} \quad\text{ und }\quad \vec{n} \perp \vec{b}.
\end{equation*}

Das Vektorprodukt $\vec{a} \times \vec{b}$ ist ein Normalenvektor, und alle anderen sind
Vielfache davon.
```

Ein Normalenvektor braucht nicht normiert zu sein. Für unser Beispiel ist $\vec{n}$ mit
seinen ganzen Zahlen am bequemsten. Er steht nicht nur auf $\vec{u}$ und $\vec{v}$
senkrecht, sondern auf dem ganzen Dreieck. Damit ist gemeint, dass wir zwei beliebige Punkte
des Dreiecks verbinden können, und dieser Verbindungsvektor ist immer orthogonal zu
$\vec{n}$. Für $\vec{w} = \overrightarrow{PA}$ rechnen wir das nach:

\begin{equation*}
\vec{n} \cdot \vec{w} = 2 \cdot 0.4 + (-6) \cdot 0.6 + 7 \cdot 0.4
= 0.8 - 3.6 + 2.8 = 0.
\end{equation*}

Jetzt stellen wir die Kamera auf. *In welchem Punkt $K$ steht sie, wenn sie $0.5~\text{m}$
von $Q$ entfernt sein soll?* In den Ingenieurwissenschaften werden Richtungen oft durch
Einheitsvektoren beschrieben, und genau den brauchen wir hier. Wir normieren $\vec{n}$, indem
wir durch seinen Betrag teilen:

\begin{align*}
|\vec{n}| &= \sqrt{2^2 + (-6)^2 + 7^2} = \sqrt{89},\\[1ex]
\vec{e}_n &= \frac{1}{\sqrt{89}} \cdot \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix}
\approx \begin{pmatrix} 0.212 \\ -0.636 \\ 0.742 \end{pmatrix}.
\end{align*}

Von $Q$ aus gehen wir $0.5~\text{m}$ in diese Richtung:

\begin{equation*}
Q + 0.5 \cdot \vec{e}_n
\approx \begin{pmatrix} 1.4 \\ 0.5 \\ 0 \end{pmatrix} +
\begin{pmatrix} 0.106 \\ -0.318 \\ 0.371 \end{pmatrix}
= \begin{pmatrix} 1.506 \\ 0.182 \\ 0.371 \end{pmatrix}.
\end{equation*}

Die Kamera steht also ungefähr im Punkt $K = (1.51 \mid 0.18 \mid 0.37)$. Die Probe bestätigt
den Abstand:

\begin{equation*}
\sqrt{0.106^2 + (-0.318)^2 + 0.371^2} \approx 0.5.
\end{equation*}

```{figure} pics/normalenvektor_kamera.svg
:name: fig_normalenvektor_kamera
:width: 80%

Darstellung der Kamera im Punkt $K$ und der Gegenrichtung, die unter den Tisch führt, von
links gesehen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Mit $-\vec{e}_n$ wäre der Abstand derselbe, aber die Kamera würde unter dem Tisch hängen.
Welchen der beiden normierten Normalenvektoren wir nehmen, entscheidet also die Aufgabe.

```{admonition} Stolperfalle: Erst kürzen, dann die Fläche berechnen
:class: danger
Für die Richtung dürfen wir den Faktor ${0.04}$ weglassen, für die Fläche nicht. Der Betrag
$|\vec{n}| = \sqrt{89} \approx 9.43$ ist nicht die Fläche des Parallelogramms.
```

## Läuft das Förderband parallel zur Schiene?

Die erste Kamera fährt auf der Schiene von $P$ nach $Q$, also in Richtung von $\vec{u}$ oder
zurück. Ein Förderband soll die Platte von der Ablage $A$ wegbringen, und die Kamera soll
sie dabei immer im selben Abstand filmen. Dafür muss das Band parallel zur Schiene laufen.
Zwei Varianten stehen zur Wahl:

\begin{equation*}
\vec{f} = \begin{pmatrix} -0.45 \\ -0.15 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{g} = \begin{pmatrix} -0.45 \\ -0.15 \\ -0.1 \end{pmatrix}.
\end{equation*}

```{figure} pics/foerderband_parallel.svg
:name: fig_foerderband_parallel
:width: 100%

Darstellung der Schiene $\vec{u}$ und der beiden Förderbänder von oben (links) und von der
Seite (rechts).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Von oben sehen beide Varianten parallel aus. *Wie prüfen wir das ohne Zeichnung?* Zwei
Vektoren sind parallel, wenn der eine ein Vielfaches des anderen ist. Wir könnten also
Zeile für Zeile dividieren und vergleichen, ob immer derselbe Faktor herauskommt. Bei
$\vec{f}$ und $\vec{u}$ müssten wir in der dritten Zeile aber null durch null teilen. Mit
dem Vektorprodukt passiert das nicht. Bei parallelen Vektoren ist der Winkel $0^\circ$ oder
$180^\circ$, der Sinus davon ist null, und das Vektorprodukt ist der Nullvektor:

\begin{align*}
\vec{u} \times \vec{f} &= \begin{pmatrix}
0.2 \cdot 0 - 0 \cdot (-0.15) \\
0 \cdot (-0.45) - 0.6 \cdot 0 \\
0.6 \cdot (-0.15) - 0.2 \cdot (-0.45)
\end{pmatrix}
= \begin{pmatrix} 0 \\ 0 \\ 0 \end{pmatrix},\\[1ex]
\vec{u} \times \vec{g} &= \begin{pmatrix}
0.2 \cdot (-0.1) - 0 \cdot (-0.15) \\
0 \cdot (-0.45) - 0.6 \cdot (-0.1) \\
0.6 \cdot (-0.15) - 0.2 \cdot (-0.45)
\end{pmatrix}
= \begin{pmatrix} -0.02 \\ 0.06 \\ 0 \end{pmatrix}.
\end{align*}

Nur $\vec{f}$ ist parallel zur Schiene. Das zweite Band fällt leicht ab, und das haben wir von
oben nicht gesehen.

```{admonition} Wann sind ... zwei Vektoren parallel?
:class: note
Zwei Vektoren $\vec{a} \neq \vec{0}$ und $\vec{b} \neq \vec{0}$ sind **parallel**, wenn ein
Vektor ein Vielfaches vom anderen Vektor ist:

\begin{equation*}
\vec{a} = s \cdot \vec{b}, \quad s \neq 0.
\end{equation*}

Ist $s > 0$, zeigen sie in dieselbe Richtung. Ist $s < 0$, zeigen sie in entgegengesetzte
Richtungen und heißen auch **antiparallel**. Im Raum prüfen wir beides mit dem
Vektorprodukt:

\begin{equation*}
\vec{a} \text{ und } \vec{b} \text{ sind parallel}
\quad\Leftrightarrow\quad \vec{a} \times \vec{b} = \vec{0}.
\end{equation*}
```

Parallele Vektoren nennt man auch **kollinear**. Lassen wir sie im selben Punkt beginnen,
liegen sie auf einer gemeinsamen Geraden. Sie spannen deshalb kein Parallelogramm auf, und
das passt zur Fläche null.

Zu $\vec{f}$ finden wir den Faktor in der ersten Zeile, er ist $-0.45 : 0.6 = -0.75$. Die Probe
geht in allen drei Zeilen auf:

\begin{equation*}
-0.75 \cdot \vec{u}
= -0.75 \cdot \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
= \begin{pmatrix} -0.45 \\ -0.15 \\ 0 \end{pmatrix} = \vec{f}.
\end{equation*}

Der Faktor ist negativ, $\vec{u}$ und $\vec{f}$ sind also antiparallel. Während das Band die
Platte wegbringt, fährt die Kamera auf der Schiene zurück in Richtung $P$.

```{admonition} Stolperfalle: Welches Produkt muss null sein?
:class: danger
Ist das Skalarprodukt null, stehen die Vektoren senkrecht aufeinander. Ist das Vektorprodukt
der Nullvektor, sind sie parallel.
```

## Zusammenfassung und Ausblick

Mit dem Vektorprodukt berechnen wir Flächen im Raum, ohne einen Winkel oder eine Höhe zu
kennen. Außerdem liefert es uns einen Normalenvektor und verrät uns, ob zwei Vektoren
parallel sind.

| Gesucht | Formel |
| :-- | :-- |
| Fläche des Parallelogramms | $\lvert\vec{a} \times \vec{b}\rvert$ |
| Fläche des Dreiecks | $\frac{1}{2} \cdot \lvert\vec{a} \times \vec{b}\rvert$ |
| Normalenvektor zu $\vec{a}$ und $\vec{b}$ | $\vec{n} = \vec{a} \times \vec{b}$ oder ein Vielfaches davon |
| Sind $\vec{a}$ und $\vec{b}$ parallel? | $\vec{a} \times \vec{b} = \vec{0}$ prüfen |

Zwei Vektoren spannen ein Parallelogramm auf. *Was entsteht, wenn wir es mit einem dritten
Vektor in den Raum hinein erweitern?* Den Körper, der dabei entsteht, und sein Volumen lernen
wir im nächsten Kapitel kennen.
