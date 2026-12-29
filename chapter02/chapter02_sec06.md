---
authors:
  - name: Simone Gramsch
---

# 2.6 Betrag und Abstand

Im letzten Kapitel haben wir den direkten Weg des Greifers zur Ablage in
Komponenten berechnet. Wie lang dieser Weg ist, wissen wir noch nicht. Das holen
wir jetzt nach und berechnen Längen und Abstände im Raum. Im Maschinenbau gibt die
Länge eines Vektors zum Beispiel an, wie stark eine Kraft oder wie hoch eine
Geschwindigkeit ist.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können den **Betrag eines Vektors** berechnen.
* [ ] Sie können einen Vektor **normieren**.
* [ ] Sie können **Abstand** und **Mittelpunkt** zweier Punkte berechnen.
```

## Wie lang ist der direkte Weg?

Der Greifer startet im Punkt $P = (0.8 \mid 0.3 \mid 0)$ auf dem Tisch. Die Ablage
$A = (1.2 \mid 0.9 \mid 0.4)$ befindet sich auf einem Podest. Alle Koordinaten
sind in Metern angegeben. Der direkte Weg ist

\begin{equation*}
\overrightarrow{PA} = \begin{pmatrix} 0.4 \\ 0.6 \\ 0.4 \end{pmatrix}.
\end{equation*}

*Wie lang ist er?* In der Ebene würden wir den Satz des Pythagoras verwenden. Im
Raum geht das auch, wir brauchen ihn nur zweimal.

```{figure} pics/betrag_raum.svg
:name: fig_betrag_raum
:width: 70%

Darstellung von $\overrightarrow{PA}$ mit zwei rechtwinkligen Dreiecken, von denen
eines in der $xy$-Ebene liegt und das andere senkrecht darauf steht.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Das erste Dreieck liegt auf dem Tisch. Seine Katheten sind ${0.4}$ und ${0.6}$ lang,
und seine Hypotenuse nennen wir $c$. Das zweite Dreieck steht senkrecht auf dem
Tisch. Seine Katheten sind $c$ und die Höhe ${0.4}$, und seine Hypotenuse ist der
gesuchte Weg $\ell$. Der Satz des Pythagoras liefert

\begin{align*}
c^2 &= 0.4^2 + 0.6^2 = 0.52,\\
\ell^2 &= c^2 + 0.4^2 = 0.52 + 0.16 = 0.68.
\end{align*}

Der direkte Weg ist also $\ell = \sqrt{0.68} \approx 0.82$ Meter lang. Die
Zwischenlänge $c$ brauchen wir eigentlich gar nicht. Setzen wir die erste Zeile in
die zweite ein, steht unter der Wurzel die Summe der drei quadrierten Komponenten.

```{admonition} Was ist ... der Betrag eines Vektors?
:class: note
Der **Betrag** $|\vec{v}|$ eines Vektors $\vec{v}$ ist seine Länge. Im Raum gilt

\begin{equation*}
|\vec{v}| = \sqrt{v_x^2 + v_y^2 + v_z^2}.
\end{equation*}

In der Ebene fällt der Summand $v_z^2$ weg.
```

Auch für den Weg über die Prüfstation $Q = (1.4 \mid 0.5 \mid 0)$ können wir jetzt
die Längen berechnen. Er besteht aus den beiden Verschiebungen

\begin{equation*}
\vec{u} = \overrightarrow{PQ} = \begin{pmatrix} 0.6 \\ 0.2 \\ 0 \end{pmatrix}
\quad\text{ und }\quad
\vec{v} = \overrightarrow{QA} = \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}.
\end{equation*}

Ihre Beträge sind

\begin{align*}
|\vec{u}| &= \sqrt{0.6^2 + 0.2^2 + 0^2} = \sqrt{0.4} \approx 0.63,\\
|\vec{v}| &= \sqrt{(-0.2)^2 + 0.4^2 + 0.4^2} = \sqrt{0.36} = 0.6.
\end{align*}

Die negative Komponente von $\vec{v}$ stört nicht, denn beim Quadrieren fällt das
Minuszeichen weg. Eine Länge ist nie negativ.

*Was passiert mit der Länge, wenn wir einen Vektor vervielfachen?* Nach einem
Viertel des direkten Wegs hat der Greifer die Strecke

\begin{equation*}
\left|\frac{1}{4} \cdot \overrightarrow{PA}\right|
= \sqrt{0.1^2 + 0.15^2 + 0.1^2} = \sqrt{0.0425} \approx 0.21
\end{equation*}

zurückgelegt, und das ist wie erwartet ein Viertel von ${0.82}$. Auf dem Rückweg von
$A$ nach $P$ ist der Faktor ${-1}$. Die Richtung kehrt sich um, die Länge bleibt
gleich.

```{admonition} Rechenregeln für den Betrag
:class: note
Für alle Vektoren $\vec{u}$ und $\vec{v}$ und alle reellen Zahlen $s$ gilt

\begin{align*}
|s \cdot \vec{v}| &= |s| \cdot |\vec{v}|,\\
|\vec{u} + \vec{v}| &\leq |\vec{u}| + |\vec{v}|.
\end{align*}

Nur der Nullvektor hat den Betrag null.
```

Die zweite Regel sagt, dass ein Umweg niemals kürzer ist als der direkte Weg. Über
die Prüfstation fährt der Greifer ungefähr $0.63 + 0.6 = 1.23$ Meter, direkt sind
es nur ${0.82}$ Meter. Gleich lang sind beide Wege nur, wenn $\vec{u}$ und $\vec{v}$
in dieselbe Richtung zeigen oder einer von ihnen der Nullvektor ist.

```{admonition} Stolperfalle: Beträge einfach addieren
:class: danger
Aus $\overrightarrow{PA} = \vec{u} + \vec{v}$ folgt nicht, dass wir auch die Längen
addieren dürfen. Wir addieren zuerst die Vektoren und berechnen danach den Betrag
der Summe.
```

```{dropdown} Video "Betrag / euklidische Norm" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/zFKvZpzzO7M"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie fahren wir eine vorgegebene Strecke in eine Richtung?

Kurz vor der Ablage soll der Greifer langsamer werden. Er startet bei $Q$ und fährt
zunächst genau $0.45~\text{m}$ in Richtung $A$. *Um welchen Vektor müssen wir ihn
verschieben?* Die Richtung kennen wir, es ist die Richtung von $\vec{v}$. Nur die
Länge passt nicht, denn $\vec{v}$ ist $0.6~\text{m}$ lang.

Einfach wäre es, wenn wir einen Vektor mit derselben Richtung und der Länge ${1}$
hätten. Den könnten wir mit ${0.45}$ multiplizieren und wären fertig. Einen solchen
Vektor erhalten wir, indem wir $\vec{v}$ durch seine eigene Länge teilen, also mit
$\frac{1}{0.6}$ multiplizieren:

\begin{equation*}
\frac{1}{0.6} \cdot \vec{v}
= \frac{1}{0.6} \cdot \begin{pmatrix} -0.2 \\ 0.4 \\ 0.4 \end{pmatrix}
= \begin{pmatrix} -\frac{1}{3} \\[1ex] \frac{2}{3} \\[1ex] \frac{2}{3} \end{pmatrix}.
\end{equation*}

Der Faktor ist positiv, also bleibt die Richtung erhalten. Die Probe zeigt, dass
auch die Länge stimmt:

\begin{equation*}
\sqrt{\left(-\frac{1}{3}\right)^2 + \left(\frac{2}{3}\right)^2 + \left(\frac{2}{3}\right)^2}
= \sqrt{\frac{1}{9} + \frac{4}{9} + \frac{4}{9}} = \sqrt{1} = 1.
\end{equation*}

Wir haben also einen Einheitsvektor gefunden, der in Richtung von $\vec{v}$ zeigt.

```{admonition} Was ist ... Normieren?
:class: note
Einen Vektor $\vec{v} \neq \vec{0}$ zu **normieren** bedeutet, ihn durch seinen
Betrag zu teilen. Wir erhalten den Einheitsvektor

\begin{equation*}
\vec{e}_v = \frac{1}{|\vec{v}|} \cdot \vec{v}.
\end{equation*}

Er hat dieselbe Richtung wie $\vec{v}$ und die Länge ${1}$.
```

Den Nullvektor können wir nicht normieren, denn sein Betrag ist null, und durch
null dürfen wir nicht teilen. Das passt zur Anschauung, denn der Nullvektor hat
keine Richtung.

Jetzt bringen wir den Einheitsvektor auf die gewünschte Länge:

\begin{equation*}
0.45 \cdot \vec{e}_v
= 0.45 \cdot \begin{pmatrix} -\frac{1}{3} \\[1ex] \frac{2}{3} \\[1ex] \frac{2}{3} \end{pmatrix}
= \begin{pmatrix} -0.15 \\ 0.3 \\ 0.3 \end{pmatrix}.
\end{equation*}

```{figure} pics/vektor_normieren.svg
:name: fig_vektor_normieren
:width: 80%

Darstellung der Längen von $\vec{v}$, dem Einheitsvektor $\vec{e}_v$ und
$0.45 \cdot \vec{e}_v$, die alle in dieselbe Richtung zeigen.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Weil $\vec{v}$ kürzer als ${1}$ ist, wird der Vektor beim Normieren länger. Zur Probe
berechnen wir den Betrag der neuen Verschiebung:

\begin{equation*}
\sqrt{(-0.15)^2 + 0.3^2 + 0.3^2} = \sqrt{0.2025} = 0.45.
\end{equation*}

Nun fehlt noch der Punkt, an dem der Greifer langsamer wird:

\begin{equation*}
Q + 0.45 \cdot \vec{e}_v
= \begin{pmatrix} 1.4 \\ 0.5 \\ 0 \end{pmatrix} +
\begin{pmatrix} -0.15 \\ 0.3 \\ 0.3 \end{pmatrix}
= \begin{pmatrix} 1.25 \\ 0.8 \\ 0.3 \end{pmatrix}.
\end{equation*}

Das ist der Punkt $(1.25 \mid 0.8 \mid 0.3)$. Nach diesem Muster können wir jede
Strecke in jede Richtung fahren. Der Einheitsvektor gibt die Richtung vor, der
Faktor davor die Länge.

```{dropdown} Video "Vektor normieren (Normalenvektor Einheitsvektor)" von Mathematrick
<iframe width="560" height="315" src="https://www.youtube.com/embed/03fcWnj6f4g"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Wie weit ist es, und was liegt in der Mitte?

Bevor der Roboter losfährt, müssen wir prüfen, ob er die Ablage überhaupt erreicht.
Seine Schulter befindet sich im Ursprung $O = (0 \mid 0 \mid 0)$, und mit
gestrecktem Arm kommt der Greifer $1.6~\text{m}$ weit. *Wie weit ist $A$ von der
Schulter entfernt?* Wir berechnen den Vektor, der von $O$ nach $A$ führt, und davon
den Betrag:

\begin{equation*}
|\overrightarrow{OA}| = \sqrt{1.2^2 + 0.9^2 + 0.4^2} = \sqrt{2.41} \approx 1.55.
\end{equation*}

Der Greifer erreicht die Ablage, aber es bleiben nur etwa $5~\text{cm}$ Reserve. Ohne
Podest wären es $\sqrt{1.2^2 + 0.9^2} = 1.5$ Meter und damit $10~\text{cm}$ Reserve.

```{admonition} Was ist ... der Abstand zweier Punkte?
:class: note
Der **Abstand** $d(P, Q)$ zweier Punkte $P$ und $Q$ ist der Betrag ihres
Verbindungsvektors:

\begin{equation*}
d(P, Q) = |\overrightarrow{PQ}|
= \sqrt{(Q_x - P_x)^2 + (Q_y - P_y)^2 + (Q_z - P_z)^2}.
\end{equation*}

In der Ebene fällt der letzte Summand weg.
```

Die Ablage hat also den Abstand $d(O, A) \approx 1.55$ von der Schulter. Vom
Startpunkt des Greifers ist sie $d(P, A) = |\overrightarrow{PA}| \approx 0.82$
entfernt. Ob wir von $P$ nach $A$ oder von $A$ nach $P$ messen, spielt keine Rolle,
denn $\overrightarrow{PA}$ und $\overrightarrow{AP}$ sind gleich lang.

```{figure} pics/abstand_mittelpunkt.svg
:name: fig_abstand_mittelpunkt
:width: 90%

Darstellung des Abstands der Ablage $A$ von der Schulter $O$ und des Mittelpunkts
$M$ zwischen $P$ und $A$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Auf halbem Weg von $P$ nach $A$ soll ein Sensor überprüfen, ob der Greifer die
Platte noch hält. *Wo müssen wir ihn anbringen?* Wir verschieben $P$ um die Hälfte
von $\overrightarrow{PA}$:

\begin{equation*}
P + \frac{1}{2} \cdot \overrightarrow{PA}
= \begin{pmatrix} 0.8 \\ 0.3 \\ 0 \end{pmatrix} +
\begin{pmatrix} 0.2 \\ 0.3 \\ 0.2 \end{pmatrix}
= \begin{pmatrix} 1 \\ 0.6 \\ 0.2 \end{pmatrix}.
\end{equation*}

Der gesuchte Punkt ist $M = (1 \mid 0.6 \mid 0.2)$. Seine Koordinaten liegen jeweils
genau zwischen denen von $P$ und $A$. Für die $x$-Koordinate ist zum Beispiel ${1}$
der Mittelwert von ${0.8}$ und ${1.2}$. Das ist kein Zufall, denn

\begin{equation*}
P_x + \frac{1}{2} \cdot (A_x - P_x) = \frac{P_x + A_x}{2}.
\end{equation*}

```{admonition} Was ist ... der Mittelpunkt zweier Punkte?
:class: note
Der **Mittelpunkt** $M$ zweier Punkte $P$ und $Q$ liegt auf halbem Weg von $P$ nach
$Q$:

\begin{equation*}
M = P + \frac{1}{2} \cdot \overrightarrow{PQ}.
\end{equation*}

Seine Koordinaten sind die Mittelwerte der Koordinaten von $P$ und $Q$:

\begin{equation*}
M = \left( \frac{P_x + Q_x}{2} \;\middle|\; \frac{P_y + Q_y}{2} \;\middle|\; \frac{P_z + Q_z}{2} \right).
\end{equation*}
```

Zur Probe berechnen wir die Abstände von $M$ zu beiden Punkten:

\begin{align*}
d(P, M) &= \sqrt{(1 - 0.8)^2 + (0.6 - 0.3)^2 + (0.2 - 0)^2} = \sqrt{0.17} \approx 0.41,\\
d(M, A) &= \sqrt{(1.2 - 1)^2 + (0.9 - 0.6)^2 + (0.4 - 0.2)^2} = \sqrt{0.17} \approx 0.41.
\end{align*}

Beide Abstände sind gleich, und zusammen ergeben sie den ganzen Weg von ungefähr
${0.82}$ Metern. Der Sensor befindet sich also wirklich in der Mitte.

```{dropdown} Video "Abstand zweier Punkte" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/eXSMrAB-miM"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

```{dropdown} Video "Vektorrechnung Mittelpunkt berechnen" von Mathematrick
<iframe width="560" height="315" src="https://www.youtube.com/embed/63yukPX43tI"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Der Satz des Pythagoras liefert uns auch im Raum die Länge eines Vektors. Alles
andere in diesem Kapitel bauen wir darauf auf.

| Gesucht | Formel |
| :-- | :-- |
| Betrag | $\lvert\vec{v}\rvert = \sqrt{v_x^2 + v_y^2 + v_z^2}$ |
| Einheitsvektor in Richtung $\vec{v}$ | $\vec{e}_v = \frac{1}{\lvert\vec{v}\rvert} \cdot \vec{v}$ |
| Vektor der Länge $r$ in Richtung $\vec{v}$ | $r \cdot \vec{e}_v$ |
| Abstand | $d(P, Q) = \lvert\overrightarrow{PQ}\rvert$ |
| Mittelpunkt | $M = P + \frac{1}{2} \cdot \overrightarrow{PQ}$ |

Von $P$ aus führen zwei Wege weiter, einer zur Prüfstation und einer direkt zur
Ablage. Wie lang beide sind, wissen wir jetzt. *Aber welchen Winkel schließen sie im
Raum ein?* Im nächsten Kapitel lernen wir ein Produkt von Vektoren kennen, mit dem
wir solche Winkel direkt aus den Komponenten berechnen.
