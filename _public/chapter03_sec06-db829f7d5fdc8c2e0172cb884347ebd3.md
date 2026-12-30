---
authors:
  - name: Simone Gramsch
---

# 3.6 Lineare Unabhängigkeit

Im letzten Kapitel ist eine Frage offen geblieben. Der direkte Weg $\vec{w}$ setzt sich aus
$\vec{u}$ und $\vec{v}$ zusammen, aber geht das auch mit dem Vektor $\vec{t}$, der den
Schutzraum aufspannt? Um solche Fragen geht es im Maschinenbau immer dann, wenn eine Kraft in
vorgegebene Richtungen zerlegt werden soll.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können **Linearkombinationen** von Vektoren bilden.
* [ ] Sie können **linear abhängige** und **linear unabhängige** Vektoren
  geometrisch unterscheiden.
* [ ] Sie können die lineare Unabhängigkeit dreier Vektoren mit dem Spatprodukt
  prüfen, auch mit einem Parameter.
```

## Welche Ziele erreicht der Greifer mit zwei Bewegungen?

Der Greifer startet im Punkt $P = (0.8 \mid 0.3 \mid 0)$ und kennt nur zwei Bewegungen. In
Metern sind das

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Jede Bewegung darf er beliebig strecken, stauchen oder rückwärts ausführen. Zur Ablage $A$
kommt er mit einmal $\vec{u}$ und einmal $\vec{v}$. *Wohin kommt er, wenn er von $\vec{u}$ nur
die Hälfte nimmt?*

\begin{equation*}
0.5 \cdot \vec{u} + 1 \cdot \vec{v}
= \begin{pmatrix} 0.3 \\ 0.1 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} 0.1 \\ 0.5 \\ 0.4 \end{pmatrix}
\end{equation*}

Von $P$ aus erreicht der Greifer damit den Punkt $M = (0.9 \mid 0.8 \mid 0.4)$. Er liegt genau
in der Mitte zwischen $R$ und $A$. Mit anderen Faktoren $r$ und $s$ vor $\vec{u}$ und
$\vec{v}$ kommt der Greifer zu anderen Punkten.

```{figure} pics/linearkombination_gitter.svg
:name: fig_linearkombination_gitter
:width: 100%

Darstellung der Punkte, die der Greifer von $P$ aus mit $r \cdot \vec{u} + s \cdot \vec{v}$
erreicht, mit Blick senkrecht auf das Parallelogramm $PQAR$ (gelb).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Wir multiplizieren also Vektoren mit Zahlen und addieren die Ergebnisse. Das geht auch mit
mehr als zwei Vektoren.

```{admonition} Was ist ... eine Linearkombination?
:class: note
Werden Vektoren $\vec{v}_1, \vec{v}_2, \ldots, \vec{v}_m$ mit reellen Zahlen
$s_1, s_2, \ldots, s_m$ multipliziert und dann addiert, heißt das Ergebnis **Linearkombination**
dieser Vektoren:

\begin{equation*}
s_1 \cdot \vec{v}_1 + s_2 \cdot \vec{v}_2 + \ldots + s_m \cdot \vec{v}_m.
\end{equation*}
```

Der Weg zu $M$ ist eine Linearkombination von $\vec{u}$ und $\vec{v}$ mit den Faktoren
${0.5}$ und ${1}$. Der direkte Weg $\vec{w} = \vec{u} + \vec{v}$ ist ebenfalls eine, hier sind
beide Faktoren ${1}$.

Sind die Faktoren bekannt, müssen wir nur einsetzen. Interessanter ist die umgekehrte Frage.
*Finden wir Faktoren $r$ und $s$, mit denen $\vec{t}$ herauskommt?* Dafür müsste gelten:

\begin{equation*}
r \cdot \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix} +
s \cdot \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}.
\end{equation*}

Die Gleichung muss in jeder der drei Zeilen stimmen. Die dritte Zeile ist am einfachsten, denn
dort kommt $r$ nicht vor:

\begin{align*}
& 0.4 \cdot s = 0.4 && \mid :0.4\\
\Rightarrow\quad & s = 1
\end{align*}

Das setzen wir in die zweite Zeile ein:

\begin{align*}
& 0.2 \cdot r + 0.4 \cdot 1 = 0 && \mid -0.4\\
\Rightarrow\quad & 0.2 \cdot r = -0.4 && \mid :0.2\\
\Rightarrow\quad & r = -2
\end{align*}

Andere Faktoren kommen nicht infrage. Jetzt entscheidet die erste Zeile, und dort müsste
${0.2}$ herauskommen:

\begin{equation*}
0.6 \cdot (-2) + (-0.2) \cdot 1 = -1.4 \neq 0.2.
\end{equation*}

Die erste Zeile geht nicht auf. Der Vektor $\vec{t}$ ist also keine Linearkombination von
$\vec{u}$ und $\vec{v}$.

```{dropdown} Video "Linearkombinationen" von VisualX
<iframe width="560" height="315" src="https://www.youtube.com/embed/wLel2yICtgA"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wann bringt ein dritter Vektor eine neue Richtung?

*Woran liegt es, dass es mit $\vec{w}$ klappt und mit $\vec{t}$ nicht?* Mit $\vec{u}$ und
$\vec{v}$ bleibt der Greifer immer in einer Ebene, egal welche Faktoren wir wählen. Der Vektor
$\vec{w}$ liegt in dieser Ebene und bringt nichts Neues. Der Vektor $\vec{t}$ dagegen führt
aus der Ebene heraus.

```{figure} pics/linear_abhaengig.svg
:name: fig_linear_abhaengig
:width: 100%

Darstellung der Vektoren $\vec{u}$ und $\vec{v}$ mit $\vec{w}$ (links) und mit $\vec{t}$
(rechts), so gedreht, dass das Parallelogramm (gelb) waagerecht liegt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Im linken Bild ist einer der drei Vektoren überflüssig, denn wir können ihn aus den anderen
zusammensetzen. Im rechten Bild brauchen wir alle drei.

```{admonition} Wann sind Vektoren ... linear abhängig oder linear unabhängig?
:class: note
Zwei oder mehr Vektoren heißen **linear abhängig**, wenn mindestens einer von ihnen eine
Linearkombination der anderen ist. Ist das für keinen von ihnen möglich, heißen sie **linear
unabhängig**.
```

Die Vektoren $\vec{u}$, $\vec{v}$ und $\vec{w}$ sind linear abhängig, denn es gilt
$\vec{w} = \vec{u} + \vec{v}$. Wir können das auch als Rundweg lesen:

\begin{equation*}
\vec{u} + \vec{v} - \vec{w} = \vec{0}.
\end{equation*}

Der Greifer fährt von $P$ über $Q$ nach $A$ und auf dem direkten Weg wieder zurück. Mit
$\vec{u}$, $\vec{v}$ und $\vec{t}$ gelingt so ein Rundweg nicht. Keiner der drei Vektoren
liegt in der Ebene der beiden anderen, sie sind linear unabhängig.

Bei nur zwei Vektoren ist es noch einfacher. Eine Linearkombination eines einzigen Vektors ist
ein Vielfaches von ihm. Zwei Vektoren, die beide nicht der Nullvektor sind, sind also genau
dann linear abhängig, wenn sie parallel sind. Das trifft auf die Schiene $\vec{u}$ und das
Förderband $\vec{f} = -0.75 \cdot \vec{u}$ zu. Dagegen sind $\vec{u}$ und $\vec{v}$ linear
unabhängig.

```{admonition} Stolperfalle: Nicht parallel heißt nicht linear unabhängig
:class: danger
Bei drei Vektoren genügt es nicht, sie paarweise zu vergleichen. Von $\vec{u}$, $\vec{v}$ und
$\vec{w}$ sind keine zwei parallel, und trotzdem sind die drei Vektoren linear abhängig.
```

```{dropdown} Video "Lineare Abhängigkeit" von Mathematrick
<iframe width="560" height="315" src="https://www.youtube.com/embed/pLkde--khqs"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie weit dürfen wir den Schutzraum kippen?

Um drei Vektoren zu prüfen, müssen wir nicht jedes Mal nach Faktoren suchen. Linear abhängig
sind sie genau dann, wenn sie in einer Ebene liegen. Dann spannen sie keinen Spat auf, und das
Spatprodukt ist null. Für unsere Vektoren ist

\begin{equation*}
[\vec{u}, \vec{v}, \vec{w}] = 0
\quad\text{ und }\quad
[\vec{u}, \vec{v}, \vec{t}] = 0.128 \neq 0.
\end{equation*}

Eine einzige Rechnung bestätigt also, was wir vorhin Zeile für Zeile herausgefunden haben.

```{admonition} Lineare Unabhängigkeit mit dem Spatprodukt prüfen
:class: note
Für drei Vektoren $\vec{a}$, $\vec{b}$ und $\vec{c}$ im Raum gilt:

* Ist $[\vec{a}, \vec{b}, \vec{c}] \neq 0$, dann sind sie linear unabhängig.
* Ist $[\vec{a}, \vec{b}, \vec{c}] = 0$, dann sind sie linear abhängig.
```

Auf die Reihenfolge kommt es dabei nicht an, denn sie ändert höchstens das Vorzeichen.

Jetzt wollen wir den Schutzraum verstellen. Seine obere Fläche lässt sich in $x$-Richtung
verschieben, die $z$-Koordinaten ihrer Ecken bleiben dabei gleich. Dadurch kippt der
Schutzraum. Statt $\vec{t}$ verwenden wir einen Vektor mit einem Parameter $k$:

\begin{equation*}
\vec{t}_k = \begin{pmatrix} k \\ 0 \\ 0.4 \end{pmatrix}.
\end{equation*}

Für $k = 0.2$ erhalten wir unseren bisherigen Vektor $\vec{t}$. *Für welche Werte von $k$ sind
$\vec{u}$, $\vec{v}$ und $\vec{t}_k$ linear unabhängig?* Wir berechnen das Spatprodukt und
behandeln $k$ dabei wie eine Zahl:

\begin{align*}
[\vec{u}, \vec{v}, \vec{t}_k]
&= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix} \cdot
\begin{pmatrix} k \\ 0 \\ 0.4 \end{pmatrix}\\[1ex]
&= 0.08 \cdot k + (-0.24) \cdot 0 + 0.28 \cdot 0.4\\[1ex]
&= 0.08 \cdot k + 0.112.
\end{align*}

Zur Kontrolle setzen wir $k = 0.2$ ein und erhalten $0.016 + 0.112 = 0.128$, genau wie vorher.
Linear abhängig sind die Vektoren, wenn das Spatprodukt null ist:

\begin{align*}
& 0.08 \cdot k + 0.112 = 0 && \mid -0.112\\
\Rightarrow\quad & 0.08 \cdot k = -0.112 && \mid :0.08\\
\Rightarrow\quad & k = -1.4
\end{align*}

Die Zahl ${-1.4}$ kennen wir schon. Sie kam im ersten Abschnitt in der ersten Zeile heraus, als
wir ${0.2}$ gebraucht hätten. Mit den Faktoren von dort machen wir die Probe:

\begin{equation*}
-2 \cdot \vec{u} + 1 \cdot \vec{v}
= \begin{pmatrix} -1.2 \\ -0.4 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} -1.4 \\ 0 \\ 0.4 \end{pmatrix}.
\end{equation*}

Das ist $\vec{t}_k$ für $k = -1.4$. In diesem Fall ist der Schutzraum so weit gekippt, dass er
flach in der Ebene des Parallelogramms liegt und kein Volumen mehr hat. Für alle anderen Werte
von $k$ sind $\vec{u}$, $\vec{v}$ und $\vec{t}_k$ linear unabhängig.

```{admonition} Stolperfalle: Die Ausnahme ist nicht die Antwort
:class: danger
Wir setzen das Spatprodukt gleich null und finden damit die Werte, für die die Vektoren linear
abhängig sind. Ist nach linearer Unabhängigkeit gefragt, lautet die Antwort: für alle
$k \neq -1.4$.
```

## Zusammenfassung und Ausblick

Eine Linearkombination setzt aus Vielfachen von Vektoren einen neuen Vektor zusammen. Lässt sich
einer der Vektoren aus den anderen zusammensetzen, sind sie linear abhängig, sonst linear
unabhängig. Die Tabelle zeigt, wie wir das im Raum prüfen. Dabei ist keiner der Vektoren der
Nullvektor.

| | Zwei Vektoren | Drei Vektoren |
| :-- | :-- | :-- |
| Linear abhängig bedeutet | Sie sind parallel. | Sie liegen in einer Ebene. |
| Linear unabhängig bedeutet | Sie spannen ein Parallelogramm auf. | Sie spannen einen Spat auf. |
| Linear unabhängig, wenn | $\vec{a} \times \vec{b} \neq \vec{0}$ | $[\vec{a}, \vec{b}, \vec{c}] \neq 0$ |

Mit Vielfachen von $\vec{u}$ und $\vec{v}$ erreicht der Greifer jeden Punkt einer Ebene. *Welche
Punkte erreicht er von $P$ aus, wenn nur noch Vielfache von $\vec{u}$ erlaubt sind?* Diese Punkte
beschreiben wir im nächsten Kapitel mit einer einzigen Gleichung.
