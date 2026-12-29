---
authors:
  - name: Simone Gramsch
---

# 2.5 Vektoren in Koordinaten

Im letzten Kapitel haben wir Vektoren als Pfeile gezeichnet und Kästchen gezählt.
Das wird mühsam, sobald die Zahlen krumm sind oder der Greifer die Platte auch
noch anheben soll. Jetzt beschreiben wir Vektoren durch Zahlen und rechnen mit
ihnen, ohne zu zeichnen. Im Maschinenbau zerlegen wir auf diese Weise zum Beispiel
Kräfte in ihre Anteile entlang der Achsen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Vektoren mit **Komponenten** und den **Einheitsvektoren**
  $\vec{e}_x$, $\vec{e}_y$, $\vec{e}_z$ darstellen.
* [ ] Sie können Vektoren in Koordinaten addieren, subtrahieren und
  vervielfachen.
* [ ] Sie können einen Vektor aus Länge und Winkel in Komponenten zerlegen.
```

## Wie schreiben wir eine Verschiebung mit Zahlen?

Der Greifer bringt wieder eine Platte von $P$ über die Prüfstation $Q$ zur Ablage
$A$. Neu ist, dass die Ablage auf einem $0.4~\text{m}$ hohen Podest steht. Wir
brauchen deshalb eine dritte Koordinate. In Metern gilt jetzt

\begin{align*}
P &= (0.8 \mid 0.3 \mid 0),\\
Q &= (1.4 \mid 0.5 \mid 0),\\
A &= (1.2 \mid 0.9 \mid 0.4).
\end{align*}

```{figure} pics/platte_anheben.svg
:name: fig_platte_anheben
:width: 90%

Darstellung der Verschiebungen von $P$ nach $Q$ auf dem Tisch und von $Q$ nach $A$
auf das Podest.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Vektor $\vec{u}$ führt von $P$ nach $Q$, also $0.6~\text{m}$ in Richtung der
$x$-Achse und $0.2~\text{m}$ in Richtung der $y$-Achse. Die Höhe ändert sich
nicht. Der Vektor $\vec{v}$ führt von $Q$ nach $A$. Dabei geht es $0.2~\text{m}$
entgegen der $x$-Achse, $0.4~\text{m}$ in Richtung der $y$-Achse und
$0.4~\text{m}$ nach oben. *Wie schreiben wir das kürzer auf?* Drei Zahlen
genügen, wenn wir ihre Reihenfolge festlegen und die Richtung durch das Vorzeichen
ausdrücken.

```{admonition} Was sind ... die Komponenten eines Vektors?
:class: note
Die **Komponenten** $v_x$, $v_y$ und $v_z$ eines Vektors $\vec{v}$ geben an, wie
weit er in Richtung der $x$-Achse, der $y$-Achse und der $z$-Achse verschiebt. Eine
negative Komponente bedeutet, dass es entgegen der Achsenrichtung geht. Wir
schreiben die Komponenten untereinander:

\begin{equation*}
\vec{v} = \begin{pmatrix} v_x \\ v_y \\ v_z \end{pmatrix}.
\end{equation*}

In der Ebene fällt die dritte Komponente weg.
```

Für die beiden Verschiebungen des Greifers erhalten wir

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Zur Probe verschieben wir den Punkt $Q$ um $\vec{v}$. Dafür schreiben wir auch die
Koordinaten von $Q$ untereinander. So steht in jeder Zeile eine Koordinate neben
der passenden Komponente, und wir können zeilenweise addieren:

\begin{equation*}
Q + \vec{v}
= \begin{pmatrix} 1.4 \\ 0.5 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} 1.2 \\ 0.9 \\ 0.4 \end{pmatrix}.
\end{equation*}

Das sind die Koordinaten der Ablage $A = (1.2 \mid 0.9 \mid 0.4)$.

```{admonition} Stolperfalle: Nicht jede Spalte ist ein Vektor
:class: danger
Beim Rechnen schreiben wir Punkte und Vektoren als Spalten. Es sieht dann so aus,
als würden wir zwei Vektoren addieren. Trotzdem beschreibt die erste Spalte in
$Q + \vec{v}$ eine Stelle und die zweite eine Verschiebung. Das Ergebnis ist wieder
ein Punkt.

Was eine Spalte bedeutet, verrät uns der Name. Große Buchstaben wie $Q$ stehen für
Punkte, Buchstaben mit Pfeil wie $\vec{v}$ für Vektoren. Geben wir einen Punkt nur
an, ohne mit ihm zu rechnen, bleiben wir bei $Q = (1.4 \mid 0.5 \mid 0)$.
```

Stellen wir uns nun vor, dass der Greifer immer nur entlang einer Achse fahren
kann. Dann setzt er $\vec{v}$ aus drei einzelnen Bewegungen zusammen, erst nach
links, dann nach hinten und zuletzt nach oben. Für jede Achse brauchen wir dafür
nur einen einzigen Vektor, der genau einen Meter in ihre Richtung führt. Alle
anderen Bewegungen entlang dieser Achse sind Vielfache davon.

```{admonition} Was sind ... die Einheitsvektoren in Achsenrichtung?
:class: note
Ein **Einheitsvektor** ist ein Vektor mit der Länge ${1}$. Die Einheitsvektoren in
Richtung der drei Achsen sind

\begin{equation*}
\vec{e}_x = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \quad
\vec{e}_y = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \quad
\vec{e}_z = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}.
\end{equation*}

Jeder Vektor lässt sich mit seinen Komponenten aus ihnen zusammensetzen:

\begin{equation*}
\vec{v} = v_x \cdot \vec{e}_x + v_y \cdot \vec{e}_y + v_z \cdot \vec{e}_z.
\end{equation*}
```

Für unseren Weg von der Prüfstation zur Ablage bedeutet das

\begin{equation*}
\vec{v} = -0.2 \cdot \vec{e}_x + 0.4 \cdot \vec{e}_y + 0.4 \cdot \vec{e}_z.
\end{equation*}

```{figure} pics/vektor_zerlegen_raum.svg
:name: fig_vektor_zerlegen_raum
:width: 80%

Darstellung der drei Einheitsvektoren und der Zerlegung von $\vec{v}$ in drei
Bewegungen entlang der Achsen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die drei orangefarbenen Pfeile führen hintereinander von $Q$ nach $A$, genau wie
der rote Pfeil für $\vec{v}$. Beide Schreibweisen enthalten dieselben drei Zahlen.
Beim Rechnen ist die Spalte meist übersichtlicher.

## Wie rechnen wir ohne Kästchen?

Bisher haben wir die Komponenten aus dem Weg des Greifers abgelesen. *Und wenn wir
nur die Koordinaten der Punkte kennen?* Der Verbindungsvektor ist Ziel minus Start,
und das rechnen wir für jede Achse einzeln aus:

\begin{equation*}
\overrightarrow{PQ} = Q - P
= \begin{pmatrix} 1.4 - 0.8 \\ 0.5 - 0.3 \\ 0 - 0 \end{pmatrix}
= \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}.
\end{equation*}

Das ist der Vektor $\vec{u}$, den wir schon kennen. Als Nächstes suchen wir den
direkten Weg von $P$ nach $A$, also die Summe $\vec{u} + \vec{v}$. In Richtung der
$x$-Achse geht es zuerst $0.6~\text{m}$ vor und dann $0.2~\text{m}$ zurück,
zusammen also $0.4~\text{m}$ vor. Die drei Achsen kommen sich dabei nicht in die
Quere, denn eine Bewegung entlang der $x$-Achse ändert weder $y$ noch $z$. Wir
dürfen deshalb jede Zeile für sich addieren:

\begin{equation*}
\vec{u} + \vec{v}
= \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} 0.6 - 0.2 \\ 0.2 + 0.4 \\ 0 + 0.4 \end{pmatrix}
= \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

Die Probe mit Ziel minus Start liefert dasselbe Ergebnis:

\begin{equation*}
\overrightarrow{PA} = A - P
= \begin{pmatrix} 1.2 - 0.8 \\ 0.9 - 0.3 \\ 0.4 - 0 \end{pmatrix}
= \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

Mit Differenzen und Vielfachen funktioniert es genauso.

```{admonition} Rechnen mit Komponenten
:class: note
Für Punkte $P = (P_x \mid P_y \mid P_z)$ und $Q = (Q_x \mid Q_y \mid Q_z)$ gilt

\begin{equation*}
\overrightarrow{PQ} = Q - P
= \begin{pmatrix} Q_x - P_x \\ Q_y - P_y \\ Q_z - P_z \end{pmatrix}.
\end{equation*}

Für Vektoren $\vec{u}$ und $\vec{v}$ und eine reelle Zahl $s$ gilt

\begin{equation*}
\vec{u} \pm \vec{v}
= \begin{pmatrix} u_x \pm v_x \\ u_y \pm v_y \\ u_z \pm v_z \end{pmatrix}
\quad\text{ und }\quad
s \cdot \vec{u}
= \begin{pmatrix} s \cdot u_x \\ s \cdot u_y \\ s \cdot u_z \end{pmatrix}.
\end{equation*}

In der Ebene lassen wir die dritte Zeile weg.
```

Probieren wir die Differenz aus. Wir kennen die Wege $\overrightarrow{PQ}$ und
$\overrightarrow{PA}$, die beide in $P$ beginnen, und suchen den Weg von $Q$ nach
$A$. Er führt von der Spitze des ersten zur Spitze des zweiten Pfeils:

\begin{equation*}
\overrightarrow{PA} - \overrightarrow{PQ}
= \begin{pmatrix} 0.4 - 0.6 \\ 0.6 - 0.2 \\ 0.4 - 0 \end{pmatrix}
= \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Das ist tatsächlich der Vektor $\vec{v}$.

Nun soll der Greifer direkt von $P$ nach $A$ fahren und nach einem Viertel des
Wegs kurz anhalten. *Wo befindet er sich dann?* Wir verschieben $P$ um ein Viertel
des Vektors $\overrightarrow{PA}$:

\begin{equation*}
\frac{1}{4} \cdot \overrightarrow{PA}
= \begin{pmatrix} \frac{1}{4} \cdot 0.4 \\[0.5ex] \frac{1}{4} \cdot 0.6 \\[0.5ex] \frac{1}{4} \cdot 0.4 \end{pmatrix}
= \begin{pmatrix} 0.1 \\ 0.15 \\ 0.1 \end{pmatrix}.
\end{equation*}

Damit erhalten wir

\begin{equation*}
P + \frac{1}{4} \cdot \overrightarrow{PA}
= \begin{pmatrix} 0.8 \\ 0.3 \\ 0 \end{pmatrix} +
\begin{pmatrix} 0.1 \\ 0.15 \\ 0.1 \end{pmatrix}
= \begin{pmatrix} 0.9 \\ 0.45 \\ 0.1 \end{pmatrix}.
\end{equation*}

Der Greifer hält also im Punkt $(0.9 \mid 0.45 \mid 0.1)$. Das passt, denn nach einem Viertel des Wegs hat er auch ein Viertel der Höhe
erreicht. Für den Rückweg von $A$ nach $P$ verwenden wir den Faktor ${-1}$. Alle
Komponenten wechseln ihr Vorzeichen:

\begin{equation*}
\overrightarrow{AP} = -\overrightarrow{PA}
= \begin{pmatrix} -0.4 \\ -0.6 \\ -0.4 \end{pmatrix}.
\end{equation*}

Weil wir in jeder Zeile nur mit reellen Zahlen rechnen, übertragen sich auch deren
Rechengesetze. Wir dürfen zum Beispiel Klammern ausmultiplizieren.

```{admonition} Rechengesetze für Vielfache
:class: note
Für alle Vektoren $\vec{u}$ und $\vec{v}$ und alle reellen Zahlen $s$ und $t$ gilt

\begin{align*}
s \cdot (\vec{u} + \vec{v}) &= s \cdot \vec{u} + s \cdot \vec{v},\\
(s + t) \cdot \vec{u} &= s \cdot \vec{u} + t \cdot \vec{u},\\
s \cdot (t \cdot \vec{u}) &= (s \cdot t) \cdot \vec{u}.
\end{align*}
```

Das erste Gesetz prüfen wir an unserem Viertel nach. Statt den direkten Weg zu
vierteln, vierteln wir $\vec{u}$ und $\vec{v}$ einzeln und addieren danach:

\begin{equation*}
\frac{1}{4} \cdot \vec{u} + \frac{1}{4} \cdot \vec{v}
= \begin{pmatrix} 0.15 \\ 0.05 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.05 \\ 0.1 \\ 0.1 \end{pmatrix}
= \begin{pmatrix} 0.1 \\ 0.15 \\ 0.1 \end{pmatrix}.
\end{equation*}

Das Ergebnis ist dasselbe wie vorher.

```{dropdown} Video "Addition von Vektoren" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/IN_21Zd8tcE"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

```{dropdown} Video "Skalarmultiplikation" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/dz3ccb5cqxQ"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Welche Komponenten hat eine Bewegung mit Länge und Winkel?

Der Greifer steht wieder an der Prüfstation und bewegt sich jetzt nur auf dem
Tisch. Wir lassen die dritte Koordinate deshalb weg und schreiben
$Q = (1.4 \mid 0.5)$. Diesmal bekommt der Roboter kein Ziel genannt, sondern den
Befehl, $0.6~\text{m}$ in Richtung $210^\circ$ zu fahren. Den Winkel messen wir wie
üblich von der positiven $x$-Richtung aus gegen den Uhrzeigersinn. *An welchem
Punkt $S$ kommt der Greifer an?*

Dafür brauchen wir die Komponenten der Verschiebung, die wir $\vec{w}$ nennen. Wo
der Pfeil beginnt, spielt für einen Vektor keine Rolle. Wir verschieben ihn also in
Gedanken so, dass er im Ursprung beginnt. Wäre er $1~\text{m}$ lang, würde seine
Spitze auf dem Einheitskreis liegen, und seine Komponenten wären
$\cos(210^\circ)$ und $\sin(210^\circ)$. Tatsächlich ist er $0.6~\text{m}$ lang,
also multiplizieren wir beide Komponenten mit ${0.6}$:

\begin{equation*}
\vec{w}
= \begin{pmatrix} 0.6 \cdot \cos(210^\circ) \\ 0.6 \cdot \sin(210^\circ) \end{pmatrix}
\approx \begin{pmatrix} -0.52 \\ -0.3 \end{pmatrix}.
\end{equation*}

Beide Komponenten sind negativ. Der Greifer fährt also nach links und auf uns zu,
und das passt zu einem Winkel zwischen $180^\circ$ und $270^\circ$. Die linke
Abbildung zeigt die Zerlegung.

```{figure} pics/laenge_und_winkel.svg
:name: fig_laenge_und_winkel
:width: 100%

Darstellung der Zerlegung von $\vec{w}$ mit dem Winkel $210^\circ$ (links) und von
$\vec{a}$ mit dem Winkel $30^\circ$ zur $y$-Richtung (rechts).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Auch die Länge können wir überprüfen. Die beiden orangefarbenen Pfeile sind die
Katheten eines rechtwinkligen Dreiecks, und $\vec{w}$ ist die Hypotenuse. Nach dem
Satz des Pythagoras ist sie

\begin{equation*}
\sqrt{(-0.52)^2 + (-0.3)^2} \approx 0.60
\end{equation*}

Meter lang. Damit kennen wir auch den Zielpunkt:

\begin{equation*}
Q + \vec{w}
\approx \begin{pmatrix} 1.4 \\ 0.5 \end{pmatrix} +
\begin{pmatrix} -0.52 \\ -0.3 \end{pmatrix}
= \begin{pmatrix} 0.88 \\ 0.2 \end{pmatrix}.
\end{equation*}

Der Greifer kommt ungefähr im Punkt $S = (0.88 \mid 0.2)$ an.

```{admonition} Vektor aus Länge und Winkel
:class: note
Ein Vektor $\vec{w}$ in der Ebene hat die Länge $r$ und bildet mit der positiven
$x$-Richtung den Winkel $\varphi$, gemessen gegen den Uhrzeigersinn. Dann gilt

\begin{equation*}
\vec{w} = \begin{pmatrix} r \cdot \cos(\varphi) \\ r \cdot \sin(\varphi) \end{pmatrix}.
\end{equation*}
```

Nicht immer ist der Winkel zur $x$-Richtung angegeben. Der Vektor $\vec{a}$ in der
rechten Abbildung ist $0.5~\text{m}$ lang, zeigt nach rechts oben und bildet mit der
$y$-Richtung einen Winkel von $30^\circ$. *Dürfen wir $30^\circ$ einfach
einsetzen?* Nein, denn die Formel braucht den Winkel zur $x$-Richtung. Beide Winkel
ergänzen sich hier zu $90^\circ$, also ist
$\varphi = 90^\circ - 30^\circ = 60^\circ$ und

\begin{equation*}
\vec{a}
= \begin{pmatrix} 0.5 \cdot \cos(60^\circ) \\ 0.5 \cdot \sin(60^\circ) \end{pmatrix}
\approx \begin{pmatrix} 0.25 \\ 0.43 \end{pmatrix}.
\end{equation*}

Die Skizze bestätigt das. Der Pfeil liegt näher an der $y$-Richtung, deshalb muss
die zweite Komponente größer sein als die erste.

```{admonition} Stolperfalle: Kosinus gehört nicht immer zur x-Komponente
:class: danger
Die Formel gilt nur, wenn $\varphi$ von der positiven $x$-Richtung aus gemessen
wird. Wer bei $\vec{a}$ den Winkel $30^\circ$ einsetzt, vertauscht die beiden
Komponenten. Die Länge stimmt trotzdem, deshalb fällt der Fehler dort nicht auf.
Wir zeichnen immer zuerst eine Skizze und bestimmen daran den Winkel zur
$x$-Richtung.
```

## Zusammenfassung und Ausblick

Ein Vektor ist durch seine Komponenten vollständig beschrieben. Damit wird das
Rechnen mit Vektoren zum Rechnen mit reellen Zahlen, Zeile für Zeile. Zeichnen
müssen wir dafür nicht mehr, eine Skizze hilft aber beim Überprüfen.

| Gesucht | So rechnen wir |
| :-- | :-- |
| Verbindungsvektor $\overrightarrow{PQ}$ | Koordinaten von $Q$ minus Koordinaten von $P$ |
| $\vec{u} + \vec{v}$ und $\vec{u} - \vec{v}$ | Komponenten einzeln addieren oder subtrahieren |
| $s \cdot \vec{u}$ | jede Komponente mit $s$ multiplizieren |
| Vektor aus Länge $r$ und Winkel $\varphi$ | $x$-Komponente $r \cdot \cos(\varphi)$, $y$-Komponente $r \cdot \sin(\varphi)$ |

Den direkten Weg von $P$ nach $A$ kennen wir jetzt in Komponenten. *Aber wie lang
ist er, wenn es gleichzeitig zur Seite, nach hinten und nach oben geht?* Diese Frage
beantworten wir im nächsten Kapitel.
