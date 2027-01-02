---
authors:
  - name: Simone Gramsch
---

# 4.2 Ebenen in Parameterform

Im letzten Kapitel haben wir Geraden mit einem Punkt und einer Richtung beschrieben. Offen
geblieben ist, wie wir die Ebene beschreiben, in der das Dreieck mit den Ecken $P$, $Q$ und $R$
liegt. Dafür nehmen wir jetzt eine zweite Richtung hinzu. Im Maschinenbau stehen Ebenen zum
Beispiel für ebene Werkstückoberflächen oder für Schnittebenen in einem CAD-Modell.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können eine Ebene mit einem Punkt und zwei **Spannvektoren**
  beschreiben.
* [ ] Sie können die **Parameterform** einer Ebene durch drei Punkte aufstellen.
* [ ] Sie können mit der **Punktprobe** prüfen, ob ein Punkt in einer Ebene liegt.
```

## Welche Punkte erreichen wir mit zwei Richtungen?

Wir starten wieder im Punkt $P = (1 \mid 1 \mid 4)$. Diesmal dürfen wir uns in zwei Richtungen
bewegen, nämlich entlang der Vektoren

\begin{equation*}
\vec{u} = \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}.
\end{equation*}

Beide Vektoren dürfen wir mit beliebigen Zahlen multiplizieren. *Wo können wir jetzt landen?*
Gehen wir einmal $\vec{u}$ und einmal $\vec{v}$, erhalten wir

\begin{equation*}
P + 1 \cdot \vec{u} + 1 \cdot \vec{v}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} +
\begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}
= \begin{pmatrix} 5 \\ 1 \\ 2 \end{pmatrix},
\end{equation*}

also den Punkt $(5 \mid 1 \mid 2)$. Nehmen wir von beiden Vektoren nur die Hälfte, landen wir im
Punkt $(3 \mid 1 \mid 3)$:

\begin{equation*}
P + 0.5 \cdot \vec{u} + 0.5 \cdot \vec{v}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\begin{pmatrix} 1 \\ 0.5 \\ -1 \end{pmatrix} +
\begin{pmatrix} 1 \\ -0.5 \\ 0 \end{pmatrix}
= \begin{pmatrix} 3 \\ 1 \\ 3 \end{pmatrix}.
\end{equation*}

```{figure} pics/ebene_parameter.svg
:name: fig_ebene_parameter
:width: 70%

Darstellung der Ebene $E$ (hellblau), die wir von $P$ aus mit Vielfachen von $\vec{u}$ und $\vec{v}$
erreichen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Alle Punkte, die wir so erreichen, liegen in einer Ebene. In der Abbildung sehen wir nur einen
Ausschnitt, denn die Ebene ist in alle Richtungen unbegrenzt. Umgekehrt erreichen wir jeden Punkt
$X$ dieser Ebene, indem wir bei $P$ starten und passende Vielfache von $\vec{u}$ und $\vec{v}$
addieren:

\begin{equation*}
X = P + s \cdot \vec{u} + t \cdot \vec{v}.
\end{equation*}

Wir brauchen zwei Parameter $s$ und $t$, weil wir beide Richtungen unabhängig voneinander wählen
dürfen.

```{admonition} Was ist ... die Parameterform einer Ebene?
:class: note
Eine **Ebene** $E$ durch den Punkt $P$ mit den linear unabhängigen Vektoren $\vec{u}$ und
$\vec{v}$ ist die Menge aller Punkte

\begin{equation*}
E = \{X \mid X = P + s \cdot \vec{u} + t \cdot \vec{v}, \; s, t \in \mathbb{R}\}.
\end{equation*}

Dafür schreiben wir kurz

\begin{equation*}
E: X = P + s \cdot \vec{u} + t \cdot \vec{v}, \quad s, t \in \mathbb{R},
\end{equation*}

und nennen das die **Parameterform** oder Parameterdarstellung der Ebene. Die Vektoren $\vec{u}$
und $\vec{v}$ heißen **Spannvektoren**, die Zahlen $s$ und $t$ heißen Parameter.
```

In unserem Beispiel lautet die Parameterform

\begin{equation*}
E: X = \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} +
t \cdot \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}, \quad s, t \in \mathbb{R}.
\end{equation*}

Zur Kontrolle setzen wir besondere Werte ein. Für $s = 0$ und $t = 0$ bleiben wir im Startpunkt
$P$. Setzen wir nur $t = 0$ und lassen $s$ beliebig, bleibt

\begin{equation*}
X = P + s \cdot \vec{u}
\end{equation*}

übrig. Das ist die Gerade $g$ durch $P$ in Richtung $\vec{u}$. Sie liegt also vollständig in der
Ebene $E$.

*Warum müssen die Spannvektoren linear unabhängig sein?* Zwei linear unabhängige Vektoren sind
nicht parallel und zeigen deshalb in zwei wirklich verschiedene Richtungen. Wäre $\vec{v}$ dagegen
ein Vielfaches von $\vec{u}$, kämen wir mit $\vec{v}$ nur dorthin, wo wir mit $\vec{u}$ allein auch
hinkommen. Statt einer Ebene erhielten wir nur eine Gerade. Unsere Vektoren sind nicht parallel,
denn die dritte Komponente von $\vec{v}$ ist null, die von $\vec{u}$ aber nicht.

Im folgenden Video wird die Parameterform noch einmal erklärt. Punkte werden dort als Vektoren
notiert.

```{dropdown} Video "Parameterdarstellung Ebene" von Prof. Hoever
<iframe width="560" height="315" src="https://www.youtube.com/embed/xgn1c3SAKZI"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie legen drei Punkte eine Ebene fest?

Jetzt kehren wir zum Dreieck mit den Ecken $P = (1 \mid 1 \mid 4)$, $Q = (3 \mid 2 \mid 2)$ und
$R = (3 \mid 0 \mid 4)$ zurück. *Woher bekommen wir die beiden Spannvektoren?* Wir starten in einer
Ecke und nehmen die Verbindungsvektoren zu den beiden anderen Ecken. Von $P$ aus sind das

\begin{equation*}
\overrightarrow{PQ} = \begin{pmatrix} 3 - 1 \\ 2 - 1 \\ 2 - 4 \end{pmatrix}
= \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix}
\quad\text{ und }\quad
\overrightarrow{PR} = \begin{pmatrix} 3 - 1 \\ 0 - 1 \\ 4 - 4 \end{pmatrix}
= \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}.
\end{equation*}

Das sind genau die Vektoren $\vec{u}$ und $\vec{v}$. Die Ebene $E$ aus dem ersten Abschnitt ist
also die gesuchte Ebene, in der das Dreieck liegt. Für $s = 1$ und $t = 0$ erhalten wir $Q$, für
$s = 0$ und $t = 1$ erhalten wir $R$.

```{admonition} Ebene durch drei Punkte
:class: note
Die Ebene durch drei Punkte $P$, $Q$ und $R$, die nicht auf einer gemeinsamen Geraden liegen, hat
die Parameterform

\begin{equation*}
E: X = P + s \cdot \overrightarrow{PQ} + t \cdot \overrightarrow{PR}, \quad s, t \in \mathbb{R}.
\end{equation*}
```

*Was geht schief, wenn die drei Punkte doch auf einer Geraden liegen?* Wir ersetzen $R$ durch den
Punkt $A = (5 \mid 3 \mid 0)$. Dann ist

\begin{equation*}
\overrightarrow{PA} = \begin{pmatrix} 5 - 1 \\ 3 - 1 \\ 0 - 4 \end{pmatrix}
= \begin{pmatrix} 4 \\ 2 \\ -4 \end{pmatrix}
= 2 \cdot \overrightarrow{PQ}.
\end{equation*}

Die beiden Vektoren sind parallel, und $A$ liegt auf der Geraden durch $P$ und $Q$. Durch diese
Gerade verlaufen unendlich viele Ebenen, so wie sich eine Tür um ihre Angeln in viele Stellungen
drehen lässt. Erst ein Punkt außerhalb der Geraden legt fest, welche Ebene gemeint ist.

Auch eine Ebene hat unendlich viele Parameterformen. Wir können zum Beispiel in $Q$ starten und
die Verbindungsvektoren zu $P$ und $R$ verwenden:

\begin{equation*}
\overrightarrow{QP} = \begin{pmatrix} -2 \\ -1 \\ 2 \end{pmatrix}
\quad\text{ und }\quad
\overrightarrow{QR} = \begin{pmatrix} 0 \\ -2 \\ 2 \end{pmatrix}.
\end{equation*}

Auf die Länge der Spannvektoren kommt es nicht an. Mit der Hälfte von $\overrightarrow{QR}$ werden
die Zahlen einfacher, und mit neuen Namen $a$ und $b$ für die Parameter erhalten wir

\begin{equation*}
E: X = \begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix} +
a \cdot \begin{pmatrix} -2 \\ -1 \\ 2 \end{pmatrix} +
b \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}, \quad a, b \in \mathbb{R}.
\end{equation*}

```{figure} pics/ebene_spannvektoren.svg
:name: fig_ebene_spannvektoren
:width: 100%

Darstellung der Ebene $E$ mit zwei verschiedenen Paaren von Spannvektoren, mit Blick senkrecht auf
die Ebene.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Beide Gleichungen beschreiben dieselbe Ebene, nur das Gitter liegt anders. Als Beispiel suchen wir
den Punkt $(5 \mid 1 \mid 2)$ aus dem ersten Abschnitt. Dort gehörten zu ihm die Parameter $s = 1$
und $t = 1$. Jetzt sind es $a = -1$ und $b = 2$:

\begin{equation*}
\begin{pmatrix} 3 \\ 2 \\ 2 \end{pmatrix} +
(-1) \cdot \begin{pmatrix} -2 \\ -1 \\ 2 \end{pmatrix} +
2 \cdot \begin{pmatrix} 0 \\ -1 \\ 1 \end{pmatrix}
= \begin{pmatrix} 3 + 2 + 0 \\ 2 + 1 - 2 \\ 2 - 2 + 2 \end{pmatrix}
= \begin{pmatrix} 5 \\ 1 \\ 2 \end{pmatrix}.
\end{equation*}

```{dropdown} Video "Parameterdarstellung Ebene drei Punkte" von Prof. Hoever
<iframe width="560" height="315" src="https://www.youtube.com/embed/aUohWmcs3Dc"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Liegt ein Punkt in der Ebene?

Gegeben sind die beiden Punkte $C = (1 \mid 3 \mid 2)$ und $D = (3 \mid 3 \mid 2)$. *Liegen sie in
der Ebene $E$?* Wir verwenden die Parameterform mit dem Startpunkt $P$ und gehen vor wie bei einer
Geraden. Zuerst setzen wir $C$ für $X$ ein:

\begin{equation*}
\begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix}
\overset{!}{=} \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
s \cdot \begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} +
t \cdot \begin{pmatrix} 2 \\ -1 \\ 0 \end{pmatrix}.
\end{equation*}

Das sind drei Gleichungen, aber nur zwei Unbekannte. Zwei Zeilen reichen hier, um $s$ und $t$ zu
bestimmen, und die übrige Zeile entscheidet. Am einfachsten beginnen wir mit der dritten Zeile,
denn dort kommt $t$ nicht vor:

\begin{align*}
& 2 = 4 - 2 \cdot s && \mid -4\\
\Rightarrow\quad & -2 = -2 \cdot s && \mid :(-2)\\
\Rightarrow\quad & s = 1
\end{align*}

Das setzen wir in die zweite Zeile ein:

\begin{align*}
& 3 = 1 + 1 \cdot 1 - 1 \cdot t && \mid -2\\
\Rightarrow\quad & 1 = -t && \mid \cdot (-1)\\
\Rightarrow\quad & t = -1
\end{align*}

Andere Werte für $s$ und $t$ kommen nicht infrage. Jetzt entscheidet die erste Zeile, und dort muss
die $x$-Koordinate ${1}$ von $C$ herauskommen:

\begin{equation*}
1 + 2 \cdot 1 + 2 \cdot (-1) = 1.
\end{equation*}

Das stimmt, also liegt $C$ in der Ebene $E$. Die Probe bestätigt das:

\begin{equation*}
P + 1 \cdot \vec{u} + (-1) \cdot \vec{v}
= \begin{pmatrix} 1 \\ 1 \\ 4 \end{pmatrix} +
\begin{pmatrix} 2 \\ 1 \\ -2 \end{pmatrix} +
\begin{pmatrix} -2 \\ 1 \\ 0 \end{pmatrix}
= \begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix}.
\end{equation*}

Der Punkt $D$ unterscheidet sich von $C$ nur in der $x$-Koordinate. Die zweite und die dritte Zeile
bleiben deshalb gleich und liefern wieder $s = 1$ und $t = -1$. In der ersten Zeile müsste jetzt
aber ${3}$ herauskommen:

\begin{equation*}
1 + 2 \cdot 1 + 2 \cdot (-1) = 1 \neq 3.
\end{equation*}

Die erste Zeile geht nicht auf. Es gibt also keine Werte für $s$ und $t$, die alle drei Gleichungen
erfüllen, und $D$ liegt nicht in $E$.

```{figure} pics/punktprobe_ebene.svg
:name: fig_punktprobe_ebene
:width: 90%

Darstellung der Punkte $C$ und $D$ mit Blick entlang der Ebene $E$, die dabei als Linie erscheint.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Schauen wir genau entlang der Ebene, sehen wir den Unterschied. Die Punkte $P$, $Q$, $R$ und $C$
liegen in der Ebene. Der gestrichelte Pfeil zeigt die Änderung der $x$-Koordinate, und die führt von
$C$ aus der Ebene heraus zu $D$.

```{admonition} Punktprobe bei einer Ebene
:class: note
So prüfen wir, ob ein Punkt $A$ in der Ebene
$E: X = P + s \cdot \vec{u} + t \cdot \vec{v}$ liegt:

1. Wir setzen $A$ für $X$ ein und fordern
   $A \overset{!}{=} P + s \cdot \vec{u} + t \cdot \vec{v}$.
2. Wir suchen zwei Zeilen, aus denen wir $s$ und $t$ eindeutig bestimmen können.
3. Wir setzen $s$ und $t$ in die übrige Zeile ein. Ist sie erfüllt, liegt $A$ in $E$. Sonst liegt
   $A$ nicht in $E$.
```

*Mit welchen Zeilen fangen wir an?* Am besten mit einer Zeile, in der genau einer der Spannvektoren
eine Null hat, denn dort steht nur ein Parameter. Gibt es keine solche Zeile, müssen wir zwei
Gleichungen mit zwei Unbekannten gemeinsam lösen.

## Zusammenfassung und Ausblick

Eine Ebene im Raum beschreiben wir mit einem Punkt und zwei Spannvektoren, die nicht parallel sind.
Zu jedem Punkt der Ebene gehört genau ein Paar von Parametern. Die Tabelle fasst zusammen, wie wir
vorgehen.

| Aufgabe | So gehen wir vor |
| :-- | :-- |
| Ebene aus Punkt $P$ und Spannvektoren $\vec{u}$, $\vec{v}$ | $X = P + s \cdot \vec{u} + t \cdot \vec{v}$ |
| Ebene durch $P$, $Q$ und $R$ | $X = P + s \cdot \overrightarrow{PQ} + t \cdot \overrightarrow{PR}$ |
| Punkt der Ebene berechnen | Werte für $s$ und $t$ einsetzen |
| Punktprobe für $A$ | $s$ und $t$ aus zwei Zeilen bestimmen, mit der dritten prüfen |

Die Punktprobe ist mit der Parameterform etwas mühsam, weil wir zuerst zwei Parameter bestimmen
müssen. *Geht das auch mit einer einzigen Rechnung?* Im nächsten Kapitel beschreiben wir dieselbe
Ebene ganz ohne Parameter, und dafür brauchen wir nur noch einen einzigen Vektor.
