---
authors:
  - name: Simone Gramsch
---

# 2.3 Koordinatensysteme

Im letzten Kapitel haben wir die Position des Ellenbogens mit zwei Koordinaten
und die Stellung des Arms mit einem Winkel beschrieben. Jetzt schauen wir von
oben auf den Arbeitstisch des Roboters. Eine Kamera meldet, wo ein Werkstück
liegt, aber der Roboter muss wissen, wie weit er sich drehen und wie weit er
greifen soll. Solche Wechsel zwischen zwei Koordinatensystemen gehören im
Maschinenbau zum Alltag, etwa beim Programmieren von Robotern und
Werkzeugmaschinen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Punkte in der Ebene und im Raum mit **kartesischen
  Koordinaten** angeben.
* [ ] Sie können ein **Rechtssystem** erkennen.
* [ ] Sie können kartesische Koordinaten und **Polarkoordinaten** ineinander
  umrechnen.
```

## Wo liegt das Werkstück?

Die Schulter des Roboters steht mitten auf einem großen Tisch. *Wie beschreibt
die Kamera, wo ein Werkstück liegt?* Sie braucht einen festen Bezugspunkt und
zwei Richtungen. Als Bezugspunkt wählen wir die Schulter. Wenn wir vor dem Tisch
stehen, zeigt die $x$-Achse nach rechts und die $y$-Achse von uns weg. Alle Längen
geben wir in Metern an.

Die Kamera meldet das Werkstück $A = (1.2 \mid 0.9)$. Von der Schulter aus gehen
wir also $1.2~\text{m}$ in Richtung der $x$-Achse und dann $0.9~\text{m}$ in
Richtung der $y$-Achse. Die Abbildung zeigt den Tisch so, wie die Kamera ihn von
oben sieht.

```{figure} pics/arbeitstisch_von_oben.svg
:name: fig_arbeitstisch_von_oben
:width: 80%

Darstellung des Arbeitstischs von oben mit der Schulter im Ursprung und dem
Werkstück $A$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Auf die Reihenfolge der Koordinaten kommt es an, denn der Punkt
$(0.9 \mid 1.2)$ liegt an einer anderen Stelle. Negative Koordinaten bedeuten,
dass wir entgegen der Achsenrichtung gehen. Die beiden Achsen teilen den Tisch in
vier Felder, die **Quadranten**. Wir zählen sie gegen den Uhrzeigersinn und
beginnen rechts oben. Das Werkstück $A$ liegt im ersten Quadranten.

Nun liegt das Werkstück nicht direkt auf dem Tisch, sondern auf einem
$0.4~\text{m}$ hohen Podest. Zwei Koordinaten reichen dann nicht mehr aus. Wir
ergänzen eine $z$-Achse, die senkrecht auf der Tischplatte steht, und erhalten
den Punkt $(1.2 \mid 0.9 \mid 0.4)$. Nach diesem Muster beschreiben wir jeden
Punkt im Raum.

```{admonition} Was ist ... ein kartesisches Koordinatensystem?
:class: note
Ein **kartesisches Koordinatensystem** besteht aus Achsen, die sich im
**Ursprung** $O$ schneiden und paarweise senkrecht aufeinander stehen. Alle
Achsen haben dieselbe Längeneinheit.

* In der Ebene beschreiben wir einen Punkt mit zwei Koordinaten,
  $P = (x \mid y)$.
* Im Raum beschreiben wir einen Punkt mit drei Koordinaten,
  $P = (x \mid y \mid z)$.

Diese Zahlen heißen **kartesische Koordinaten** von $P$.
```

Alle Punkte der Tischplatte haben die Koordinate $z = 0$. Das Werkstück auf dem
Podest liegt $0.4~\text{m}$ über dem Punkt $(1.2 \mid 0.9 \mid 0)$.

Eine Frage haben wir dabei stillschweigend entschieden. *Zeigt die $z$-Achse nach
oben oder nach unten?* Senkrecht auf der Tischplatte steht sie in beiden Fällen.
Zeigt sie nach unten, hat dasselbe Werkstück die Koordinaten
$(1.2 \mid 0.9 \mid -0.4)$. Rechnet die Kamera mit der einen und der Roboter mit
der anderen Richtung, sucht der Greifer das Werkstück unter der Tischplatte.

```{figure} pics/rechtssystem_linkssystem.svg
:name: fig_rechtssystem_linkssystem
:width: 100%

Darstellung desselben Werkstücks in einem Rechtssystem (links) und in einem
Linkssystem (rechts).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Damit alle dasselbe meinen, gibt es eine Vereinbarung. Wir können sie mit der
rechten Hand überprüfen.

```{admonition} Was ist ... ein Rechtssystem?
:class: note
Wir spreizen Daumen, Zeigefinger und Mittelfinger der rechten Hand so, dass sie
paarweise senkrecht aufeinander stehen. Drei Achsen bilden ein **Rechtssystem**,
wenn die Finger gleichzeitig in Richtung der Achsen zeigen können:

* der Daumen in Richtung der $x$-Achse,
* der Zeigefinger in Richtung der $y$-Achse,
* der Mittelfinger in Richtung der $z$-Achse.

Gelingt das nur mit der linken Hand, bilden die Achsen ein **Linkssystem**.
```

Probieren wir es am Arbeitstisch aus. Der Daumen der rechten Hand zeigt nach
rechts, der Zeigefinger über den Tisch von uns weg. Dann zeigt der Mittelfinger
nach oben. Die $z$-Achse muss also nach oben zeigen, und das Werkstück hat die
Koordinaten $(1.2 \mid 0.9 \mid 0.4)$. Drehen wir die ganze Hand, bleibt es ein
Rechtssystem. Es ist also nicht festgelegt, dass die $z$-Achse nach oben zeigt.
Entscheidend ist, wie die drei Achsen zueinander liegen. Vertauschen wir
dagegen die $x$-Achse und die $y$-Achse, wird aus dem Rechtssystem ein
Linkssystem. Wir verwenden immer ein Rechtssystem.

## Reichen ein Abstand und ein Winkel aus?

Für den Rest des Kapitels liegen alle Werkstücke direkt auf dem Tisch. Wir
bleiben also in der Ebene. Der Roboter selbst kennt weder $x$ noch $y$. Er weiß
nur, in welche Richtung er sich gedreht hat und wie weit der Greifer von der
Schulter entfernt ist. Wie er dafür den Ellenbogen beugt, spielt hier keine
Rolle. Im Moment beträgt der Abstand $1.4~\text{m}$, und die Richtung zum Greifer
bildet mit der $x$-Achse einen Winkel von $150^\circ$. *Welche kartesischen
Koordinaten hat der Greifer?*

Wäre der Greifer nur $1~\text{m}$ entfernt, würde er auf dem Einheitskreis
liegen. Seine Koordinaten wären dann $\cos(150^\circ)$ und $\sin(150^\circ)$. Der
tatsächliche Abstand ist $1.4$-mal so groß, die Richtung ist dieselbe. Also
werden auch beide Koordinaten $1.4$-mal so groß:

\begin{align*}
x &= 1.4 \cdot \cos(150^\circ) \approx -1.21,\\
y &= 1.4 \cdot \sin(150^\circ) = 0.7.
\end{align*}

Der Greifer befindet sich im Punkt $(-1.21 \mid 0.7)$, also im zweiten
Quadranten. Das passt zu einem Winkel zwischen $90^\circ$ und $180^\circ$. Auch
der Abstand stimmt, denn nach dem Satz des Pythagoras ist

\begin{equation*}
\sqrt{(-1.21)^2 + 0.7^2} \approx 1.40.
\end{equation*}

```{figure} pics/polarkoordinaten.svg
:name: fig_polarkoordinaten
:width: 70%

Darstellung des Greifers mit dem Abstand $r = 1.4$ und dem Winkel
$\varphi = 150^\circ$ sowie seinen kartesischen Koordinaten.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Ein Abstand und ein Winkel legen den Punkt also eindeutig fest. Auf diese Weise
können wir jeden Punkt der Ebene angeben, denn der Winkel bestimmt die Richtung
und der Abstand, wie weit wir in diese Richtung gehen.

```{admonition} Was sind ... Polarkoordinaten?
:class: note
Die **Polarkoordinaten** eines Punktes $P$ in der Ebene sind

* der **Radius** $r \geq 0$, das ist der Abstand vom Ursprung, und
* der **Polarwinkel** $\varphi$ (gelesen: phi) zwischen der positiven $x$-Achse
  und der Strecke vom Ursprung zu $P$, gemessen gegen den Uhrzeigersinn.

Aus den Polarkoordinaten erhalten wir die kartesischen Koordinaten mit

\begin{align*}
x &= r \cdot \cos(\varphi),\\
y &= r \cdot \sin(\varphi).
\end{align*}
```

Der Greifer hat die Polarkoordinaten $r = 1.4$ und $\varphi = 150^\circ$. Dreht
sich der Roboter weiter auf $270^\circ$, ohne den Abstand zu ändern, erhalten wir

\begin{align*}
x &= 1.4 \cdot \cos(270^\circ) = 0,\\
y &= 1.4 \cdot \sin(270^\circ) = -1.4.
\end{align*}

Der Greifer befindet sich dann auf der negativen $y$-Achse, genau
$1.4~\text{m}$ vom Ursprung entfernt.

Nach einer vollen Umdrehung zeigt der Arm wieder in dieselbe Richtung. Die Winkel
$150^\circ$ und $510^\circ$ gehören deshalb zum selben Punkt. Damit jeder Punkt
nur einen Winkel hat, vereinbaren wir $0^\circ \leq \varphi < 360^\circ$. Eine
Ausnahme bleibt der Ursprung. Dort ist $r = 0$, und jeder Winkel ist richtig.

## Wohin muss sich der Arm drehen?

Zurück zum Werkstück $A = (1.2 \mid 0.9)$. Diesmal kennen wir die kartesischen
Koordinaten von der Kamera, und der Roboter braucht Abstand und Winkel. Die
Strecke von der Schulter zum Werkstück ist die Hypotenuse eines rechtwinkligen
Dreiecks mit den Katheten $1.2$ und $0.9$. Daraus folgt

\begin{align*}
r &= \sqrt{1.2^2 + 0.9^2} = \sqrt{2.25} = 1.5,\\[1ex]
\varphi &= \arctan\left(\frac{0.9}{1.2}\right) = \arctan(0.75) \approx 36.87^\circ.
\end{align*}

Zur Probe rechnen wir zurück. Es ist $1.5 \cdot \cos(36.87^\circ) \approx 1.2$
und $1.5 \cdot \sin(36.87^\circ) \approx 0.9$. Der Radius verrät uns auch, ob der
Roboter das Werkstück überhaupt erreicht. Mit gestrecktem Arm kommt er
$1.6~\text{m}$ weit, also ist $A$ in Reichweite. Ein Werkstück im Punkt
$(1.2 \mid 1.2)$ wäre es nicht, denn dort ist $r = \sqrt{2.88} \approx 1.70$. An
den kartesischen Koordinaten allein sehen wir das nicht sofort.

Jetzt meldet die Kamera ein zweites Werkstück $B = (-1.2 \mid -0.9)$. Der Radius
ist wieder $1.5$, weil beim Quadrieren die Minuszeichen wegfallen. *Und der
Winkel?* Der Taschenrechner liefert

\begin{equation*}
\arctan\left(\frac{-0.9}{-1.2}\right) = \arctan(0.75) \approx 36.87^\circ.
\end{equation*}

Das ist derselbe Winkel wie bei $A$. Der Arm würde sich zum falschen Werkstück
drehen.

```{figure} pics/arctan_quadranten.svg
:name: fig_arctan_quadranten
:width: 75%

Darstellung der Werkstücke $A$ und $B$ mit ihren Polarwinkeln.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Im Bruch kürzen sich die beiden Minuszeichen weg. Der Taschenrechner bekommt nur
die Zahl $0.75$ und kann nicht wissen, zu welchem der beiden Punkte sie gehört.
In der Abbildung sehen wir, dass $B$ von der Schulter aus genau in der
entgegengesetzten Richtung liegt. Bis dorthin fehlt eine halbe Umdrehung:

\begin{equation*}
\varphi \approx 36.87^\circ + 180^\circ = 216.87^\circ.
\end{equation*}

Die Probe bestätigt das, denn $1.5 \cdot \cos(216.87^\circ) \approx -1.2$ und
$1.5 \cdot \sin(216.87^\circ) \approx -0.9$. Der Arkustangens liefert nur Winkel
zwischen $-90^\circ$ und $90^\circ$, also Richtungen in der rechten Hälfte des
Tisches. Für Punkte in der linken Hälfte müssen wir immer eine halbe Umdrehung
ergänzen.

```{admonition} Von kartesischen Koordinaten zu Polarkoordinaten
:class: note
Gegeben ist ein Punkt $P = (x \mid y)$, der nicht der Ursprung ist.

1. Wir skizzieren den Punkt und lesen ab, in welchem Quadranten er liegt.
2. Wir berechnen den Radius $r = \sqrt{x^2 + y^2}$.
3. Für $x \neq 0$ berechnen wir $\arctan\left(\frac{y}{x}\right)$ und passen den
   Winkel an:
   * Für $x < 0$ addieren wir $180^\circ$.
   * Für $x > 0$ und $y < 0$ addieren wir $360^\circ$.
   * Für $x > 0$ und $y \geq 0$ bleibt der Winkel, wie er ist.
4. Für $x = 0$ liegt der Punkt auf der $y$-Achse. Dann ist $\varphi = 90^\circ$
   für $y > 0$ und $\varphi = 270^\circ$ für $y < 0$.
```

Wir wenden das Verfahren auf die beiden Quadranten an, die noch fehlen. Das
Werkstück $C = (-1.2 \mid 0.9)$ liegt links oben im zweiten Quadranten, das
Werkstück $D = (1.2 \mid -0.9)$ rechts unten im vierten. Beide haben den Radius
${1.5}$, und in beiden Fällen ist der Quotient aus $y$ und $x$ gleich ${-0.75}$. Der
Taschenrechner liefert $\arctan(-0.75) \approx -36.87^\circ$. In der Abbildung
ist dieser Winkel gestrichelt eingezeichnet.

```{figure} pics/arctan_anpassen.svg
:name: fig_arctan_anpassen
:width: 75%

Darstellung der Werkstücke $C$ und $D$ mit ihren Polarwinkeln und dem vom
Taschenrechner angezeigten Winkel.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der angezeigte Winkel führt zu $D$. Die Richtung stimmt dort also schon, nur
liegt der Winkel nicht zwischen $0^\circ$ und $360^\circ$. Deshalb addieren wir
eine volle Umdrehung. Das Werkstück $C$ liegt genau gegenüber, hier fehlt eine
halbe Umdrehung:

\begin{align*}
\varphi_C &\approx -36.87^\circ + 180^\circ = 143.13^\circ,\\
\varphi_D &\approx -36.87^\circ + 360^\circ = 323.13^\circ.
\end{align*}

Die Winkel passen zu den Quadranten, denn $143.13^\circ$ liegt zwischen
$90^\circ$ und $180^\circ$, und $323.13^\circ$ liegt zwischen $270^\circ$ und
$360^\circ$. Auch die Proben gehen auf:

\begin{align*}
1.5 \cdot \cos(143.13^\circ) &\approx -1.2, & 1.5 \cdot \sin(143.13^\circ) &\approx 0.9,\\
1.5 \cdot \cos(323.13^\circ) &\approx 1.2, & 1.5 \cdot \sin(323.13^\circ) &\approx -0.9.
\end{align*}

Damit findet der Roboter alle vier Werkstücke.

```{admonition} Stolperfalle: Winkel ohne Skizze
:class: danger
Wer den angezeigten Winkel ungeprüft übernimmt, landet bei jedem Punkt mit
negativer $x$-Koordinate genau auf der gegenüberliegenden Seite. Der Radius
stimmt trotzdem, deshalb fällt der Fehler beim Abstand nicht auf. Eine kleine
Skizze oder die Probe mit $x = r \cdot \cos(\varphi)$ und
$y = r \cdot \sin(\varphi)$ deckt ihn auf, denn dann haben beide Koordinaten das
falsche Vorzeichen.
```

## Zusammenfassung und Ausblick

Kartesische Koordinaten beschreiben einen Punkt durch Strecken entlang der
Achsen, Polarkoordinaten durch einen Abstand und einen Winkel. Beide Angaben
enthalten dieselbe Information, und wir können sie ineinander umrechnen:

| Gegeben | Gesucht | Formel |
| :-- | :-- | :-- |
| $r$ und $\varphi$ | $x$ und $y$ | $x = r \cdot \cos(\varphi)$, $y = r \cdot \sin(\varphi)$ |
| $x$ und $y$ | $r$ | $r = \sqrt{x^2 + y^2}$ |
| $x$ und $y$ | $\varphi$ | für $x \neq 0$: $\arctan\left(\frac{y}{x}\right)$, danach an den Quadranten anpassen; für $x = 0$: aus der Skizze ablesen |

Im Raum kommt eine dritte Koordinate dazu, und die Achsen bilden ein
Rechtssystem.

Bisher haben wir nur beschrieben, wo sich der Greifer befindet. *Wie geben wir an,
wie er sich von einem Werkstück zum nächsten bewegen muss?* Dafür brauchen wir
Vektoren, und mit ihnen beginnen wir im nächsten Kapitel.
