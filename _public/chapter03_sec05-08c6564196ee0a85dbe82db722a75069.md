---
authors:
  - name: Simone Gramsch
---

# 3.5 Spatprodukt

Im letzten Kapitel haben zwei Vektoren ein Parallelogramm aufgespannt, und seine Fläche
haben wir mit dem Vektorprodukt berechnet. Jetzt kommt ein dritter Vektor dazu, der aus dem
Parallelogramm herausführt. Es entsteht ein Körper, dessen Volumen wir berechnen wollen. Im
Maschinenbau begegnet uns so ein Körper zum Beispiel in der Werkstoffkunde als kleinster
Baustein eines Kristalls.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können das **Spatprodukt** dreier Vektoren berechnen.
* [ ] Sie können das Volumen eines **Spats** berechnen.
* [ ] Sie können am Vorzeichen ablesen, ob drei Vektoren ein Rechtssystem
  bilden.
```

## Wie groß ist der Schutzraum?

Der Greifer fährt von $P$ entweder über $Q$ oder über $R$ zur Ablage $A$. Beide Wege zusammen
bilden das Parallelogramm $PQAR$, das $\vec{u}$ und $\vec{v}$ aufspannen. Damit niemand dem
Greifer in den Weg kommt, überwacht ein Sensor den Raum darüber. Dieser Schutzraum beginnt am
Parallelogramm und reicht entlang von $\vec{t}$ schräg nach oben. In Metern gilt

\begin{equation*}
\vec{u} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}, \quad
\vec{v} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
\quad\text{ und }\quad
\vec{t} = \begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}.
\end{equation*}

Wir können uns vorstellen, dass das Parallelogramm um $\vec{t}$ verschoben wird und dabei den
Schutzraum überstreicht. Der Körper, der so entsteht, wird von sechs Parallelogrammen
begrenzt. Die gegenüberliegenden sind jeweils deckungsgleich und liegen in parallelen Ebenen.
Einen solchen Körper nennen wir **Spat**.

```{figure} pics/spat_schutzraum.svg
:name: fig_spat_schutzraum
:width: 90%

Darstellung des Schutzraums mit der Höhe $h$, so gedreht, dass die Grundfläche $PQAR$ (gelb)
waagerecht liegt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

*Wie viel Raum muss der Sensor überwachen?* Wie bei einem Quader ist das Volumen Grundfläche
mal Höhe. Die Grundfläche kennen wir schon. In Quadratmetern ist

\begin{equation*}
\vec{u} \times \vec{v} = \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix}
\quad\text{ und }\quad
|\vec{u} \times \vec{v}| \approx 0.377.
\end{equation*}

Es fehlt noch die Höhe $h$. Sie steht senkrecht auf der Grundfläche, verläuft also in Richtung
von $\vec{u} \times \vec{v}$. Wir brauchen den Teil von $\vec{t}$, der in diese Richtung
zeigt, und projizieren $\vec{t}$ deshalb auf $\vec{u} \times \vec{v}$. Mit dem Einheitsvektor
$\vec{e}_n$ in dieser Richtung erhalten wir

\begin{equation*}
h = \vec{e}_n \cdot \vec{t}
\approx \begin{pmatrix} 0.212 \\ -0.636 \\ 0.742 \end{pmatrix} \cdot
\begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}
\approx 0.339.
\end{equation*}

Das Volumen ist also ungefähr $0.377 \cdot 0.339 \approx 0.128$ Kubikmeter. *Geht das auch
ohne den Umweg über Wurzeln und gerundete Zahlen?* Ja, denn der Einheitsvektor $\vec{e}_n$ ist
$\vec{u} \times \vec{v}$ geteilt durch die Länge $|\vec{u} \times \vec{v}|$. Multiplizieren
wir mit der Grundfläche, kürzt sich diese Länge heraus:

\begin{equation*}
|\vec{u} \times \vec{v}| \cdot h
= |\vec{u} \times \vec{v}| \cdot
\frac{\vec{u} \times \vec{v}}{|\vec{u} \times \vec{v}|} \cdot \vec{t}
= (\vec{u} \times \vec{v}) \cdot \vec{t}.
\end{equation*}

Übrig bleibt ein Vektorprodukt, gefolgt von einem Skalarprodukt.

```{admonition} Was ist ... das Spatprodukt?
:class: note
Das **Spatprodukt** dreier Vektoren $\vec{a}$, $\vec{b}$ und $\vec{c}$ im Raum ist die Zahl

\begin{equation*}
[\vec{a}, \vec{b}, \vec{c}] = (\vec{a} \times \vec{b}) \cdot \vec{c}.
\end{equation*}

Sein Betrag ist das Volumen des Spats, den die drei Vektoren aufspannen:

\begin{equation*}
V = |(\vec{a} \times \vec{b}) \cdot \vec{c}|.
\end{equation*}
```

Für den Schutzraum rechnen wir damit genau statt gerundet:

\begin{equation*}
[\vec{u}, \vec{v}, \vec{t}]
= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix} \cdot
\begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}
= 0.016 + 0 + 0.112 = 0.128.
\end{equation*}

Der Sensor überwacht $0.128~\text{m}^3$, das sind ${128}$ Liter. Das passt zu unserem ersten
Ergebnis.

## Kommt es auf die Reihenfolge an?

Der Schutzraum hat sechs Seitenflächen, und wir haben $PQAR$ als Grundfläche gewählt. *Was
passiert, wenn wir eine andere nehmen?* Wir probieren es mit dem Parallelogramm, das $\vec{v}$
und $\vec{t}$ aufspannen. Dann führt $\vec{u}$ aus der Grundfläche heraus:

\begin{align*}
\vec{v} \times \vec{t}
&= \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix} \times
\begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} 0.16 \\ 0.16 \\ -0.08 \end{pmatrix},\\[1ex]
(\vec{v} \times \vec{t}) \cdot \vec{u}
&= 0.16 \cdot 0.6 + 0.16 \cdot 0.2 + (-0.08) \cdot 0
= 0.128.
\end{align*}

Es kommt dieselbe Zahl heraus, denn es ist derselbe Spat. Das ist zugleich eine gute Probe.
Vertauschen wir dagegen nur $\vec{u}$ und $\vec{v}$, dreht das Vektorprodukt seine Richtung um:

\begin{equation*}
(\vec{v} \times \vec{u}) \cdot \vec{t}
= \begin{pmatrix} -0.08 \\ 0.24 \\ -0.28 \end{pmatrix} \cdot
\begin{pmatrix} 0.2 \\ 0 \\ 0.4 \end{pmatrix}
= -0.128.
\end{equation*}

Der Betrag bleibt gleich, aber das Vorzeichen wechselt. Im ersten Fall sind alle drei Vektoren
um einen Platz weitergerückt, und der vorderste ist ans Ende gewandert. Das nennen wir
**zyklisch vertauschen**. Im zweiten Fall haben nur zwei Vektoren die Plätze getauscht.

```{admonition} Rechenregeln für das Spatprodukt
:class: note
Für alle Vektoren $\vec{a}$, $\vec{b}$ und $\vec{c}$ im Raum und alle reellen Zahlen $s$ gilt:

* Beim zyklischen Vertauschen ändert sich das Spatprodukt nicht:

  \begin{equation*}
  [\vec{a}, \vec{b}, \vec{c}] = [\vec{b}, \vec{c}, \vec{a}] = [\vec{c}, \vec{a}, \vec{b}].
  \end{equation*}

* Tauschen zwei Vektoren ihre Plätze, wechselt das Vorzeichen:

  \begin{equation*}
  [\vec{b}, \vec{a}, \vec{c}] = -[\vec{a}, \vec{b}, \vec{c}].
  \end{equation*}

* Einen Faktor dürfen wir aus jedem der drei Vektoren herausziehen:

  \begin{equation*}
  [s \cdot \vec{a}, \vec{b}, \vec{c}] = s \cdot [\vec{a}, \vec{b}, \vec{c}].
  \end{equation*}
```

Mit der letzten Regel werden wir die Dezimalzahlen los. Wir ziehen aus jedem der drei Vektoren
den Faktor ${0.2}$ heraus und rechnen mit ganzen Zahlen:

\begin{align*}
[\vec{u}, \vec{v}, \vec{t}]
&= 0.2 \cdot 0.2 \cdot 0.2 \cdot
\left( \begin{pmatrix} 3 \\ 1 \\ 0 \end{pmatrix} \times
\begin{pmatrix} -1 \\ 2 \\ 2 \end{pmatrix} \right) \cdot
\begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix}\\[1ex]
&= 0.008 \cdot
\begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix} \cdot
\begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix}
= 0.008 \cdot 16 = 0.128.
\end{align*}

## Was verrät uns das Vorzeichen?

Ein Volumen ist nie negativ. *Was bedeutet dann das Minuszeichen in ${-0.128}$?* Der Schutzraum
hat sich nicht verändert, nur die Reihenfolge der Vektoren. Entscheidend ist der Winkel
zwischen dem Vektorprodukt und dem dritten Vektor, denn ihr Skalarprodukt ist bei einem
spitzen Winkel positiv und bei einem stumpfen Winkel negativ.

Der Vektor $\vec{u} \times \vec{v}$ zeigt nach oben und $\vec{t}$ ebenfalls. Beide liegen auf
derselben Seite der Grundfläche und schließen einen spitzen Winkel ein. Dagegen zeigt
$\vec{v} \times \vec{u}$ nach unten, und der Winkel zu $\vec{t}$ ist stumpf.

```{figure} pics/vorzeichen_spatprodukt.svg
:name: fig_vorzeichen_spatprodukt
:width: 100%

Darstellung der Vektoren $\vec{u}$, $\vec{v}$ und $\vec{t}$ mit der Richtung von
$\vec{u} \times \vec{v}$ (links) und von $\vec{v} \times \vec{u}$ (rechts).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Das können wir mit der rechten Hand nachprüfen. Der Daumen zeigt in Richtung von $\vec{u}$ und
der Zeigefinger in Richtung von $\vec{v}$. Dann können wir den Mittelfinger in Richtung von
$\vec{t}$ strecken. Beginnen wir mit $\vec{v}$ am Daumen und $\vec{u}$ am Zeigefinger, gelingt
das nur mit der linken Hand. Rechte Winkel zwischen den Fingern sind dabei nicht nötig.

```{admonition} Vorzeichen des Spatprodukts
:class: note
* Ist $[\vec{a}, \vec{b}, \vec{c}] > 0$, dann bilden $\vec{a}$, $\vec{b}$ und $\vec{c}$ in
  dieser Reihenfolge ein Rechtssystem.
* Ist $[\vec{a}, \vec{b}, \vec{c}] < 0$, dann bilden sie in dieser Reihenfolge ein
  Linkssystem.
* Ist $[\vec{a}, \vec{b}, \vec{c}] = 0$, dann liegen die drei Vektoren in einer Ebene und
  spannen keinen Spat auf.
```

Wegen $[\vec{u}, \vec{v}, \vec{t}] = 0.128 > 0$ bilden $\vec{u}$, $\vec{v}$ und $\vec{t}$ ein
Rechtssystem. In der Reihenfolge $\vec{v}$, $\vec{u}$, $\vec{t}$ bilden sie ein Linkssystem.

Den dritten Fall sehen wir, wenn wir $\vec{t}$ durch den direkten Weg
$\vec{w} = \overrightarrow{PA}$ ersetzen:

\begin{equation*}
[\vec{u}, \vec{v}, \vec{w}]
= \begin{pmatrix} 0.08 \\ -0.24 \\ 0.28 \end{pmatrix} \cdot
\begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}
= 0.032 - 0.144 + 0.112 = 0.
\end{equation*}

Das muss so sein, denn $\vec{w}$ ist die Diagonale des Parallelogramms $PQAR$. Der Vektor führt
nicht aus der Grundfläche heraus, die Höhe ist null und das Volumen damit auch.

```{dropdown} Video "Spatprodukt" von Daniel Jung
<iframe width="560" height="315" src="https://www.youtube.com/embed/plM5HpVjycE"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Das Spatprodukt macht aus drei Vektoren eine Zahl. Ihr Betrag ist das Volumen des Spats, und
ihr Vorzeichen verrät uns, ob die Vektoren ein Rechtssystem oder ein Linkssystem bilden. Damit
kennen wir jetzt drei Produkte von Vektoren. In der letzten Zeile der Tabelle ist keiner der
Vektoren der Nullvektor.

| | Skalarprodukt $\vec{a} \cdot \vec{b}$ | Vektorprodukt $\vec{a} \times \vec{b}$ | Spatprodukt $(\vec{a} \times \vec{b}) \cdot \vec{c}$ |
| :-- | :-- | :-- | :-- |
| Ergebnis | Zahl | Vektor | Zahl |
| Damit berechnen wir | Winkel | Fläche des Parallelogramms | Volumen des Spats |
| Das Ergebnis ist null, wenn | die Vektoren senkrecht aufeinander stehen | die Vektoren parallel sind | die Vektoren in einer Ebene liegen |

Der direkte Weg $\vec{w}$ liegt in einer Ebene mit $\vec{u}$ und $\vec{v}$, denn er setzt sich
aus beiden zusammen. *Können wir auch $\vec{t}$ aus Vielfachen von $\vec{u}$ und $\vec{v}$
zusammensetzen?* Was das Spatprodukt darüber verrät, sehen wir im nächsten Kapitel.
