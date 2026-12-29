---
authors:
  - name: Simone Gramsch
---

# 2.4 Vektoren

Im letzten Kapitel haben wir mit Koordinaten beschrieben, wo sich der Greifer
des Roboters befindet. Offen geblieben ist, wie wir angeben, wie er sich von
einer Stelle zur nächsten bewegen muss. Dafür brauchen wir ein neues Objekt, den
Vektor. Im Maschinenbau beschreiben Vektoren nicht nur Bewegungen, sondern zum
Beispiel auch Kräfte und Geschwindigkeiten.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können einen **Vektor** als Verschiebung deuten und als Pfeil
  zeichnen.
* [ ] Sie können **Punkte** und **Vektoren** unterscheiden und den
  **Verbindungsvektor** zweier Punkte angeben.
* [ ] Sie können Vektoren zeichnerisch addieren, subtrahieren und vervielfachen.
```

## Wie beschreiben wir eine Verschiebung?

Wir schauen wieder von oben auf den Arbeitstisch. Die Schulter des Roboters steht
im Ursprung, und alle Koordinaten geben wir in Metern an. Der Greifer befindet
sich im Punkt $P = (0.8 \mid 0.3)$ und hält eine dreieckige Platte. Er soll sie
zu einer Prüfstation im Punkt $Q = (1.4 \mid 0.5)$ bringen. Dabei bewegt er sich
geradlinig und dreht die Platte nicht. *Wie bewegen sich die drei Ecken der
Platte?*

```{figure} pics/platte_verschieben.svg
:name: fig_platte_verschieben
:width: 90%

Darstellung der Platte vor (gestrichelt) und nach der Verschiebung von $P$ nach
$Q$.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Ein Kästchen in der Abbildung entspricht $0.1~\text{m}$. Der Greifer bewegt sich
von $P$ aus 6 Kästchen nach rechts und 2 Kästchen nach oben. Zählen wir bei den
Ecken nach, erhalten wir jedes Mal dasselbe. Alle vier Pfeile sind gleich lang,
parallel und zeigen in dieselbe Richtung. Sie beginnen nur an verschiedenen
Stellen.

Um die Bewegung der Platte zu beschreiben, müssen wir also nicht jeden Pfeil
einzeln angeben. Es reicht zu wissen, wie weit und in welche Richtung es geht.

```{admonition} Was ist ... ein Vektor?
:class: note
Ein **Vektor** beschreibt eine Verschiebung. Er ist durch seine Länge und seine
Richtung festgelegt. Wir zeichnen ihn als Pfeil und schreiben $\vec{u}$ (gelesen:
Vektor u).

Pfeile mit derselben Länge und derselben Richtung stellen denselben Vektor dar,
egal wo sie beginnen.
```

Die vier Pfeile in der Abbildung stellen also nur einen einzigen Vektor dar. Wir
nennen ihn $\vec{u}$. Er bedeutet „6 Kästchen nach rechts und 2 Kästchen nach
oben“, und das gilt für den Greifer genauso wie für jede Ecke der Platte.

Damit haben wir zwei verschiedene Arten von Objekten. Ein Punkt sagt, wo der
Greifer ist. Ein Vektor sagt, wie er sich bewegt. Beide arbeiten zusammen, denn
wenn wir den Punkt $P$ um den Vektor $\vec{u}$ verschieben, landen wir beim Punkt
$Q$. Dafür schreiben wir

\begin{equation*}
P + \vec{u} = Q.
\end{equation*}

Das Pluszeichen bedeutet hier „verschieben um“. Links stehen ein Punkt und ein
Vektor, rechts steht wieder ein Punkt. *Und wenn wir nur die beiden Punkte
kennen?* Dann gibt es genau eine Verschiebung, die von $P$ nach $Q$ führt.

```{admonition} Was ist ... ein Verbindungsvektor?
:class: note
Der **Verbindungsvektor** $\overrightarrow{PQ}$ ist der Vektor, der den Punkt $P$
in den Punkt $Q$ verschiebt. Es gilt

\begin{equation*}
P + \overrightarrow{PQ} = Q.
\end{equation*}

Dafür schreiben wir auch $\overrightarrow{PQ} = Q - P$, also Ziel minus Start.
```

In unserem Beispiel ist $\overrightarrow{PQ} = \vec{u}$. Zur Probe verschieben wir
$P$. In Richtung der $x$-Achse sind es 6 Kästchen, also kommen wir von ${0.8}$ zu
$0.8 + 0.6 = 1.4$. In Richtung der $y$-Achse sind es 2 Kästchen, also kommen wir
von ${0.3}$ zu $0.3 + 0.2 = 0.5$. Das sind genau die Koordinaten von $Q$.

Auch der Ursprung darf der Startpunkt sein. Der Verbindungsvektor
$\overrightarrow{OP}$ vom Ursprung zum Punkt $P$ heißt auch **Ortsvektor** von
$P$. Wir arbeiten in diesem Skript aber direkt mit den Punkten.

```{admonition} Stolperfalle: Punkt und Vektor verwechseln
:class: danger
Ein Punkt hat einen festen Platz, ein Vektor nicht. Den Pfeil für $\vec{u}$ dürfen
wir überall auf dem Tisch zeichnen, den Punkt $P$ nur an einer Stelle. Deshalb
können wir einen Punkt um einen Vektor verschieben, aber wir addieren niemals
zwei Punkte. Der Ausdruck $P + Q$ hat für uns keine Bedeutung.
```

## Was ergeben zwei Verschiebungen hintereinander?

An der Prüfstation ist alles in Ordnung. Der Greifer bringt die Platte jetzt von
$Q$ zur Ablage im Punkt $A = (1.2 \mid 0.9)$. Dafür bewegt er sich 2 Kästchen nach
links und 4 Kästchen nach oben. Diesen Vektor nennen wir $\vec{v}$. *Wie hätte der
Greifer die Platte ohne Prüfung direkt von $P$ nach $A$ gebracht?*

```{figure} pics/verschiebungen_addieren.svg
:name: fig_verschiebungen_addieren
:width: 75%

Darstellung der Wege von $P$ nach $A$ über $Q$ (durchgezogen), über $R$
(gestrichelt) und auf direktem Weg.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Zuerst geht es 6 Kästchen nach rechts und dann 2 nach links, zusammen also 4 nach
rechts. Nach oben sind es erst 2 und dann 4, zusammen also 6 Kästchen. Zwei
Verschiebungen hintereinander ergeben wieder eine Verschiebung. In der Abbildung
ist sie der Pfeil vom Anfang des ersten zur Spitze des zweiten Pfeils.

```{admonition} Was ist ... die Summe zweier Vektoren?
:class: note
Die **Summe** $\vec{u} + \vec{v}$ ist die Verschiebung, die entsteht, wenn wir
zuerst um $\vec{u}$ und danach um $\vec{v}$ verschieben. Wir zeichnen sie so:

1. Wir zeichnen einen Pfeil für $\vec{u}$.
2. Wir zeichnen den Pfeil für $\vec{v}$ so, dass er an der Spitze von $\vec{u}$
   beginnt.
3. Der Pfeil vom Anfang von $\vec{u}$ bis zur Spitze von $\vec{v}$ stellt
   $\vec{u} + \vec{v}$ dar.
```

Für den Greifer bedeutet das

\begin{equation*}
(P + \vec{u}) + \vec{v} = P + (\vec{u} + \vec{v}) = A.
\end{equation*}

Auf der linken Seite macht er an der Prüfstation Halt, denn $P + \vec{u}$ ist der
Punkt $Q$. In der Mitte fährt er direkt zur Ablage. Die Probe mit den Koordinaten
bestätigt das Ziel, denn 4 Kästchen nach rechts und 6 nach oben führen von $P$ zu

\begin{equation*}
(0.8 + 0.4 \mid 0.3 + 0.6) = (1.2 \mid 0.9).
\end{equation*}

Der direkte Weg ist kürzer als der Umweg über die Prüfstation. Die Längen der
Pfeile dürfen wir also nicht einfach addieren. Das klappt nur, wenn beide Pfeile
in dieselbe Richtung zeigen.

*Was passiert, wenn der Greifer die beiden Verschiebungen vertauscht?* Dann bewegt
er sich von $P$ aus zuerst 2 Kästchen nach links und 4 nach oben. Er kommt zum
Punkt $R = (0.6 \mid 0.7)$, an dem keine Prüfstation steht. Danach bewegt er sich
6 Kästchen nach rechts und 2 nach oben, und wieder ist er bei $A$. Die beiden Wege
bilden zusammen ein Parallelogramm, und die Summe ist seine Diagonale.

```{admonition} Rechengesetze der Vektoraddition
:class: note
Für alle Vektoren $\vec{u}$, $\vec{v}$ und $\vec{w}$ gilt

\begin{align*}
\vec{u} + \vec{v} &= \vec{v} + \vec{u},\\
(\vec{u} + \vec{v}) + \vec{w} &= \vec{u} + (\vec{v} + \vec{w}).
\end{align*}
```

Das Ziel hängt also nicht von der Reihenfolge ab, der Weg dorthin schon. Bringt
der Greifer die Platte über $R$ zur Ablage, kommt sie dort ungeprüft an.

## Wie kommen wir weiter, und wie kommen wir zurück?

Manchmal soll der Roboter dieselbe Bewegung mehrmals ausführen. Er legt eine
Platte bei $P$ ab und die nächsten Platten so, dass jede gegenüber der vorherigen
um $\vec{v}$ verschoben ist. Die zweite Platte liegt bei $P + \vec{v}$, die dritte
bei $P + \vec{v} + \vec{v}$ und die vierte bei $P + \vec{v} + \vec{v} + \vec{v}$.
Das kürzen wir wie bei Zahlen ab und schreiben $2 \cdot \vec{v}$ und
$3 \cdot \vec{v}$.

```{figure} pics/vielfache_vektor.svg
:name: fig_vielfache_vektor
:width: 90%

Darstellung von vier Platten in einer Reihe (links) und von Vielfachen des
Vektors $\vec{u}$ (rechts).
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Vektor $3 \cdot \vec{v}$ zeigt in dieselbe Richtung wie $\vec{v}$ und ist
dreimal so lang. Er führt 6 Kästchen nach links und 12 Kästchen nach oben. Die
vierte Platte liegt damit bei

\begin{equation*}
(0.8 - 0.6 \mid 0.3 + 1.2) = (0.2 \mid 1.5).
\end{equation*}

Der Faktor muss keine ganze Zahl sein. Soll der Greifer auf halbem Weg von $P$
nach $Q$ anhalten, verschieben wir ihn um $\frac{1}{2} \cdot \vec{u}$, also um
3 Kästchen nach rechts und 1 Kästchen nach oben. *Und was bedeutet ein negativer
Faktor?* Nach der Prüfung bei $Q$ soll der Greifer zurück zu $P$ fahren. Dafür
braucht er eine Verschiebung, die genauso lang ist wie $\vec{u}$, aber in die
entgegengesetzte Richtung zeigt. Das ist der Vektor $(-1) \cdot \vec{u}$, kurz
$-\vec{u}$.

```{admonition} Was ist ... das Vielfache eines Vektors?
:class: note
Für eine reelle Zahl $s$ ist das **Vielfache** $s \cdot \vec{u}$ der Vektor, der
$|s|$-mal so lang ist wie $\vec{u}$. Die Zahl $s$ heißt **Skalar**.

* Für $s > 0$ zeigt $s \cdot \vec{u}$ in dieselbe Richtung wie $\vec{u}$.
* Für $s < 0$ zeigt $s \cdot \vec{u}$ in die entgegengesetzte Richtung.
* Für $s = 0$ erhalten wir den **Nullvektor** $\vec{0}$. Er hat die Länge null und
  verschiebt nichts.

Der Vektor $-\vec{u} = (-1) \cdot \vec{u}$ heißt **Gegenvektor** von $\vec{u}$.
```

Der Gegenvektor $-\vec{u}$ führt 6 Kästchen nach links und 2 nach unten. Von $Q$
aus kommen wir damit zu $(1.4 - 0.6 \mid 0.5 - 0.2) = (0.8 \mid 0.3)$, also zurück
zu $P$. Der Gegenvektor von $\overrightarrow{PQ}$ ist demnach
$\overrightarrow{QP}$. Hin und zurück heben sich auf, es gilt
$\vec{u} + (-\vec{u}) = \vec{0}$.

Mit dem Gegenvektor können wir Vektoren auch voneinander abziehen. Der Greifer
befindet sich wieder bei $Q$ und soll zum Punkt $R$. Den Verbindungsvektor
$\overrightarrow{QR}$ kennen wir noch nicht. Wir wissen aber, wie wir von $P$ aus
zu beiden Punkten kommen, nämlich mit $\vec{u}$ zu $Q$ und mit $\vec{v}$ zu $R$.
Also gehen wir in Gedanken zuerst zurück zu $P$ und von dort weiter zu $R$.

```{figure} pics/differenz_vektoren.svg
:name: fig_differenz_vektoren
:width: 75%

Darstellung des Wegs von $Q$ nach $R$ über den Punkt $P$ und auf direktem Weg.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Rückweg zu $P$ ist $-\vec{u}$, danach folgt $\vec{v}$. Zusammen ergibt das
$-\vec{u} + \vec{v}$. Weil die Reihenfolge beim Addieren keine Rolle spielt,
dürfen wir dafür auch $\vec{v} + (-\vec{u})$ schreiben.

```{admonition} Was ist ... die Differenz zweier Vektoren?
:class: note
Die **Differenz** $\vec{v} - \vec{u}$ ist die Summe aus $\vec{v}$ und dem
Gegenvektor von $\vec{u}$:

\begin{equation*}
\vec{v} - \vec{u} = \vec{v} + (-\vec{u}).
\end{equation*}

Beginnen die Pfeile für $\vec{u}$ und $\vec{v}$ im selben Punkt, dann führt
$\vec{v} - \vec{u}$ von der Spitze von $\vec{u}$ zur Spitze von $\vec{v}$.
```

In unserem Beispiel ist $\overrightarrow{QR} = \vec{v} - \vec{u}$. Der Gegenvektor
$-\vec{u}$ führt 6 Kästchen nach links und 2 nach unten, der Vektor $\vec{v}$
führt 2 nach links und 4 nach oben. Zusammen sind das 8 Kästchen nach links und
2 nach oben. Die Probe geht auf, denn von $Q$ aus erreichen wir

\begin{equation*}
(1.4 - 0.8 \mid 0.5 + 0.2) = (0.6 \mid 0.7),
\end{equation*}

und das ist der Punkt $R$. Auf die Reihenfolge kommt es hier an. Der Vektor
$\vec{u} - \vec{v}$ würde umgekehrt von $R$ nach $Q$ führen.

## Zusammenfassung und Ausblick

Punkte beschreiben, wo etwas ist, und Vektoren beschreiben, wie es sich
verschiebt. Den Vektor, der den Greifer von einem Punkt zum anderen bewegt,
erhalten wir als Ziel minus Start. Die Tabelle zeigt, welche Rechnungen erlaubt
sind und was dabei herauskommt.

| Rechnung | Ergebnis | Beispiel |
| :-- | :-- | :-- |
| Punkt plus Vektor | Punkt | $P + \vec{u} = Q$ |
| Punkt minus Punkt | Vektor | $Q - P = \overrightarrow{PQ}$ |
| Vektor plus oder minus Vektor | Vektor | $\vec{u} + \vec{v}$, $\vec{v} - \vec{u}$ |
| Zahl mal Vektor | Vektor | $3 \cdot \vec{v}$ |

Bisher haben wir Pfeile gezeichnet und Kästchen gezählt. *Aber wie rechnen wir mit
Vektoren, wenn es keine Kästchen gibt oder die Platte zusätzlich angehoben wird?*
Im nächsten Kapitel beschreiben wir Vektoren deshalb durch Zahlen.
