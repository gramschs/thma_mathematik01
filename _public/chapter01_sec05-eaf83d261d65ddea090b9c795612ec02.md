---
authors:
  - name: Simone Gramsch
---

# 1.5 Wurzel- und Betragsgleichungen

Im vorherigen Kapitel haben wir quadratische Gleichungen gelöst und zu jedem
Ergebnis die Probe gemacht. Bisher hat sie unsere Lösungen immer bestätigt. In
diesem Kapitel steht $x$ unter einer Wurzel oder in einem Betrag, und wir
finden Werte, die bei der Probe durchfallen. Im Maschinenbau kommen Wurzeln
etwa in Formeln für Eigenfrequenzen vor, Beträge bei Abweichungen von einem
Sollmaß.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können **Wurzelgleichungen** lösen und **Scheinlösungen** mit einer
  Probe erkennen.
* [ ] Sie können den **Betrag** $|x - a|$ als Abstand auf der Zahlengeraden
  deuten.
* [ ] Sie können **Betragsgleichungen** mit einer **Fallunterscheidung** lösen.
```

## Warum liefert Quadrieren zu viele Lösungen?

Wir suchen alle reellen Zahlen $x$, die die Gleichung $\sqrt{2x+3} = x$
erfüllen. Die Wurzel stört uns, also quadrieren wir beide Seiten. Übrig bleibt
eine quadratische Gleichung, die wir mit der abc-Formel lösen können:

\begin{align*}
& \sqrt{2x+3} = x && \mid \text{quadrieren, keine Äquivalenzumformung}\\
\Rightarrow\quad & 2x + 3 = x^2 && \mid -2x - 3\\
\Rightarrow\quad & 0 = x^2 - 2x - 3 && \mid \text{abc-Formel}\\
\Rightarrow\quad & x = \frac{2 \pm \sqrt{4 + 12}}{2} = \frac{2 \pm 4}{2} && \mid \text{ausrechnen}\\
\Rightarrow\quad & x = 3 \;\text{ oder }\; x = -1.
\end{align*}

Wir setzen beide Werte in die ursprüngliche Gleichung ein:

\begin{align*}
x = 3:\quad & \sqrt{2 \cdot 3 + 3} = \sqrt{9} = 3 && \text{stimmt},\\
x = -1:\quad & \sqrt{2 \cdot (-1) + 3} = \sqrt{1} = 1 \neq -1 && \text{stimmt nicht}.
\end{align*}

Nur $x = 3$ ist eine Lösung. *Woher kommt dann die ${-1}$?* Verrechnet haben wir
uns nicht. Der Grund liegt im ersten Schritt. Quadrieren wir die andere
Gleichung $\sqrt{2x+3} = -x$, entsteht ebenfalls $2x + 3 = x^2$, denn
$(-x)^2 = x^2$. Nach dem Quadrieren sehen wir also nicht mehr, welche der
beiden Gleichungen am Anfang stand. Die quadratische Gleichung sammelt die
Lösungen von beiden ein, und ${-1}$ gehört zur anderen: Es gilt
$\sqrt{1} = 1 = -(-1)$.

Die Pfeile in unserer Kette sind trotzdem richtig. Wenn $x$ die erste
Gleichung erfüllt, dann ist $x = 3$ oder $x = -1$. Es geht also keine Lösung
verloren. Aber der Schluss gilt nur von oben nach unten. Die beiden Werte sind
zunächst nur Kandidaten, und erst die Probe entscheidet, welche davon Lösungen
sind.

```{admonition} Was ist ... eine Scheinlösung?
:class: note
Eine **Wurzelgleichung** ist eine Gleichung, in der die Variable unter einer
Wurzel vorkommt. Durch Quadrieren können Werte hinzukommen, die zwar die
quadrierte Gleichung erfüllen, aber nicht die ursprüngliche. Ein solcher Wert
heißt **Scheinlösung**.
```

In unserem Beispiel ist ${-1}$ eine Scheinlösung, und die Wurzelgleichung
$\sqrt{2x+3} = x$ hat genau eine Lösung, nämlich $x = 3$.

Hier stand die Wurzel schon allein auf einer Seite. In der Gleichung
$\sqrt{x+1} + 1 = x$ ist das anders. Deshalb bringen wir zuerst die $1$ auf die
rechte Seite und quadrieren erst danach:

\begin{align*}
& \sqrt{x+1} + 1 = x && \mid -1\\
\Rightarrow\quad & \sqrt{x+1} = x - 1 && \mid \text{quadrieren, keine Äquivalenzumformung}\\
\Rightarrow\quad & x + 1 = x^2 - 2x + 1 && \mid -x - 1\\
\Rightarrow\quad & 0 = x^2 - 3x && \mid x \text{ ausklammern}\\
\Rightarrow\quad & 0 = x \cdot (x - 3) && \mid \text{Satz vom Nullprodukt}\\
\Rightarrow\quad & x = 0 \;\text{ oder }\; x = 3.
\end{align*}

Die Probe sortiert wieder einen Kandidaten aus:

\begin{align*}
x = 0:\quad & \sqrt{0 + 1} + 1 = 1 + 1 = 2 \neq 0 && \text{stimmt nicht},\\
x = 3:\quad & \sqrt{3 + 1} + 1 = 2 + 1 = 3 && \text{stimmt}.
\end{align*}

Auch diese Gleichung hat nur die Lösung $x = 3$, und $0$ ist eine
Scheinlösung. Beide Rechnungen folgen demselben Muster.

```{admonition} Wurzelgleichungen lösen
:class: note
So lösen wir Gleichungen mit Quadratwurzeln.

1. Wir **isolieren** die Wurzel, bringen sie also allein auf eine Seite.
2. Wir quadrieren beide Seiten. Steht danach noch eine Wurzel in der Gleichung,
   wiederholen wir die Schritte 1 und 2.
3. Wir lösen die Gleichung ohne Wurzel.
4. Wir machen mit jedem Kandidaten die Probe in der ursprünglichen Gleichung.
   Sie gehört hier zum Lösungsweg und ist keine freiwillige Kontrolle.
```

```{admonition} Stolperfalle: Summanden einzeln quadrieren
:class: danger
Wer $\sqrt{x+1} + 1 = x$ sofort quadriert, schreibt schnell
$(x + 1) + 1 = x^2$. Das ist falsch, denn links steht das Quadrat einer Summe.
Richtig ist

\begin{equation*}
\left(\sqrt{x+1} + 1\right)^2 = (x + 1) + 2 \cdot \sqrt{x+1} + 1.
\end{equation*}

Im gemischten Term steht die Wurzel immer noch. Das Quadrieren hat also nichts
gebracht. Deshalb isolieren wir die Wurzel zuerst.
```

## Wie weit ist $x$ von $1$ entfernt?

Wir stellen eine ganz andere Frage. *Welche Zahlen haben auf der
Zahlengeraden von der ${1}$ den Abstand ${2}$?* Wir gehen von der ${1}$ aus zwei
Schritte nach rechts und landen bei ${3}$. Genauso dürfen wir zwei Schritte nach
links gehen und landen bei ${-1}$. Das sind genau die beiden Zahlen, die uns im
ersten Abschnitt als Kandidaten begegnet sind. Diesmal sind beide richtig.

```{figure} pics/betrag_abstand_zahlengerade.svg
:name: fig_betrag_abstand_zahlengerade
:width: 100%

Darstellung der beiden Zahlen, die von $1$ den Abstand $2$ haben, auf der
Zahlengeraden.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Den Abstand können wir auch berechnen, indem wir die Differenz $x - 1$ bilden.
Für $x = 3$ erhalten wir $3 - 1 = 2$. Für $x = -1$ erhalten wir
$-1 - 1 = -2$. Das Minuszeichen sagt uns nur, dass ${-1}$ links von der ${1}$
liegt. Ein Abstand ist aber nie negativ, also müssen wir bei einer negativen
Differenz das Vorzeichen umdrehen. Genau das leistet der Betrag.

```{admonition} Was ist ... der Betrag?
:class: note
Der **Betrag** einer reellen Zahl $x$ ist

\begin{equation*}
|x| = \begin{cases}
x & \text{für } x \geq 0,\\
-x & \text{für } x < 0.
\end{cases}
\end{equation*}

Er gibt den Abstand der Zahl $x$ von der $0$ an. Entsprechend ist $|x - a|$ der
Abstand der Zahlen $x$ und $a$ auf der Zahlengeraden.
```

Das Minuszeichen in der zweiten Zeile macht den Betrag nicht negativ. Für
$x = -2$ gilt

\begin{equation*}
|-2| = -(-2) = 2.
\end{equation*}

Unsere Frage nach den Zahlen mit dem Abstand $2$ von der $1$ lautet jetzt kurz

\begin{equation*}
|x - 1| = 2.
\end{equation*}

Die Probe bestätigt beide Lösungen:

\begin{align*}
x = 3:\quad & |3 - 1| = |2| = 2,\\
x = -1:\quad & |-1 - 1| = |-2| = 2.
\end{align*}

Mit der Deutung als Abstand sehen wir auch ohne Rechnung, wie viele Lösungen
eine solche Gleichung hat. Die Gleichung $|x - 1| = 0$ hat nur die Lösung
$x = 1$, denn nur die $1$ selbst hat von der $1$ den Abstand $0$. Die Gleichung
$|x - 1| = -2$ hat keine Lösung, denn ein Abstand ist nie negativ.

```{admonition} Stolperfalle: Abstand wovon?
:class: danger
$|x + 3|$ ist der Abstand zu ${-3}$, nicht zu ${3}$. Das sehen wir, wenn wir die
Summe als Differenz schreiben: $|x + 3| = |x - (-3)|$. Die Gleichung
$|x + 3| = 2$ hat deshalb die Lösungen ${-1}$ und ${-5}$. Beide sind von ${-3}$ zwei
Schritte entfernt.
```

Der Betrag hängt eng mit der Wurzel zusammen. Für $x = -2$ ist
$\sqrt{(-2)^2} = \sqrt{4} = 2$. Wir erhalten also nicht ${-2}$ zurück, sondern
$|-2|$.

```{admonition} Wurzel aus einem Quadrat
:class: note
Für alle reellen Zahlen $x$ gilt

\begin{equation*}
\sqrt{x^2} = |x|.
\end{equation*}
```

Damit können wir $|x - 1| = 2$ noch einmal anders lesen. Aus der Gleichung
$(x-1)^2 = 4$ wird durch Wurzelziehen $\sqrt{(x-1)^2} = \sqrt{4}$, also
$|x - 1| = 2$. Multiplizieren wir $(x-1)^2 = 4$ dagegen aus und subtrahieren
${4}$, entsteht $x^2 - 2x - 3 = 0$. Das ist dieselbe quadratische Gleichung wie
im ersten Abschnitt. Deshalb sind uns hier dieselben Zahlen ${3}$ und ${-1}$
begegnet.

## Was tun, wenn $x$ auch außerhalb des Betrags steht?

In der Gleichung $|x + 3| = 2x$ steht links der Abstand von $x$ zu ${-3}$.
*Können wir die Lösungen wieder an der Zahlengeraden ablesen?* Leider nicht,
denn wir wissen nicht, wie viele Schritte wir gehen müssen. Der geforderte
Abstand $2x$ hängt selbst von $x$ ab.

Wir müssen den Betrag also loswerden. Seine Definition hat zwei Zeilen, und
welche davon gilt, hängt vom Vorzeichen des Terms $x + 3$ ab. Dieser Term
wechselt sein Vorzeichen bei $x = -3$. Wir behandeln deshalb die Zahlen ab
${-3}$ und die Zahlen unterhalb von ${-3}$ getrennt.

Im ersten Fall ist $x \geq -3$. Dann ist $x + 3 \geq 0$, und wir dürfen die
Betragsstriche einfach weglassen:

\begin{align*}
& |x + 3| = 2x && \mid \text{Betrag auflösen, } x + 3 \geq 0\\
\Rightarrow\quad & x + 3 = 2x && \mid -x\\
\Rightarrow\quad & 3 = x.
\end{align*}

Der Wert $3$ erfüllt die Bedingung $x \geq -3$ und ist damit ein Kandidat.

Im zweiten Fall ist $x < -3$. Dann ist $x + 3 < 0$, und der Betrag dreht das
Vorzeichen des ganzen Terms um:

\begin{align*}
& |x + 3| = 2x && \mid \text{Betrag auflösen, } x + 3 < 0\\
\Rightarrow\quad & -(x + 3) = 2x && \mid \text{Klammer auflösen}\\
\Rightarrow\quad & -x - 3 = 2x && \mid +x\\
\Rightarrow\quad & -3 = 3x && \mid :3\\
\Rightarrow\quad & -1 = x.
\end{align*}

Dieser Wert passt nicht zum Fall, denn ${-1}$ ist nicht kleiner als ${-3}$. Der
zweite Fall liefert also keine Lösung. Die Probe bestätigt beides:

\begin{align*}
x = 3:\quad & |3 + 3| = 6 \;\text{ und }\; 2 \cdot 3 = 6 && \text{stimmt},\\
x = -1:\quad & |-1 + 3| = 2 \;\text{ aber }\; 2 \cdot (-1) = -2 && \text{stimmt nicht}.
\end{align*}

Die einzige Lösung ist $x = 3$. Das Vorgehen funktioniert immer, wenn ein
Betrag in einer Gleichung stört.

```{admonition} Betragsgleichungen mit Fallunterscheidung lösen
:class: note
Eine **Betragsgleichung** ist eine Gleichung, in der die Variable in einem
Betrag vorkommt. Wir lösen sie mit einer **Fallunterscheidung**.

1. Wir bestimmen, für welche $x$ der Term im Betrag nichtnegativ ist und für
   welche er negativ ist. Das sind die beiden Fälle.
2. Im ersten Fall lassen wir die Betragsstriche weg. Im zweiten Fall ersetzen
   wir sie durch eine Klammer mit einem Minuszeichen davor.
3. Wir lösen beide Gleichungen und prüfen, ob der gefundene Wert zur Bedingung
   seines Falls passt.
4. Wir machen die Probe in der ursprünglichen Gleichung.
```

```{admonition} Stolperfalle: Fallbedingung vergessen
:class: danger
Wer die Bedingungen $x \geq -3$ und $x < -3$ nicht aufschreibt, gibt für
$|x + 3| = 2x$ leicht die beiden Lösungen ${3}$ und ${-1}$ an. Der Wert ${-1}$ ist
aber nur eine Scheinlösung. Wir notieren deshalb zu jedem Fall zuerst die
Bedingung und vergleichen am Ende den gefundenen Wert mit ihr.
```

Wir wenden die vier Schritte auf die Gleichung $|x - 1| = 2$ an, deren Lösungen
wir schon kennen.

**Schritt 1: Fälle bestimmen.** Der Term $x - 1$ ist nichtnegativ für
$x \geq 1$ und negativ für $x < 1$.

**Schritt 2: Betrag auflösen.** Im ersten Fall ($x \geq 1$) wird aus der
Gleichung $x - 1 = 2$, im zweiten Fall ($x < 1$) wird aus ihr $-(x - 1) = 2$.

**Schritt 3: Gleichungen lösen und Fallbedingung prüfen.** Im ersten Fall
rechnen wir

\begin{align*}
& x - 1 = 2 && \mid +1\\
\Rightarrow\quad & x = 3.
\end{align*}

Der Wert passt zum Fall, denn $3 \geq 1$. Im zweiten Fall rechnen wir

\begin{align*}
& -(x - 1) = 2 && \mid \cdot (-1)\\
\Rightarrow\quad & x - 1 = -2 && \mid +1\\
\Rightarrow\quad & x = -1.
\end{align*}

Auch dieser Wert passt zum Fall, denn $-1 < 1$.

**Schritt 4: Probe machen.** Wir setzen beide Werte in die ursprüngliche
Gleichung ein:

\begin{align*}
x = 3:\quad & |3 - 1| = |2| = 2 && \text{stimmt},\\
x = -1:\quad & |-1 - 1| = |-2| = 2 && \text{stimmt}.
\end{align*}

Diesmal liefern beide Fälle eine Lösung. Es sind dieselben Lösungen, die wir an
der Zahlengeraden abgelesen haben.

## Zusammenfassung und Ausblick

Durch das ganze Kapitel haben uns die Zahlen ${3}$ und ${-1}$ begleitet. Quadrieren
wir die drei Gleichungen aus der Tabelle, erhalten wir jedes Mal nach dem
Umformen $x^2 - 2x - 3 = 0$. Trotzdem haben sie nicht dieselben Lösungen.

| Gleichung | Lösungen | Scheinlösung |
| :--- | :--- | :--- |
| $\sqrt{2x+3} = x$ | ${3}$ | ${-1}$ |
| $\lvert x - 1 \rvert = 2$ | ${3}$ und ${-1}$ | keine |
| $\lvert x + 3 \rvert = 2x$ | ${3}$ | ${-1}$ |

Bei Wurzelgleichungen entscheidet die Probe, welche Kandidaten Lösungen sind.
Bei Betragsgleichungen hilft die Deutung als Abstand, und wenn $x$ auch
außerhalb des Betrags steht, führt die Fallunterscheidung zum Ziel.

*Und was ändert sich, wenn der Abstand von der $1$ nicht genau $2$, sondern
höchstens $2$ sein soll?* Dann suchen wir nicht mehr einzelne Zahlen, sondern
ganze Bereiche der Zahlengeraden. Darum geht es im nächsten Kapitel über
Ungleichungen.
