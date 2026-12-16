---
authors:
  - name: Simone Gramsch
---

# 1.1 Aussagen und Mengen

In der Schule haben wir Gleichungen gelöst und die Lösungen in geschweiften
Klammern notiert, etwa $\{-2, 2\}$ für die Gleichung $x^2 = 4$. Dabei haben wir
ganz selbstverständlich Sätze wie „wenn ..., dann ...“ benutzt. In diesem
ersten Kapitel schauen wir genauer hin, was solche Sätze bedeuten und wie wir
mit Mengen rechnen. Das ist im Maschinenbau alltäglich: CAD-Programme setzen
Bauteile durch Vereinigen, Subtrahieren und Schneiden einfacher Körper
zusammen, und Steuerungen verknüpfen Signale mit und, oder und nicht.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können **Aussagen** erkennen und mit **und**, **oder** und **nicht**
  verknüpfen.
* [ ] Sie können **Implikation** $A \Rightarrow B$ und **Äquivalenz**
  $A \Leftrightarrow B$ unterscheiden.
* [ ] Sie können **Mengen** angeben und prüfen, ob eine Menge **Teilmenge**
  einer anderen ist.
* [ ] Sie können **Schnittmenge**, **Vereinigungsmenge** und **Differenzmenge**
  bestimmen.
```

## Liegt der Punkt im Werkstück?

Wir konstruieren ein einfaches Blechteil. Ein CAD-Programm baut es aus drei
Grundformen auf: einer rechteckigen Platte $R$, einer rechteckigen Lasche $L$,
die seitlich in die Platte hineinragt, und einer kreisrunden Bohrung $K$. Das
fertige Werkstück nennen wir $W$. Bevor das Programm das Werkstück zeichnen
kann, muss es für jeden Punkt entscheiden, ob er zum Werkstück gehört oder
nicht. Wir spielen das an fünf Testpunkten $P_1$ bis $P_5$ durch.

```{figure} pics/blech_grundformen.svg
:name: fig_blech_grundformen
:width: 80%

Darstellung der drei Grundformen eines Blechteils mit fünf Testpunkten.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Der Satz „$P_1$ liegt in der Platte“ ist wahr, das sehen wir in der Skizze. Der
Satz „$P_5$ liegt in der Platte“ ist dagegen falsch. Bei „Liegt $P_2$ in der
Bohrung?“ können wir weder wahr noch falsch sagen, denn eine Frage behauptet
nichts. Die Mathematik arbeitet mit Sätzen, die eindeutig wahr oder falsch
sind.

```{admonition} Was ist ... eine Aussage?
:class: note
Eine **Aussage** ist ein Satz, der entweder wahr (w) oder falsch (f) ist. Ob
eine Aussage wahr oder falsch ist, nennen wir ihren **Wahrheitswert**.
```

In unserem Beispiel hat die Aussage „$P_1$ liegt in der Platte“ den
Wahrheitswert w, die Aussage „$P_5$ liegt in der Platte“ den Wahrheitswert f.
Die Aussage „$P_3$ liegt in der Lasche“ ist wahr, die Aussage „$P_3$ liegt in
der Platte“ ist falsch.

*Und was ist mit dem Satz „$P$ liegt in der Platte“, wenn wir offen lassen,
welcher Punkt gemeint ist?* Ob er wahr oder falsch ist, hängt davon ab, welchen
Punkt wir für $P$ einsetzen. Einen Satz mit einem solchen Platzhalter nennen
wir **Aussageform**. Erst durch Einsetzen wird daraus eine Aussage: Mit $P_4$
erhalten wir eine wahre Aussage, mit $P_3$ eine falsche. Ein CAD-Programm tut
im Grunde nichts anderes, als für sehr viele Punkte solche Aussageformen
auszuwerten.

Ein Punkt gehört zum Werkstück, wenn er in der Platte oder in der Lasche liegt
und nicht in der Bohrung. In diesem einen Satz stecken drei Verknüpfungen:
und, oder, nicht. Betrachten wir für $P_1$ die beiden Aussagen $A$: „$P_1$ liegt
in der Platte“ und $B$: „$P_1$ liegt in der Lasche“. Die Aussage „$A$ und $B$“
ist falsch, weil $B$ falsch ist. Die Aussage „$A$ oder $B$“ ist dagegen wahr,
denn dafür genügt es, dass eine der beiden Aussagen wahr ist.

```{admonition} Was ist ... eine Verknüpfung von Aussagen?
:class: note
Für zwei Aussagen $A$ und $B$ definieren wir:

* $A \land B$ („$A$ und $B$“, **Konjunktion**) ist wahr, wenn $A$ und $B$
  beide wahr sind.
* $A \lor B$ („$A$ oder $B$“, **Disjunktion**) ist wahr, wenn mindestens eine
  der beiden Aussagen wahr ist.
* $\neg A$ („nicht $A$“, **Negation**) ist wahr, wenn $A$ falsch ist, und
  falsch, wenn $A$ wahr ist.

Übersichtlich zeigt das eine **Wahrheitstafel**:

| $A$ | $B$ | $A \land B$ | $A \lor B$ | $\neg A$ |
| :-: | :-: | :-: | :-: | :-: |
| w | w | w | w | f |
| w | f | f | w | f |
| f | w | f | w | w |
| f | f | f | f | w |
```

Für $P_1$ ist $A$ wahr und $B$ falsch. Das ist die zweite Zeile der
Wahrheitstafel: $A \land B$ ist falsch und $A \lor B$ ist wahr, genau wie wir
es oben überlegt haben. Die Negation sehen wir am Punkt $P_2$. Die Aussage
„$P_2$ liegt in der Bohrung“ ist wahr, also ist ihre Negation „$P_2$ liegt
nicht in der Bohrung“ falsch. Damit fällt $P_2$ beim Werkstück heraus.

```{admonition} Stolperfalle: Oder heißt nicht entweder oder
:class: danger
Im Alltag meinen wir mit „oder“ oft „entweder oder“: Kaffee oder Tee? In der
Mathematik ist „oder“ immer einschließend. Der Punkt $P_4$ liegt in der Platte
und in der Lasche. Die Aussage „$P_4$ liegt in der Platte oder in der Lasche“
ist deshalb wahr (erste Zeile der Wahrheitstafel).
```

## Was folgt woraus?

Die Bohrung liegt vollständig innerhalb der Platte. Daraus können wir eine
Schlussfolgerung ziehen: Wenn ein Punkt in der Bohrung liegt, dann liegt er
auch in der Platte. Für unseren Testpunkt $P_2$ stimmt das. Es stimmt aber auch
für jeden anderen Punkt der Bohrung, denn der Kreis ragt nirgends über den Rand
des Rechtecks hinaus. Ein CAD-Programm, das schon weiß, dass ein Punkt in der
Bohrung liegt, braucht also nicht mehr zu prüfen, ob er in der Platte liegt.

```{admonition} Was ist ... eine Implikation?
:class: note
Die **Implikation** $A \Rightarrow B$ (gelesen „aus $A$ folgt $B$“ oder „wenn
$A$, dann $B$“) behauptet: Immer wenn $A$ wahr ist, ist auch $B$ wahr.

Wir sagen dann auch: $A$ ist **hinreichend** für $B$, und $B$ ist
**notwendig** für $A$.
```

In unserem Beispiel ist $A$ die Aussageform „$P$ liegt in der Bohrung“ und $B$
die Aussageform „$P$ liegt in der Platte“. Wir prüfen $A \Rightarrow B$ an den
Testpunkten: Nur für $P_2$ ist $A$ wahr, und für $P_2$ ist auch $B$ wahr. In
der Bohrung zu liegen ist also hinreichend dafür, in der Platte zu liegen.
Umgekehrt ist es notwendig, in der Platte zu liegen, um in der Bohrung liegen
zu können. Ein Punkt außerhalb der Platte wie $P_5$ kann unmöglich in der
Bohrung liegen.

*Gilt auch die Umkehrung, also „wenn $P$ in der Platte liegt, dann liegt $P$ in
der Bohrung“?* Nein. Der Punkt $P_1$ liegt in der Platte, aber nicht in der
Bohrung. Ein einziger solcher Punkt genügt, um die Umkehrung zu widerlegen.
Einen solchen Fall nennen wir **Gegenbeispiel**.

```{admonition} Stolperfalle: Die Umkehrung gilt nicht automatisch
:class: danger
Aus $A \Rightarrow B$ folgt nicht $B \Rightarrow A$. Eine Implikation
widerlegen wir mit einem einzigen Gegenbeispiel. Um sie zu beweisen, reichen
Beispiele dagegen nie aus: Wir müssen begründen, warum sie in allen Fällen
gilt.
```

Dasselbe Muster begegnet uns beim Umformen von Gleichungen. Aus $x = 2$ folgt
$x^2 = 4$, denn $2^2 = 4$. Die Umkehrung gilt nicht, denn $x = -2$ ist ein
Gegenbeispiel: Es gilt $(-2)^2 = 4$, aber $-2 \neq 2$. Beim Quadrieren einer
Gleichung können also Lösungen hinzukommen. Deshalb werden wir in Kapitel 1.6
bei Wurzelgleichungen nach dem Quadrieren immer eine Probe machen.

Manchmal gilt eine Implikation in beide Richtungen. *Welche Punkte der Platte
fehlen am Ende im Werkstück?* Wir vermuten: genau die Punkte der Bohrung. Als
Aussage formuliert heißt das: „$P$ liegt in der Bohrung“ gilt genau dann, wenn
„$P$ liegt in der Platte, aber nicht im Werkstück“ gilt. Das Wort „aber“
bedeutet hier logisch dasselbe wie „und“.

```{admonition} Was ist ... eine Äquivalenz?
:class: note
Gelten sowohl $A \Rightarrow B$ als auch $B \Rightarrow A$, so heißen $A$ und
$B$ **äquivalent**. Wir schreiben dafür $A \Leftrightarrow B$ und lesen „$A$
genau dann, wenn $B$“. Äquivalente Aussagen haben immer denselben
Wahrheitswert.
```

Wir prüfen die Äquivalenz zuerst an den Testpunkten. Dazu bestimmen wir mit der
Regel aus dem ersten Abschnitt, welche Punkte im Werkstück liegen: $P_1$, $P_3$
und $P_4$ gehören dazu, $P_2$ und $P_5$ nicht. Für jeden Testpunkt tragen wir
die Wahrheitswerte beider Seiten ein.

| Punkt | $P$ liegt in der Bohrung | $P$ liegt in der Platte, aber nicht im Werkstück |
| :-: | :-: | :-: |
| $P_1$ | f | f |
| $P_2$ | w | w |
| $P_3$ | f | f |
| $P_4$ | f | f |
| $P_5$ | f | f |

In jeder Zeile stimmen die Wahrheitswerte überein. Die Tabelle ist aber noch
kein Beweis, denn sie prüft nur fünf Punkte. Die Begründung für alle Punkte
lautet so: Ein Punkt der Platte erfüllt immer schon die Bedingung „in der
Platte oder in der Lasche“. Zum Werkstück fehlt ihm nur noch die Bedingung
„nicht in der Bohrung“. Er liegt also genau dann nicht im Werkstück, wenn er in
der Bohrung liegt. Für einen Punkt außerhalb der Platte sind beide Seiten
falsch, denn die Bohrung liegt ja innerhalb der Platte. Die Begriffe „notwendig“ und „hinreichend“ werden uns in
Kapitel 12.1 wieder begegnen, wenn wir Kriterien für Hoch- und Tiefpunkte von
Funktionen suchen.

## Wie beschreibt ein CAD-Programm das Werkstück?

Bisher haben wir in Sätzen gesprochen: Ein Punkt liegt in der Platte oder
nicht. Damit haben wir eigentlich schon die ganze Zeit mit Mengen gearbeitet.
Die Platte ist nichts anderes als die Sammlung aller Punkte, die zu ihr
gehören, und für jeden Punkt lässt sich eindeutig entscheiden, ob er dazugehört.
Die fünf Testpunkte können wir einfach aufzählen:

\begin{equation*}
T = \{P_1, P_2, P_3, P_4, P_5\}.
\end{equation*}

Die geschweiften Klammern heißen Mengenklammern, $T$ ist die Menge der
Testpunkte. Auf die Reihenfolge kommt es nicht an,
$\{P_5, P_4, P_3, P_2, P_1\}$ ist dieselbe Menge. Dass $P_3$ zur Menge der
Lasche gehört, schreiben wir kurz $P_3 \in L$. Dass $P_3$ nicht zur Platte
gehört, schreiben wir $P_3 \notin R$.

Die Platte selbst können wir so nicht aufschreiben, denn sie enthält unendlich
viele Punkte. Stattdessen beschreiben wir ihre Elemente mit einer Aussageform:

\begin{equation*}
R = \{P \mid P \text{ liegt innerhalb des Rechtecks}\}.
\end{equation*}

Wir lesen: $R$ ist die Menge aller Punkte $P$, für die gilt, dass $P$ innerhalb
des Rechtecks liegt. Der senkrechte Strich $\mid$ wird als „für die gilt“
gelesen. Hier zahlt sich die Aussageform aus dem ersten Abschnitt aus: Die
Menge enthält genau die Punkte, die die Aussageform zu einer wahren Aussage
machen.

```{admonition} Was ist ... eine Menge?
:class: note
Eine **Menge** ist eine Zusammenfassung von unterscheidbaren Objekten, bei der
für jedes Objekt eindeutig feststeht, ob es dazugehört. Die Objekte heißen
**Elemente** der Menge. Wir schreiben $x \in M$, wenn $x$ ein Element von $M$
ist, und $x \notin M$, wenn nicht.

Eine Menge können wir durch **Aufzählung** ihrer Elemente angeben, etwa
$\{P_1, P_2, P_3\}$, oder durch **Beschreibung** mit einer Aussageform, etwa
$\{x \mid x \text{ erfüllt eine Bedingung}\}$. Die Menge ohne Elemente heißt
**leere Menge** und wird mit $\emptyset$ oder $\{\}$ bezeichnet.
```

Wir wenden die Beschreibung auf die Testpunkte an. Welche Testpunkte liegen in
der Bohrung? Wir gehen alle Elemente von $T$ durch und behalten diejenigen, für
die die Aussageform wahr ist:

\begin{equation*}
\{P \in T \mid P \in K\} = \{P_2\}.
\end{equation*}

Das $P \in T$ vor dem Strich sagt, dass wir nur unter den Testpunkten suchen.
Fragen wir nach den Testpunkten, die in der Bohrung und in der Lasche liegen,
finden wir keinen einzigen. Das Ergebnis ist die leere Menge $\emptyset$.

Auch die Implikation aus dem zweiten Abschnitt bekommt in der Mengensprache ein
eigenes Zeichen. Jeder Punkt der Bohrung ist ein Punkt der Platte. Die Bohrung
ist also ein Teil der Platte.

```{admonition} Was ist ... eine Teilmenge?
:class: note
Eine Menge $M_1$ heißt **Teilmenge** einer Menge $M_2$, wenn jedes Element von
$M_1$ auch ein Element von $M_2$ ist. Wir schreiben $M_1 \subseteq M_2$. Das
bedeutet nichts anderes als die Implikation $x \in M_1 \Rightarrow x \in M_2$.

Zwei Mengen sind **gleich**, $M_1 = M_2$, wenn $M_1 \subseteq M_2$ und
$M_2 \subseteq M_1$ gilt, wenn sie also dieselben Elemente haben.
```

In unserem Beispiel gilt $K \subseteq R$, und auch $\{P_2\} \subseteq T$. Die
Umkehrung $R \subseteq K$ ist falsch. Das Gegenbeispiel kennen wir schon: Es
gilt $P_1 \in R$, aber $P_1 \notin K$.

Jetzt sind wir bereit für das, was ein CAD-Programm tatsächlich tut. Die Punkte,
die in der Platte und in der Lasche liegen, bilden den Überlappungsbereich.
Die Punkte, die in der Platte oder in der Lasche liegen, bilden das ungebohrte
Rohteil. Und die Punkte, die in der Platte und nicht in der Bohrung liegen,
bilden die gebohrte Platte. Jede der drei Verknüpfungen und, oder, nicht macht
aus zwei Mengen eine neue Menge.

```{figure} pics/blech_mengenoperationen.svg
:name: fig_blech_mengenoperationen
:width: 90%

Darstellung von Schnittmenge, Vereinigungsmenge und Differenzmenge der
Grundformen sowie des fertigen Werkstücks.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

```{admonition} Was sind ... Schnittmenge, Vereinigungsmenge und Differenzmenge?
:class: note
Für zwei Mengen $M_1$ und $M_2$ heißt

* $M_1 \cap M_2 = \{x \mid x \in M_1 \land x \in M_2\}$ die **Schnittmenge**,
* $M_1 \cup M_2 = \{x \mid x \in M_1 \lor x \in M_2\}$ die
  **Vereinigungsmenge**,
* $M_1 \setminus M_2 = \{x \mid x \in M_1 \land x \notin M_2\}$ die
  **Differenzmenge** („$M_1$ ohne $M_2$“).
```

In CAD-Programmen heißen diese drei Operationen Schneiden, Vereinigen und
Subtrahieren. Wir rechnen sie für die Testpunkte nach. In $R \cap L$ liegt nur
$P_4$, denn nur dieser Punkt liegt in beiden Formen. In $R \cup L$ liegen $P_1$,
$P_2$, $P_3$ und $P_4$. In $R \setminus K$ liegen $P_1$ und $P_4$, denn $P_2$
fällt als Punkt der Bohrung heraus.

Das fertige Werkstück entsteht in zwei Schritten. Zuerst vereinigen wir Platte
und Lasche, dann subtrahieren wir die Bohrung:

\begin{equation*}
W = (R \cup L) \setminus K.
\end{equation*}

Die Klammern legen fest, welche Operation zuerst ausgeführt wird. Für die
Testpunkte nehmen wir die Punkte von $R \cup L$, also $P_1$, $P_2$, $P_3$ und
$P_4$, und streichen alle, die in $K$ liegen. Es bleibt

\begin{equation*}
\{P \in T \mid P \in W\} = \{P_1, P_3, P_4\}.
\end{equation*}

Das ist genau das Ergebnis, das wir im ersten Abschnitt mit und, oder und nicht
bestimmt haben. Auch die Äquivalenz aus dem zweiten Abschnitt lässt sich jetzt
als Gleichung zwischen Mengen schreiben, nämlich $K = R \setminus W$. Zur Probe
an den Testpunkten: In $R$ liegen $P_1$, $P_2$ und $P_4$. Streichen wir die
Punkte des Werkstücks $P_1$ und $P_4$, bleibt $\{P_2\}$, und das sind genau die
Testpunkte in der Bohrung.

```{dropdown} Video "Mengen" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/EUmLR3MM8Sg"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

```{dropdown} Video "Durchschnitt von Mengen" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/747oVDmyBG0"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Aussagen sind wahr oder falsch, und mit und, oder und nicht verknüpfen wir sie
zu neuen Aussagen. Eine Implikation gilt in eine Richtung, eine Äquivalenz in
beide. Jede dieser logischen Verknüpfungen hat ein Gegenstück bei den Mengen:

| Logik | Mengen | CAD |
| :-- | :-- | :-- |
| $A \land B$ | $M_1 \cap M_2$ | Schneiden |
| $A \lor B$ | $M_1 \cup M_2$ | Vereinigen |
| $A \land \neg B$ | $M_1 \setminus M_2$ | Subtrahieren |
| $A \Rightarrow B$ | $M_1 \subseteq M_2$ | |
| $A \Leftrightarrow B$ | $M_1 = M_2$ | |

Im nächsten Kapitel wenden wir die Mengensprache auf die wichtigsten Mengen der
Mathematik an, die Zahlenbereiche. Sie liegen ineinander wie die Bohrung in der
Platte:
$\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$.
Eine Frage bleibt für später: *Wie entscheidet ein CAD-Programm
rechnerisch, ob ein Punkt in der Bohrung liegt?* Die Antwort kennen wir, sobald
wir in Kapitel 2.6 Abstände zwischen Punkten berechnen können.
