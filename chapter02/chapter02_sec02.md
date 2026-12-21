---
authors:
  - name: Simone Gramsch
---

# 2.2 Einheitskreis und allgemeine Dreiecke

Im letzten Kapitel haben wir Sinus und Kosinus im rechtwinkligen Dreieck
kennengelernt. Offen geblieben ist, was der Taschenrechner meint, wenn er für
$\sin(120^\circ)$ einen Wert anzeigt. Diese Frage klären wir jetzt an einem
Roboterarm, denn er dreht sich mühelos über $90^\circ$ hinaus. Danach berechnen
wir auch Dreiecke, die keinen rechten Winkel haben. Im Maschinenbau kommen sie
bei Gelenkarmen, Baggern und Kurbeltrieben vor.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Sinus und Kosinus am **Einheitskreis** ablesen.
* [ ] Sie kennen die Werte von Sinus und Kosinus für $0^\circ$, $30^\circ$,
  $45^\circ$, $60^\circ$ und $90^\circ$.
* [ ] Sie können $\sin^2(\alpha) + \cos^2(\alpha) = 1$ begründen und anwenden.
* [ ] Sie können allgemeine Dreiecke mit **Sinussatz** und **Kosinussatz**
  berechnen.
```

## Wo ist der Ellenbogen, wenn sich der Arm über 90° hinaus dreht?

Ein einfacher Roboterarm ist wie unser eigener Arm aufgebaut. Auch in der Robotik
heißen die beiden Gelenke Schulter und Ellenbogen. Der Oberarm verbindet sie
miteinander, danach folgt der Unterarm. An dessen Ende sitzt statt einer Hand ein
Greifer.

Wir betrachten zunächst nur den Oberarm. Er ist $1~\text{m}$ lang und dreht sich
um die Schulter. Den Winkel messen wir von der Waagerechten aus gegen den
Uhrzeigersinn. *Wo befindet sich der Ellenbogen?*

Wir legen den Ursprung eines Koordinatensystems in die Schulter und rechnen in
Metern. Bei einem Winkel von $60^\circ$ bildet der Oberarm die Hypotenuse eines
rechtwinkligen Dreiecks. Sie hat die Länge $1$, also erhalten wir

\begin{align*}
x &= 1 \cdot \cos(60^\circ) = 0.5,\\
y &= 1 \cdot \sin(60^\circ) \approx 0.87.
\end{align*}

Der Ellenbogen liegt im Punkt $(0.5 \mid 0.87)$. Jetzt dreht sich der Arm weiter
bis $120^\circ$. Ein rechtwinkliges Dreieck mit diesem Winkel gibt es nicht. Die
Position des Ellenbogens gibt es aber sehr wohl, wie die Abbildung zeigt.

```{figure} pics/roboterarm_einheitskreis.svg
:name: fig_roboterarm_einheitskreis
:width: 70%

Darstellung des 1 m langen Oberarms bei 60° (durchgezogen) und bei 120°
(gestrichelt).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Von $120^\circ$ bis zur Waagerechten auf der linken Seite fehlen
$180^\circ - 120^\circ = 60^\circ$. Der Arm steht also spiegelbildlich zur ersten
Stellung. Die Höhe ist dieselbe, aber der Ellenbogen befindet sich jetzt links
von der Schulter, im Punkt $(-0.5 \mid 0.87)$. Und was sagt der Taschenrechner?
Er liefert $\cos(120^\circ) = -0.5$ und $\sin(120^\circ) \approx 0.87$. Das sind
genau die beiden Koordinaten.

```{admonition} Was sind ... Sinus und Kosinus am Einheitskreis?
:class: note
Der **Einheitskreis** ist der Kreis mit dem Radius $1$ um den Ursprung. Zu jedem
Winkel $\alpha$ gehört ein Punkt $P$ auf dem Einheitskreis. Wir messen $\alpha$
von der positiven $x$-Achse aus gegen den Uhrzeigersinn, negative Winkel im
Uhrzeigersinn. Der Punkt $P$ hat die Koordinaten

\begin{equation*}
P = (\cos(\alpha) \mid \sin(\alpha)).
\end{equation*}

Der Kosinus ist also die $x$-Koordinate, der Sinus die $y$-Koordinate.
```

Für spitze Winkel stimmt das mit den Seitenverhältnissen im rechtwinkligen
Dreieck überein, denn die Hypotenuse hat hier die Länge $1$. Jetzt können wir
den Arm aber beliebig weit drehen. Bei $90^\circ$ zeigt er senkrecht nach oben,
also ist $\cos(90^\circ) = 0$ und $\sin(90^\circ) = 1$. Bei $180^\circ$ zeigt er
waagerecht nach links, also ist $\cos(180^\circ) = -1$ und
$\sin(180^\circ) = 0$. Bei $210^\circ$ befindet sich der Ellenbogen links
unterhalb der Schulter. Beide Koordinaten müssen negativ sein, und der
Taschenrechner bestätigt das mit $\cos(210^\circ) \approx -0.87$ und
$\sin(210^\circ) = -0.5$.

Die Spiegelung von $60^\circ$ auf $120^\circ$ funktioniert mit jedem anderen
Winkel genauso. Daraus wird eine Regel, die wir gleich mehrfach brauchen.

```{admonition} Sinus und Kosinus beim Spiegeln
:class: note
Für jeden Winkel $\alpha$ gilt

\begin{align*}
\sin(180^\circ - \alpha) &= \sin(\alpha),\\
\cos(180^\circ - \alpha) &= -\cos(\alpha).
\end{align*}

Zwischen $90^\circ$ und $180^\circ$ ist der Sinus also positiv und der Kosinus
negativ.
```

Für $\alpha = 60^\circ$ ist $180^\circ - \alpha = 120^\circ$. Die Regel liefert
$\sin(120^\circ) = \sin(60^\circ) \approx 0.87$ und
$\cos(120^\circ) = -\cos(60^\circ) = -0.5$, wie wir es am Arm gesehen haben.

## Welche Werte kennen wir ohne Taschenrechner?

Drehen wir die Frage um. Eine Kamera meldet, dass sich der Ellenbogen genau
$0.8~\text{m}$ über der Schulter befindet. *Wie weit ist er seitlich von ihr
entfernt?* Der Oberarm ist weiterhin $1~\text{m}$ lang, also hilft uns der Satz
des Pythagoras:

\begin{align*}
& x^2 + 0.8^2 = 1^2 && \mid -0.8^2\\
\Rightarrow\quad & x^2 = 0.36 && \mid \text{Wurzel ziehen, beide Vorzeichen}\\
\Rightarrow\quad & x = 0.6 \;\text{ oder }\; x = -0.6.
\end{align*}

Die Probe ist in beiden Fällen dieselbe, denn
$(\pm 0.6)^2 + 0.8^2 = 0.36 + 0.64 = 1$. Diesmal sind beide Vorzeichen sinnvoll,
weil $x$ eine Koordinate ist und keine Länge. Der Arm kann nach rechts oder nach
links zeigen. Die Höhe allein verrät uns nicht, welche der beiden Stellungen
vorliegt.

Ausgenutzt haben wir nur, dass der Arm die Länge $1$ hat. Das gilt für jeden
Winkel, und die Koordinaten des Ellenbogens sind immer $\cos(\alpha)$ und
$\sin(\alpha)$.

```{admonition} Trigonometrischer Pythagoras
:class: note
Für jeden Winkel $\alpha$ gilt

\begin{equation*}
\sin^2(\alpha) + \cos^2(\alpha) = 1.
\end{equation*}

Dabei ist $\sin^2(\alpha)$ eine Kurzschreibweise für $(\sin(\alpha))^2$.
```

Mit dieser Formel berechnen wir jetzt den genauen Wert von $\sin(60^\circ)$. Der
Kosinus ist $\cos(60^\circ) = \frac{1}{2}$, denn das rechtwinklige Dreieck ist
ein halbes gleichseitiges Dreieck mit der Seitenlänge $1$.

```{figure} pics/dreiecke_besondere_winkel.svg
:name: fig_dreiecke_besondere_winkel
:width: 80%

Darstellung eines halben gleichseitigen Dreiecks mit der Seitenlänge 1 und eines
halben Quadrats mit der Diagonale 1.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Wir setzen ein und lösen nach dem Sinus auf:

\begin{align*}
& \sin^2(60^\circ) + \left(\frac{1}{2}\right)^2 = 1 && \mid -\frac{1}{4}\\[1ex]
\Rightarrow\quad & \sin^2(60^\circ) = \frac{3}{4} && \mid \text{Wurzel ziehen, nur positiv, weil } 60^\circ \text{ spitz ist}\\[1ex]
\Rightarrow\quad & \sin(60^\circ) = \frac{\sqrt{3}}{2} \approx 0.87.
\end{align*}

Der Wert passt zur Höhe des Ellenbogens im ersten Abschnitt. Der andere spitze
Winkel in diesem Dreieck hat $30^\circ$. Für ihn tauschen Gegenkathete und
Ankathete die Rollen, also ist $\sin(30^\circ) = \frac{1}{2}$ und
$\cos(30^\circ) = \frac{\sqrt{3}}{2}$. Bei $45^\circ$ sind beide Katheten gleich
lang. Aus $2\sin^2(45^\circ) = 1$ folgt
$\sin(45^\circ) = \cos(45^\circ) = \frac{\sqrt{2}}{2}$. Diese Werte sollten wir
auswendig kennen:

| Gradmaß | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
| :-- | :-: | :-: | :-: | :-: | :-: |
| Bogenmaß | ${0}$ | $\frac{1}{6}\pi$ | $\frac{1}{4}\pi$ | $\frac{1}{3}\pi$ | $\frac{1}{2}\pi$ |
| $\sin(\alpha)$ | ${0}$ | $\frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | ${1}$ |
| $\cos(\alpha)$ | ${1}$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | ${0}$ |

Eine Eselsbrücke hilft beim Merken. Die Sinuswerte lauten der Reihe nach
$\frac{\sqrt{0}}{2}$, $\frac{\sqrt{1}}{2}$, $\frac{\sqrt{2}}{2}$,
$\frac{\sqrt{3}}{2}$ und $\frac{\sqrt{4}}{2}$. Beim Kosinus läuft die Reihe
rückwärts. Zusammen mit der Spiegelung kennen wir damit auch die genauen Werte
für den Arm bei $120^\circ$:

\begin{equation*}
\sin(120^\circ) = \frac{\sqrt{3}}{2}, \quad \cos(120^\circ) = -\frac{1}{2}.
\end{equation*}

## Wie weit reicht der Arm mit zwei Gliedern?

Jetzt kommt der Unterarm dazu. Er ist $0.6~\text{m}$ lang, und der Ellenbogen ist
so gebeugt, dass Oberarm und Unterarm einen Winkel von $120^\circ$ einschließen.
*Wie weit ist der Greifer von der Schulter entfernt?*

Schulter, Greifer und Ellenbogen bilden ein Dreieck ohne rechten Winkel. Seine
Ecken nennen wir $A$, $B$ und $C$. Wie üblich liegt die Seite $a$ der Ecke $A$
mit dem Winkel $\alpha$ gegenüber, und entsprechend geht es mit den anderen
Seiten weiter. Bekannt sind also der Unterarm $a = 0.6~\text{m}$, der Oberarm
$b = 1~\text{m}$ und der Winkel $\gamma = 120^\circ$. Gesucht ist die Entfernung
$c$.

```{figure} pics/roboterarm_dreieck.svg
:name: fig_roboterarm_dreieck
:width: 60%

Darstellung des Dreiecks aus Schulter, Greifer und Ellenbogen mit der Höhe h.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Wir legen den Ursprung diesmal in den Ellenbogen und rechnen wieder in Metern.
Der Greifer liegt im Punkt $(0.6 \mid 0)$. Die Schulter liegt auf dem Einheitskreis
beim Winkel $120^\circ$, also im Punkt

\begin{equation*}
\left(-\frac{1}{2} \;\middle|\; \frac{\sqrt{3}}{2}\right).
\end{equation*}

Waagerecht sind die beiden Punkte $0.6 + 0.5 = 1.1$ voneinander entfernt,
senkrecht $\frac{\sqrt{3}}{2}$. Das sind die Katheten des großen rechtwinkligen
Dreiecks in der Abbildung, und $c$ ist seine Hypotenuse:

\begin{align*}
& c^2 = 1.1^2 + \left(\frac{\sqrt{3}}{2}\right)^2 && \mid \text{ausrechnen}\\[1ex]
\Rightarrow\quad & c^2 = 1.21 + 0.75 = 1.96 && \mid \text{Wurzel ziehen, nur positiv, weil } c \text{ eine Länge ist}\\[1ex]
\Rightarrow\quad & c = 1.4.
\end{align*}

Der Greifer ist $1.4~\text{m}$ von der Schulter entfernt. Das ist wie erwartet
weniger als beim gestreckten Arm mit $1.6~\text{m}$. Dieselbe Rechnung
funktioniert auch mit Buchstaben. Die Schulter liegt dann im Punkt
$(b\cos(\gamma) \mid b\sin(\gamma))$ und der Greifer im Punkt $(a \mid 0)$:

\begin{align*}
c^2 &= (a - b\cos(\gamma))^2 + (b\sin(\gamma))^2\\
&= a^2 - 2ab\cos(\gamma) + b^2\left(\cos^2(\gamma) + \sin^2(\gamma)\right).
\end{align*}

Die letzte Klammer hat den Wert $1$, und übrig bleibt eine Formel, die für jedes
Dreieck gilt.

```{admonition} Kosinussatz
:class: note
In einem Dreieck mit den Seiten $a$, $b$ und $c$ und dem Winkel $\gamma$
gegenüber von $c$ gilt der **Kosinussatz**:

\begin{equation*}
c^2 = a^2 + b^2 - 2ab\cos(\gamma).
\end{equation*}

Er hilft uns, wenn wir zwei Seiten und den eingeschlossenen Winkel oder alle drei
Seiten kennen. Für die anderen Seiten gilt er entsprechend:

\begin{align*}
a^2 &= b^2 + c^2 - 2bc\cos(\alpha),\\
b^2 &= a^2 + c^2 - 2ac\cos(\beta).
\end{align*}
```

Für unseren Arm liefert der Kosinussatz

\begin{equation*}
c^2 = 0.6^2 + 1^2 - 2 \cdot 0.6 \cdot 1 \cdot \left(-\frac{1}{2}\right)
= 1.36 + 0.6 = 1.96,
\end{equation*}

also wieder $c = 1.4$. Weil der Kosinus von $120^\circ$ negativ ist, wird der
letzte Term addiert. Bei $\gamma = 90^\circ$ fällt er wegen $\cos(90^\circ) = 0$
ganz weg, und es bleibt der Satz des Pythagoras.

In der Praxis stellt sich die Frage oft andersherum. Ein Werkstück liegt
$1.3~\text{m}$ von der Schulter entfernt. *Welchen Winkel muss der Ellenbogen
einnehmen, damit der Greifer es erreicht?* Jetzt kennen wir alle drei Seiten und
suchen $\gamma$:

\begin{align*}
& 1.3^2 = 0.6^2 + 1^2 - 2 \cdot 0.6 \cdot 1 \cdot \cos(\gamma) && \mid \text{ausrechnen}\\
\Rightarrow\quad & 1.69 = 1.36 - 1.2\cos(\gamma) && \mid -1.36\\
\Rightarrow\quad & 0.33 = -1.2\cos(\gamma) && \mid :(-1.2)\\
\Rightarrow\quad & \cos(\gamma) = -0.275 && \mid \arccos \text{ anwenden}\\
\Rightarrow\quad & \gamma \approx 105.96^\circ.
\end{align*}

Zur Probe setzen wir den Winkel ein und erhalten
$1.36 - 1.2\cos(105.96^\circ) \approx 1.69 = 1.3^2$. Der Ellenbogen muss also
etwas stärker gebeugt werden als bei $120^\circ$. Das passt, denn der Greifer ist
näher an der Schulter.

Zurück zur Stellung mit $\gamma = 120^\circ$ und $c = 1.4$. *Wie groß sind die
Winkel am Greifer und an der Schulter?* Dafür nutzen wir die Höhe $h$ aus der
Abbildung. Sie kommt in zwei rechtwinkligen Dreiecken vor. Im großen Dreieck ist
$h = c\sin(\beta)$. Im kleinen Dreieck links hat der Winkel am Ellenbogen
$180^\circ - \gamma$, also ist $h = b\sin(180^\circ - \gamma) = b\sin(\gamma)$.
Wir setzen beide Terme gleich:

\begin{align*}
& 1.4 \cdot \sin(\beta) = 1 \cdot \sin(120^\circ) && \mid :1.4\\
\Rightarrow\quad & \sin(\beta) \approx 0.6186 && \mid \arcsin \text{ anwenden, } \beta \text{ ist spitz, weil } \gamma > 90^\circ\\
\Rightarrow\quad & \beta \approx 38.21^\circ.
\end{align*}

Teilen wir $c\sin(\beta) = b\sin(\gamma)$ durch $\sin(\beta)$ und
$\sin(\gamma)$, steht auf beiden Seiten eine Seite geteilt durch den Sinus des
gegenüberliegenden Winkels. Für die dritte Seite ergibt sich derselbe Wert.

```{admonition} Sinussatz
:class: note
In jedem Dreieck gilt der **Sinussatz**:

\begin{equation*}
\frac{a}{\sin(\alpha)} = \frac{b}{\sin(\beta)} = \frac{c}{\sin(\gamma)}.
\end{equation*}

Er hilft uns, wenn wir eine Seite und den gegenüberliegenden Winkel sowie eine
weitere Seite oder einen weiteren Winkel kennen.
```

Für den Winkel $\alpha$ an der Schulter verwenden wir den ersten und den letzten
Bruch:

\begin{align*}
& \frac{0.6}{\sin(\alpha)} = \frac{1.4}{\sin(120^\circ)} && \mid \text{Kehrwert auf beiden Seiten}\\[2ex]
\Rightarrow\quad & \frac{\sin(\alpha)}{0.6} = \frac{\sin(120^\circ)}{1.4} && \mid \cdot 0.6\\[2ex]
\Rightarrow\quad & \sin(\alpha) \approx 0.3712 && \mid \arcsin \text{ anwenden, } \alpha \text{ ist spitz, weil } \gamma > 90^\circ\\[1ex]
\Rightarrow\quad & \alpha \approx 21.79^\circ.
\end{align*}

Die Probe machen wir mit der Winkelsumme im Dreieck. Es ist
$21.79^\circ + 38.21^\circ + 120^\circ = 180^\circ$. Damit sind alle Seiten und
Winkel des Arms bekannt.

```{admonition} Stolperfalle: Stumpfe Winkel mit dem Sinussatz
:class: danger
Berechnen wir den Winkel am Ellenbogen mit dem Sinussatz aus $b$, $c$ und
$\beta$, erhalten wir $\sin(\gamma) \approx 0.87$. Der Taschenrechner macht
daraus $\gamma \approx 60^\circ$ statt $120^\circ$, denn beide Winkel haben
denselben Sinus, und $\arcsin$ liefert nie einen stumpfen Winkel. Die Winkelsumme
deckt den Fehler auf: $21.79^\circ + 38.21^\circ + 60^\circ$ ergibt nur
$120^\circ$.

Beim Sinussatz prüfen wir deshalb immer, ob auch $180^\circ$ minus dem
angezeigten Winkel infrage kommt. Beim Kosinussatz entfällt das, weil der Kosinus
stumpfer Winkel negativ ist.
```

## Zusammenfassung und Ausblick

Am Einheitskreis sind Kosinus und Sinus die Koordinaten eines Punktes. Dadurch
haben sie auch für Winkel über $90^\circ$ eine Bedeutung, und wir können
Dreiecke ohne rechten Winkel berechnen. Welcher Satz passt, hängt wieder davon
ab, was gegeben ist:

| Gegeben | Gesucht | Satz |
| :-- | :-- | :-- |
| zwei Seiten und der eingeschlossene Winkel | dritte Seite | Kosinussatz |
| drei Seiten | Winkel | Kosinussatz |
| eine Seite und zwei Winkel | weitere Seite | Winkelsumme und Sinussatz |
| zwei Seiten und ein gegenüberliegender Winkel | weiterer Winkel | Sinussatz, auf zwei Lösungen achten |

Die Position des Ellenbogens haben wir auf zwei Arten beschrieben, mit den
Koordinaten $x$ und $y$ und mit dem Winkel des Oberarms. *Reichen ein Abstand
und ein Winkel aus, um jeden Punkt der Ebene anzugeben?* Das untersuchen wir im
nächsten Kapitel über Koordinatensysteme.
