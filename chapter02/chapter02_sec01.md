---
authors:
  - name: Simone Gramsch
---

# 2.1 Winkel und rechtwinklige Dreiecke

Im letzten Kapitel haben wir gefragt, wie wir eine Länge oder einen Winkel
berechnen, den wir nicht messen können. Jetzt beantworten wir diese Frage an
der Drehleiter eines Feuerwehrautos. Wir bestimmen, welchen Weg ihre Spitze
zurücklegt, wie lang sie sein muss und wie steil sie steht. Dieselben
Rechnungen brauchen wir im Maschinenbau überall dort, wo sich etwas um einen
Punkt dreht, etwa bei Kranauslegern oder Roboterarmen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Winkel zwischen **Gradmaß** und **Bogenmaß** umrechnen und
  Bogenlängen berechnen.
* [ ] Sie können den **Satz des Pythagoras** anwenden.
* [ ] Sie können Seiten und Winkel im rechtwinkligen Dreieck mit **Sinus**,
  **Kosinus** und **Tangens** berechnen.
```

## Welchen Weg legt die Leiterspitze zurück?

Eine Drehleiter liegt zunächst waagerecht auf dem Fahrzeug. Im Einsatz wird sie
hydraulisch aufgerichtet, bis sie mit dem Boden einen Winkel von $60^\circ$
bildet. Wir vereinfachen die Situation etwas. Die Leiter ist für uns eine
gerade Strecke, und ihr Drehpunkt liegt direkt am Boden. *Wie weit bewegt sich
dabei die Leiterspitze?*

Die Spitze läuft auf einem Kreisbogen, dessen Radius die Leiterlänge ist. Ein
ganzer Kreis hat $360^\circ$, also sind $60^\circ$ genau ein Sechstel davon.
Ist die Leiter $10~\text{m}$ lang, legt die Spitze ein Sechstel des
Kreisumfangs zurück:

\begin{equation*}
\frac{1}{6} \cdot 2\pi \cdot 10~\text{m} \approx 10.47~\text{m}.
\end{equation*}

Die Leiter lässt sich ausfahren, und mit ihrer Länge wächst auch der Weg der
Spitze. Die Abbildung zeigt ihn für drei verschiedene Längen.

```{figure} pics/drehleiter_kreisboegen.svg
:name: fig_drehleiter_kreisboegen
:width: 80%

Darstellung der Wege, die die Spitze einer 10 m, 20 m und 30 m langen Leiter
beim Aufrichten um 60° zurücklegt.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Winkel ist in allen drei Fällen derselbe. *Gibt es auch bei den Längen
etwas, das gleich bleibt?* Wir teilen jeweils den Weg durch die Leiterlänge:

\begin{equation*}
\frac{10.47~\text{m}}{10~\text{m}} \approx
\frac{20.94~\text{m}}{20~\text{m}} \approx
\frac{31.42~\text{m}}{30~\text{m}} \approx 1.047.
\end{equation*}

Das Verhältnis hängt nicht von der Leiterlänge ab, sondern nur vom Winkel. Wir
können den Winkel also durch diese Zahl beschreiben. Ihr genauer Wert ist
$\frac{1}{6} \cdot 2\pi = \frac{\pi}{3}$.

```{admonition} Was ist ... das Bogenmaß?
:class: note
Im **Gradmaß** hat eine volle Umdrehung $360^\circ$. Das **Bogenmaß** eines
Winkels $\alpha$ ist das Verhältnis aus der **Bogenlänge** $s$ und dem Radius
$r$ des zugehörigen Kreisbogens:

\begin{equation*}
\alpha = \frac{s}{r}, \quad \text{also} \quad s = r \cdot \alpha.
\end{equation*}

Eine volle Umdrehung hat im Bogenmaß den Wert $2\pi$, eine halbe den Wert
$\pi$. Zum Umrechnen multiplizieren wir

* mit $\frac{\pi}{180^\circ}$, um vom Gradmaß ins Bogenmaß zu wechseln,
* mit $\frac{180^\circ}{\pi}$, um vom Bogenmaß ins Gradmaß zu wechseln.

Das Bogenmaß hat keine Einheit. Zur Verdeutlichung schreiben wir manchmal
$\text{rad}$ (Radiant) dahinter.
```

Viele Drehleitern lassen sich bis etwa $75^\circ$ aufrichten. Im Bogenmaß sind
das

\begin{equation*}
75^\circ \cdot \frac{\pi}{180^\circ} = \frac{5\pi}{12} \approx 1.309.
\end{equation*}

Die Spitze einer $30~\text{m}$ langen Leiter legt dabei den Weg
$s = 30~\text{m} \cdot \frac{5\pi}{12} \approx 39.27~\text{m}$ zurück. Zur
Kontrolle vergleichen wir mit einem Viertelkreis. Er hat $90^\circ$ und ist
$30~\text{m} \cdot \frac{\pi}{2} \approx 47.12~\text{m}$ lang. Unser Ergebnis
muss also kleiner sein, und das passt.

*Und welcher Winkel hat das Bogenmaß $1$?* In diesem Fall ist $s = r$, der Weg
der Spitze ist also genauso lang wie die Leiter. Im Gradmaß sind das
$1 \cdot \frac{180^\circ}{\pi} \approx 57.3^\circ$. Einige Winkel kommen so
häufig vor, dass wir sie in beiden Maßen kennen sollten:

| Gradmaß | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $180^\circ$ | $360^\circ$ |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| Bogenmaß | $\frac{1}{6}\pi$ | $\frac{1}{4}\pi$ | $\frac{1}{3}\pi$ | $\frac{1}{2}\pi$ | $\pi$ | $2\pi$ |

```{admonition} Stolperfalle: Gradzahl in der Bogenlänge
:class: danger
Die Formel $s = r \cdot \alpha$ gilt nur, wenn $\alpha$ im Bogenmaß angegeben
ist. Wer für $75^\circ$ einfach $75$ einsetzt, erhält
$30~\text{m} \cdot 75 = 2250~\text{m}$. Die Leiterspitze wäre dann mehr als
zwei Kilometer unterwegs.
```

## Wie lang muss die Leiter sein?

Die übliche Drehleiter der deutschen Feuerwehren trägt die Bezeichnung
DLK 23/12. Die beiden Zahlen bedeuten, dass sie eine Höhe von $23~\text{m}$
erreicht, wenn sie $12~\text{m}$ zur Seite hinausragt. Diese waagerechte
Entfernung heißt Ausladung. Wir messen sie vereinfacht vom Drehpunkt aus.
*Wie lang muss die Leiter dafür mindestens sein?*

Hauswand und Boden stehen senkrecht aufeinander. Zusammen mit der Leiter bilden
sie ein Dreieck mit einem rechten Winkel. Wir bezeichnen die Höhe mit $a$, die
Ausladung mit $b$ und die Leiterlänge mit $c$. Damit liegt die Seite $a$ wie
üblich dem Winkel $\alpha$ gegenüber.

```{figure} pics/drehleiter_dreieck.svg
:name: fig_drehleiter_dreieck
:width: 60%

Darstellung des rechtwinkligen Dreiecks aus Leiter, Hauswand und Boden.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Die Leiter ist auf jeden Fall länger als $23~\text{m}$, denn sie steht schräg.
Sie ist aber kürzer als der Umweg über Boden und Hauswand, also kürzer als
$12~\text{m} + 23~\text{m} = 35~\text{m}$. Den genauen Wert liefert ein Satz,
den wir aus der Schule kennen.

```{admonition} Satz des Pythagoras
:class: note
In einem rechtwinkligen Dreieck heißt die Seite gegenüber dem rechten Winkel
**Hypotenuse**. Sie ist immer die längste Seite. Die beiden anderen Seiten
heißen **Katheten**. Für die Katheten $a$ und $b$ und die Hypotenuse $c$ gilt
der **Satz des Pythagoras**:

\begin{equation*}
a^2 + b^2 = c^2.
\end{equation*}
```

In unserem Dreieck sind die Höhe $a = 23~\text{m}$ und die Ausladung
$b = 12~\text{m}$ die Katheten, die Leiter ist die Hypotenuse. Wir rechnen in
Metern und lassen die Einheit während der Rechnung weg:

\begin{align*}
& c^2 = 23^2 + 12^2 && \mid \text{ausrechnen}\\
\Rightarrow\quad & c^2 = 673 && \mid \text{Wurzel ziehen, nur positiv, weil } c \text{ eine Länge ist}\\
\Rightarrow\quad & c = \sqrt{673} \approx 25.94.
\end{align*}

Die Probe bestätigt das Ergebnis, denn $25.94^2 \approx 672.9$, und das ist bis
auf Rundung $673$. Bei einer Mindestlänge müssen wir aufrunden, denn mit
$25.94~\text{m}$ wäre die Leiter ein kleines Stück zu kurz. Sie muss also
mindestens $25.95~\text{m}$ lang sein. Das liegt wie erwartet zwischen
$23~\text{m}$ und $35~\text{m}$.

Tatsächlich lassen sich solche Leitern auf etwa $30~\text{m}$ ausfahren. *Wie
hoch kommen wir damit bei derselben Ausladung?* Jetzt kennen wir die Hypotenuse
$c = 30~\text{m}$ und die Kathete $b = 12~\text{m}$. Gesucht ist die andere
Kathete:

\begin{align*}
& a^2 + 12^2 = 30^2 && \mid -12^2\\
\Rightarrow\quad & a^2 = 900 - 144 = 756 && \mid \text{Wurzel ziehen, nur positiv, weil } a \text{ eine Länge ist}\\
\Rightarrow\quad & a = \sqrt{756} \approx 27.50.
\end{align*}

Auch hier machen wir die Probe. Es ist $27.50^2 + 12^2 = 900.25$, bis auf
Rundung also $30^2 = 900$. Die voll ausgefahrene Leiter reicht in unserem
vereinfachten Modell $27.50~\text{m}$ hoch.

```{admonition} Stolperfalle: Wurzel aus einer Summe
:class: danger
Die Wurzel aus einer Summe dürfen wir nicht auf die Summanden verteilen. Aus
$c = \sqrt{23^2 + 12^2}$ wird nicht $c = 23 + 12 = 35$. Das wäre der Umweg über
Boden und Hauswand, nicht die Länge der Leiter.
```

## Wie steil steht die Leiter?

Bisher haben wir nur mit Längen gerechnet. Die Besatzung stellt an der
Drehleiter aber auch den Winkel ein. *Wie hoch reicht die Leiter, wenn sie im
Winkel von $70^\circ$ steht?* Das hängt von ihrer Länge ab. Wir zeichnen die
Leiter in einem CAD-Programm für drei Längen und messen dort die Höhe.

```{figure} pics/drehleiter_hoehen.svg
:name: fig_drehleiter_hoehen
:width: 50%

Darstellung der Höhen, die eine 10 m, 20 m und 30 m lange Leiter bei einem
Winkel von 70° erreicht.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Wir teilen jede Höhe durch die zugehörige Leiterlänge:

| Leiterlänge $c$ | $10~\text{m}$ | $20~\text{m}$ | $30~\text{m}$ |
| :-- | :-: | :-: | :-: |
| Höhe $a$ | $9.40~\text{m}$ | $18.79~\text{m}$ | $28.19~\text{m}$ |
| Verhältnis $\frac{a}{c}$ | ${0.94}$ | ${0.94}$ | ${0.94}$ |

Wieder bleibt ein Verhältnis gleich. Das liegt daran, dass die drei Dreiecke in
der Abbildung dieselben Winkel haben. Die größeren Dreiecke sind maßstäbliche
Vergrößerungen des kleinsten, und dabei werden alle Seiten mit demselben Faktor
multipliziert. Das Verhältnis zweier Seiten hängt also nur vom Winkel ab, und
das gilt auch für $\frac{b}{c}$ und $\frac{a}{b}$. Diese drei Verhältnisse
bekommen eigene Namen.

```{admonition} Was sind ... Sinus, Kosinus und Tangens?
:class: note
Wir betrachten in einem rechtwinkligen Dreieck einen der beiden spitzen Winkel
und nennen ihn $\alpha$. Die Kathete, die an $\alpha$ anliegt, heißt
**Ankathete**, die gegenüberliegende heißt **Gegenkathete**. Der **Sinus**, der
**Kosinus** und der **Tangens** von $\alpha$ sind die Verhältnisse

\begin{align*}
\sin(\alpha) &= \frac{\text{Gegenkathete}}{\text{Hypotenuse}},\\[2ex]
\cos(\alpha) &= \frac{\text{Ankathete}}{\text{Hypotenuse}},\\[2ex]
\tan(\alpha) &= \frac{\text{Gegenkathete}}{\text{Ankathete}}.
\end{align*}
```

Der Winkel $\alpha$ liegt bei uns zwischen Boden und Leiter. Die Höhe $a$ ist
also die Gegenkathete, die Ausladung $b$ die Ankathete und die Leiter $c$ die
Hypotenuse. Für $\alpha = 70^\circ$ und $c = 30~\text{m}$ liefert der
Taschenrechner

\begin{align*}
a &= c \cdot \sin(\alpha) = 30~\text{m} \cdot \sin(70^\circ) \approx 28.19~\text{m},\\
b &= c \cdot \cos(\alpha) = 30~\text{m} \cdot \cos(70^\circ) \approx 10.26~\text{m}.
\end{align*}

Die Leiter reicht $28.19~\text{m}$ hoch und ragt $10.26~\text{m}$ zur Seite. Ob
das zusammenpasst, prüfen wir mit dem Satz des Pythagoras:

\begin{equation*}
\sqrt{28.19^2 + 10.26^2} \approx 30.00.
\end{equation*}

Das ist die Leiterlänge.

```{admonition} Stolperfalle: Taschenrechner im falschen Modus
:class: danger
Der Taschenrechner muss wissen, in welchem Maß wir den Winkel eingeben. Für das
Gradmaß stellen wir ihn auf DEG, für das Bogenmaß auf RAD. Im falschen Modus
berechnet er $30 \cdot \sin(70) \approx 23.2$ statt $28.19$. Das klingt für eine
Drehleiter durchaus plausibel, und gerade deshalb fällt der Fehler kaum auf.
Ein schneller Test hilft: Im Modus DEG muss $\sin(90)$ den Wert $1$ ergeben.
```

Es fehlt noch der umgekehrte Weg. *In welchem Winkel steht die Leiter, wenn sie
bei $12~\text{m}$ Ausladung genau $23~\text{m}$ hoch reicht?* Wir kennen
Gegenkathete und Ankathete, also hilft uns der Tangens:

\begin{equation*}
\tan(\alpha) = \frac{23~\text{m}}{12~\text{m}} \approx 1.917.
\end{equation*}

Gesucht ist der spitze Winkel, dessen Tangens diesen Wert hat. Auf dem
Taschenrechner gibt es dafür eine eigene Taste.

```{admonition} Winkel aus Seitenverhältnissen
:class: note
Kennen wir zwei Seiten eines rechtwinkligen Dreiecks, erhalten wir den spitzen
Winkel $\alpha$ mit **Arkussinus**, **Arkuskosinus** oder **Arkustangens**:

\begin{align*}
\alpha &= \arcsin\left(\frac{\text{Gegenkathete}}{\text{Hypotenuse}}\right),\\[2ex]
\alpha &= \arccos\left(\frac{\text{Ankathete}}{\text{Hypotenuse}}\right),\\[2ex]
\alpha &= \arctan\left(\frac{\text{Gegenkathete}}{\text{Ankathete}}\right).
\end{align*}

Auf dem Taschenrechner heißen die Tasten meist $\sin^{-1}$, $\cos^{-1}$ und
$\tan^{-1}$. Die Hochzahl ${-1}$ bedeutet hier nicht den Kehrwert.
```

Für unsere Drehleiter erhalten wir

\begin{equation*}
\alpha = \arctan\left(\frac{23}{12}\right) \approx 62.45^\circ.
\end{equation*}

Zur Probe berechnen wir aus diesem Winkel und der Leiterlänge
$c \approx 25.94~\text{m}$ wieder Höhe und Ausladung:

\begin{align*}
25.94~\text{m} \cdot \sin(62.45^\circ) &\approx 23.00~\text{m},\\
25.94~\text{m} \cdot \cos(62.45^\circ) &\approx 12.00~\text{m}.
\end{align*}

Beide Werte stimmen. Damit kennen wir alle drei Seiten des Dreiecks und den
Winkel, in dem die Leiter steht.

## Zusammenfassung und Ausblick

Bei einem festen Winkel bleiben die Verhältnisse von Längen gleich, egal wie
weit die Leiter ausgefahren ist. Darauf beruhen sowohl das Bogenmaß als auch
Sinus, Kosinus und Tangens. Welche Formel wir im rechtwinkligen Dreieck
brauchen, hängt davon ab, was gegeben und was gesucht ist:

| Gegeben | Gesucht | Formel |
| :-- | :-- | :-- |
| Radius und Winkel im Bogenmaß | Bogenlänge | $s = r \cdot \alpha$ |
| zwei Seiten | dritte Seite | $a^2 + b^2 = c^2$ |
| eine Seite und ein spitzer Winkel | weitere Seite | $\sin(\alpha)$, $\cos(\alpha)$ oder $\tan(\alpha)$ |
| zwei Seiten | Winkel | $\arcsin$, $\arccos$ oder $\arctan$ |

Bei Sinus, Kosinus und Tangens war $\alpha$ dabei immer kleiner als $90^\circ$,
denn neben dem rechten Winkel hat ein rechtwinkliges Dreieck nur spitze Winkel.
*Trotzdem zeigt der Taschenrechner für $\sin(120^\circ)$ einen Wert an. Was
bedeutet er?* Das klären wir im nächsten Kapitel am Einheitskreis.
