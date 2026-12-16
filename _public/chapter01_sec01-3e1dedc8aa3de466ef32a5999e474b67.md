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
kann, muss es für jeden Punkt entscheiden, ob er dazugehört. Wir spielen das an
fünf Testpunkten $P_1$ bis $P_5$ durch.

```{figure} pics/blech_grundformen.svg
:name: fig_blech_grundformen
:width: 80%

Darstellung der drei Grundformen eines Blechteils mit fünf Testpunkten.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Der Satz „$P_1$ liegt in der Platte“ ist wahr, das sehen wir in der Skizze. Der
Satz „$P_5$ liegt in der Platte“ ist dagegen falsch. Bei „Liegt $P_2$ in der
Bohrung?“ können wir weder wahr noch falsch sagen, denn eine Frage behauptet
nichts.

```{admonition} Was ist ... eine Aussage?
:class: note
Eine **Aussage** ist ein Satz, der entweder wahr (w) oder falsch (f) ist. Ob
eine Aussage wahr oder falsch ist, nennen wir ihren **Wahrheitswert**.
```

Die Aussage „$P_3$ liegt in der Lasche“ hat also den Wahrheitswert w, die
Aussage „$P_3$ liegt in der Platte“ den Wahrheitswert f. *Und was ist mit dem
Satz „$P$ liegt in der Platte“, wenn wir offen lassen, welcher Punkt gemeint
ist?* Das hängt davon ab, welchen Punkt wir für $P$ einsetzen. Einen Satz mit
einem solchen Platzhalter nennen wir **Aussageform**. Erst durch Einsetzen wird
daraus eine Aussage: Mit $P_4$ ist sie wahr, mit $P_3$ falsch.

Ein Punkt gehört zum Werkstück, wenn er in der Platte oder in der Lasche liegt
und nicht in der Bohrung. In diesem Satz stecken drei Verknüpfungen: und, oder,
nicht. Betrachten wir für $P_1$ die Aussagen $A$: „$P_1$ liegt in der Platte“
und $B$: „$P_1$ liegt in der Lasche“. Die Aussage „$A$ und $B$“ ist falsch,
weil $B$ falsch ist. Die Aussage „$A$ oder $B$“ ist dagegen wahr, denn dafür
genügt eine wahre Aussage.

```{admonition} Was ist ... eine Verknüpfung von Aussagen?
:class: note
Für zwei Aussagen $A$ und $B$ ist $A \land B$ („$A$ und $B$“,
**Konjunktion**) wahr, wenn beide wahr sind. $A \lor B$ („$A$ oder $B$“,
**Disjunktion**) ist wahr, wenn mindestens eine der beiden wahr ist. $\neg A$
(„nicht $A$“, **Negation**) ist wahr, wenn $A$ falsch ist. Übersichtlich zeigt
das eine **Wahrheitstafel**:

| $A$ | $B$ | $A \land B$ | $A \lor B$ | $\neg A$ |
| :-: | :-: | :-: | :-: | :-: |
| w | w | w | w | f |
| w | f | f | w | f |
| f | w | f | w | w |
| f | f | f | f | w |
```

Für $P_1$ ist $A$ wahr und $B$ falsch. Die zweite Zeile der Wahrheitstafel
bestätigt: $A \land B$ ist falsch, $A \lor B$ ist wahr. Die Negation sehen wir
an $P_2$: „$P_2$ liegt in der Bohrung“ ist wahr, also ist „$P_2$ liegt nicht in
der Bohrung“ falsch, und $P_2$ fällt beim Werkstück heraus.

```{admonition} Stolperfalle: Oder heißt nicht entweder oder
:class: danger
Im Alltag meinen wir mit „oder“ oft „entweder oder“: Kaffee oder Tee? In der
Mathematik ist „oder“ immer einschließend. Der Punkt $P_4$ liegt in der Platte
und in der Lasche, also ist „$P_4$ liegt in der Platte oder in der Lasche“
wahr (erste Zeile der Wahrheitstafel).
```

## Was folgt woraus?

Die Bohrung liegt vollständig innerhalb der Platte. Daraus folgt: Wenn ein
Punkt in der Bohrung liegt, dann liegt er auch in der Platte. Für $P_2$ stimmt
das, und es stimmt für jeden anderen Punkt der Bohrung, denn der Kreis ragt
nirgends über den Rand des Rechtecks hinaus.

```{admonition} Was ist ... eine Implikation?
:class: note
Die **Implikation** $A \Rightarrow B$ (gelesen „aus $A$ folgt $B$“ oder „wenn
$A$, dann $B$“) behauptet: Immer wenn $A$ wahr ist, ist auch $B$ wahr. Wir
sagen dann auch: $A$ ist **hinreichend** für $B$, und $B$ ist **notwendig**
für $A$.
```

Hier ist $A$ die Aussageform „$P$ liegt in der Bohrung“ und $B$ die
Aussageform „$P$ liegt in der Platte“. An den Testpunkten: Nur für $P_2$ ist
$A$ wahr, und für $P_2$ ist auch $B$ wahr. In der Bohrung zu liegen ist also
hinreichend dafür, in der Platte zu liegen. In der Platte zu liegen ist
notwendig, denn ein Punkt außerhalb wie $P_5$ kann nicht in der Bohrung liegen.
Den Begriffen „notwendig“ und „hinreichend“ begegnen wir in Kapitel 12.1
wieder, wenn wir Kriterien für Hoch- und Tiefpunkte von Funktionen suchen.

*Gilt auch die Umkehrung, also „wenn $P$ in der Platte liegt, dann liegt $P$ in
der Bohrung“?* Nein. Der Punkt $P_1$ liegt in der Platte, aber nicht in der
Bohrung. Ein einziger solcher Punkt widerlegt die Umkehrung, wir nennen ihn
ein **Gegenbeispiel**.

```{admonition} Stolperfalle: Die Umkehrung gilt nicht automatisch
:class: danger
Aus $A \Rightarrow B$ folgt nicht $B \Rightarrow A$. Eine Implikation
widerlegen wir mit einem einzigen Gegenbeispiel. Um sie zu beweisen, reichen
Beispiele nie aus: Wir müssen begründen, warum sie in allen Fällen gilt. Beim
Quadrieren von Gleichungen wird uns das in Kapitel 1.5 wieder begegnen.
```

Manchmal gilt eine Implikation in beide Richtungen. *Welche Punkte der Platte
fehlen am Ende im Werkstück?* Wir vermuten: genau die Punkte der Bohrung. Als
Aussage heißt das: „$P$ liegt in der Bohrung“ gilt genau dann, wenn „$P$ liegt
in der Platte, aber nicht im Werkstück“ gilt. Das Wort „aber“ bedeutet hier
logisch dasselbe wie „und“.

```{admonition} Was ist ... eine Äquivalenz?
:class: note
Gelten sowohl $A \Rightarrow B$ als auch $B \Rightarrow A$, so heißen $A$ und
$B$ **äquivalent**. Wir schreiben $A \Leftrightarrow B$ und lesen „$A$ genau
dann, wenn $B$“. Äquivalente Aussagen haben immer denselben Wahrheitswert.
```

Wir begründen die Vermutung. Ein Punkt der Platte erfüllt immer schon die
Bedingung „in der Platte oder in der Lasche“. Zum Werkstück fehlt ihm nur noch
„nicht in der Bohrung“. Er liegt also genau dann nicht im Werkstück, wenn er in
der Bohrung liegt. Für einen Punkt außerhalb der Platte sind beide Seiten
falsch, denn die Bohrung liegt ja innerhalb der Platte. An den Testpunkten
sehen wir es auch: Für $P_2$ sind beide Seiten wahr, für alle anderen
Testpunkte beide falsch.

## Wie beschreibt ein CAD-Programm das Werkstück?

Bisher haben wir in Sätzen gesprochen: Ein Punkt liegt in der Platte oder
nicht. Damit haben wir eigentlich schon die ganze Zeit mit Mengen gearbeitet.
Die Platte ist die Sammlung aller Punkte, die zu ihr gehören. Die fünf
Testpunkte können wir einfach aufzählen:

\begin{equation*}
T = \{P_1, P_2, P_3, P_4, P_5\}.
\end{equation*}

$T$ ist die Menge der Testpunkte, die geschweiften Klammern heißen
Mengenklammern. Auf die Reihenfolge kommt es nicht an. Dass $P_3$ zur Lasche
gehört, schreiben wir kurz $P_3 \in L$, dass $P_3$ nicht zur Platte gehört,
schreiben wir $P_3 \notin R$. Die Platte selbst können wir so nicht
aufschreiben, denn sie enthält unendlich viele Punkte. Stattdessen beschreiben
wir sie mit einer Aussageform:

\begin{equation*}
R = \{P \mid P \text{ liegt innerhalb des Rechtecks}\}.
\end{equation*}

Wir lesen: $R$ ist die Menge aller Punkte $P$, für die gilt, dass $P$ innerhalb
des Rechtecks liegt. Die Menge enthält genau die Punkte, die die Aussageform zu
einer wahren Aussage machen.

```{admonition} Was ist ... eine Menge?
:class: note
Eine **Menge** ist eine Zusammenfassung von unterscheidbaren Objekten, bei der
für jedes Objekt eindeutig feststeht, ob es dazugehört. Die Objekte heißen
**Elemente** der Menge. Wir schreiben $x \in M$, wenn $x$ ein Element von $M$
ist, und $x \notin M$, wenn nicht. Eine Menge geben wir durch **Aufzählung**
ihrer Elemente an oder durch **Beschreibung** mit einer Aussageform,
$\{x \mid x \text{ erfüllt eine Bedingung}\}$. Die Menge ohne Elemente heißt
**leere Menge**, geschrieben $\emptyset$ oder $\{\}$.
```

Welche Testpunkte liegen in der Bohrung? Wir gehen alle Elemente von $T$ durch
und behalten diejenigen, für die die Aussageform wahr ist:
$\{P \in T \mid P \in K\} = \{P_2\}$. Fragen wir nach Testpunkten, die in der
Bohrung und in der Lasche liegen, finden wir keinen. Das Ergebnis ist die
leere Menge $\emptyset$.

Auch die Implikation aus dem zweiten Abschnitt bekommt ein eigenes Zeichen.
Jeder Punkt der Bohrung ist ein Punkt der Platte, die Bohrung ist also ein Teil
der Platte.

```{admonition} Was ist ... eine Teilmenge?
:class: note
Eine Menge $M_1$ heißt **Teilmenge** einer Menge $M_2$, wenn jedes Element von
$M_1$ auch ein Element von $M_2$ ist. Wir schreiben $M_1 \subseteq M_2$. Das
ist die Implikation $x \in M_1 \Rightarrow x \in M_2$. Zwei Mengen sind
**gleich**, $M_1 = M_2$, wenn $M_1 \subseteq M_2$ und $M_2 \subseteq M_1$
gilt, wenn sie also dieselben Elemente haben.
```

In unserem Beispiel gilt $K \subseteq R$. Die Umkehrung $R \subseteq K$ ist
falsch, das Gegenbeispiel kennen wir schon: $P_1 \in R$, aber $P_1 \notin K$.

Jetzt sind wir bereit für das, was ein CAD-Programm tatsächlich tut. Die Punkte
in der Platte und in der Lasche bilden den Überlappungsbereich. Die Punkte in
der Platte oder in der Lasche bilden das ungebohrte Rohteil. Die Punkte in der
Platte und nicht in der Bohrung bilden die gebohrte Platte. Jede Verknüpfung
macht so aus zwei Mengen eine neue Menge.

```{figure} pics/blech_mengenoperationen.svg
:name: fig_blech_mengenoperationen
:width: 90%

Darstellung von Schnittmenge, Vereinigungsmenge und Differenzmenge der
Grundformen sowie des fertigen Werkstücks.
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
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

In CAD-Programmen heißen diese Operationen Schneiden, Vereinigen und
Subtrahieren. Für die Testpunkte gilt: In $R \cap L$ liegt nur $P_4$. In
$R \cup L$ liegen $P_1$, $P_2$, $P_3$ und $P_4$. In $R \setminus K$ liegen
$P_1$ und $P_4$, denn $P_2$ fällt als Punkt der Bohrung heraus. Das fertige
Werkstück entsteht, indem wir zuerst Platte und Lasche vereinigen und dann die
Bohrung subtrahieren:

\begin{equation*}
W = (R \cup L) \setminus K.
\end{equation*}

Die Klammern legen fest, welche Operation zuerst ausgeführt wird. Von den
Testpunkten in $R \cup L$ streichen wir $P_2$, weil er in $K$ liegt. Es
bleiben $P_1$, $P_3$ und $P_4$, genau wie im ersten Abschnitt. Die Äquivalenz
aus dem zweiten Abschnitt lautet in Mengensprache $K = R \setminus W$. Zur
Probe: In $R$ liegen $P_1$, $P_2$ und $P_4$. Ohne die Werkstückpunkte $P_1$ und
$P_4$ bleibt $P_2$, und das ist genau der Testpunkt in der Bohrung.

```{dropdown} Video "Mengen" von Mathematische Methoden
<iframe width="560" height="315" src="https://www.youtube.com/embed/EUmLR3MM8Sg"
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
Eine Frage bleibt für später: *Wie entscheidet ein CAD-Programm rechnerisch, ob
ein Punkt in der Bohrung liegt?* Die Antwort kennen wir, sobald wir in Kapitel
2.6 Abstände zwischen Punkten berechnen können.
