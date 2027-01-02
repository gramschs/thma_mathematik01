# Instruktionen: Vorlesungsskript Mathematik für Maschinenbau (MyST/Jupyter Book v2)

---

## Kontext

Dieses Vorlesungsskript richtet sich an Maschinenbaustudierende im ersten
Semester. Jeder Termin dauert 90 Minuten: In 45 Minuten Vorlesung werden zwei
Abschnitte vorgestellt, danach rechnen die Studierenden 45 Minuten Aufgaben
dazu. Ein Kapitel umfasst drei Termine und sechs Abschnitte. In Mathematik 1
wird kein Python verwendet.

Das Skript wird mit **Jupyter Book Version 2 (MyST Markdown)** erstellt und als
HTML auf **GitHub Pages** gehostet. Alle Dateien sind `.md`-Dateien im
MyST-Format.

---

## Dateistruktur und Datei-Header

Jedes Kapitel ist eine eigenständige `.md`-Datei (ca. 150 bis 300 Zeilen). Jede
Datei beginnt mit einem YAML-Front-Matter-Block:

```markdown
---
authors:
  - name: Simone Gramsch
---
```

Unmittelbar danach folgt der H1-Titel des Kapitels. Unterabschnitte verwenden
H2-Überschriften.

---

## Pflichtstruktur jedes Kapitels

Jedes Kapitel folgt **exakt** diesem narrativen Bogen, ohne Abweichung:

```markdown
# Titel des Kapitels

Einleitungsabsatz (2-4 Sätze): Anknüpfung an das vorherige Kapitel und
ein kurzer Hinweis (1-2 Sätze), wo das neue Konzept im Maschinenbau
gebraucht wird. Der Hinweis nennt Begriffe aus anderen Fächern höchstens,
erklärt sie aber nicht. Niemals mit einer Definition oder einer Formel
beginnen.

## Lernziele

[Lernziele-Admonition, siehe unten]

## Abschnitt 1

[Vom konkreten Beispiel zur informellen Beschreibung zur formalen
Definitionsbox, siehe Prinzip "Erst Beispiel, dann abstrakt"]

## Abschnitt 2

...

## Zusammenfassung und Ausblick

Kurzer Rückblick (2-4 Sätze). Höchstens ein Vorwärtsverweis, in der
Regel eine Vorschau auf das nächste Kapitel.
```

## Prinzip: Erst Beispiel, dann abstrakt

Dies ist das wichtigste inhaltliche Gestaltungsprinzip des gesamten Skripts.
Jeder neue Begriff und jede neue Formel wird nach dem folgenden Dreischritt
eingeführt:

1. **Konkretes Beispiel zuerst.** Wir rechnen ein einfaches Zahlenbeispiel
   durch oder knüpfen an Bekanntes an, etwa an die Rechenregeln für reelle
   Zahlen, und beobachten, was passiert. Die Studierenden sollen das Gefühl
   haben, dass die Mathematik eine Antwort auf eine echte Frage ist.
2. **Informelle Beschreibung.** Wir benennen das Muster, das wir im Beispiel
   sehen, und formulieren es noch ohne formale Notation.
3. **Formale Definition (Definitionsbox).** Erst jetzt schreiben wir die
   abstrakte Definition oder Formel. Die Definitionsbox fasst zusammen, sie
   führt nicht ein.

Nach jeder Definitionsbox wird die Definition **sofort auf das laufende
Beispiel angewendet** und mit konkreten Zahlen durchgerechnet. Ergebnisse
werden durch Einsetzen oder Randwertprüfung verifiziert. Dieser
Verifikationsschritt wird explizit ausgeschrieben.

**Falsch:** *"Eine Matrix heißt invertierbar, wenn ... Betrachten wir nun
folgendes Beispiel."*

**Richtig:** *"Wir haben gerade gesehen, dass das Gleichungssystem genau eine
Lösung hat. Das ist kein Zufall: Es liegt daran, dass die Koeffizientenmatrix
eine Inverse besitzt. Matrizen mit dieser Eigenschaft nennen wir ..."*

---

## Storytelling: Das durchgehende Beispiel

Jedes Kapitel sollte ein **durchgehendes Beispiel** verwenden, das im ersten
Abschnitt eingeführt und in jedem weiteren Abschnitt wieder aufgegriffen wird.
Dieses Beispiel ist der rote Faden.

Regeln für das durchgehende Beispiel:

- Es ist **mathematisch einfach**: wenige feste Objekte (etwa zwei
  $2\times 2$-Matrizen mit ganzzahligen Einträgen), die mit bereits bekannten
  Methoden nachgerechnet werden können.
- Es setzt **kein Vorwissen aus anderen Lehrveranstaltungen** voraus
  (Technische Mechanik, Physik über Schulniveau hinaus). Anwendungen aus dem
  Maschinenbau stehen nur als kurzer Hinweis in der Einleitung, nicht in den
  inhaltlichen Abschnitten. So bleibt die kognitive Last gering und der Fokus
  liegt auf der Mathematik.
- Zahlenwerte werden so gewählt, dass Zwischenergebnisse übersichtlich
  bleiben. Wir vermeiden Sonderfälle, die das Ergebnis verfälschen (etwa
  Diagonalmatrizen, bei denen die Reihenfolge der Multiplikation keine Rolle
  spielt), ebenso wie Zahlen, die so unübersichtlich sind, dass sie vom Inhalt
  ablenken.
- Am Ende des Kapitels soll das Beispiel vollständig abgeschlossen sein. Keine
  offenen Fragen, die nie beantwortet werden.
- Objekte aus einem Kapitel dürfen in späteren Kapiteln wieder aufgegriffen
  werden (etwa eine Matrix, deren Inverse bereits bekannt ist). Das schafft
  Rückverweise und spart Rechenaufwand.

---

## Überschriften von Unterabschnitten

Unterabschnittsüberschriften sollen als **Fragen oder kurze Aussagen**
formuliert werden, die ein Studierender natürlich stellen oder denken würde.

Gute Beispiele:

- "Wann ist ein Gleichungssystem eindeutig lösbar?"
- "Was verrät uns die Determinante über das Volumen?"
- "Wie berechnen wir das Vektorprodukt?"

Schlechte Beispiele (abstrakte Substantivphrasen):

- "Definition der Determinante"
- "Eigenschaften inverser Matrizen"
- "Anwendungen"

---

## Lernziele-Block (Pflichtformat)

```markdown
## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie wissen, was eine **lineare Abbildung** ist.
* [ ] Sie kennen die **Matrix-Vektor-Schreibweise**
  $F_{\mathbf{A}}(\vec{v}) = \mathbf{A} \cdot \vec{v} = \vec{w}$.
* [ ] Sie können ...
```

Regeln:

- Jedes Lernziel beginnt mit `* [ ]` (Checkbox-Syntax).
- Schlüsselbegriffe werden **fettgedruckt**.
- Anzahl: 3 bis 6 Lernziele pro Kapitel.
- Keine Unteraufzählungen innerhalb eines Lernziels.

---

## Definitionsboxen

Für neue Fachbegriffe wird eine Box im Format `note` verwendet:

```markdown
```{admonition} Was ist ... eine lineare Abbildung?
:class: note
Fließtext der Definition. Formeln in LaTeX.
```

Regeln:

- Definitionsboxen erscheinen **nach** der informellen Einführung im
  Fließtext, niemals davor.
- Unmittelbar nach jeder Definitionsbox folgt die Anwendung auf das
  durchgehende Beispiel mit konkreten Zahlen.
- Für wichtige Merkregeln oder Zusammenfassungen ebenfalls `:class: note`.
  Der Titel „Was ist ...?“ bleibt Definitionen vorbehalten. Rechenregeln
  und Merkregeln bekommen einen schlichten Titel, etwa „Rechengesetze“ oder
  „Potenzen und Potenzgesetze“.
- Listen in Boxen: Verfahren mit fester Reihenfolge werden nummeriert (`1.`,
  `2.`, ...), etwa die Schritte beim Lösen einer Wurzelgleichung.
  Aufzählungen ohne Reihenfolge bekommen Punkte (`*`), etwa die drei Fälle der
  Diskriminante.
- Für Warnungen vor typischen Fehlern (Stolperfallen) wird `:class: danger`
  verwendet, nicht `warning`. Im MyST-Theme haben `attention`, `warning` und
  `caution` dieselbe gelbe Farbe, und Gelb ist für die Lernziele reserviert.
  So gilt durchgehend: Lernziele gelb (`attention`), Definitionen und
  Merkregeln blau (`note`), Stolperfallen rot (`danger`). Grün (`tip`) ist
  für Übungen reserviert.
- Stolperfallen stehen nur bei wirklich häufigen Fehlern, höchstens eine pro
  Kapitel, und nie als Wiederholung des Textes davor. Ein Kapitel ohne
  Stolperfalle ist völlig in Ordnung. Sie sind kurz (1 bis 3 Sätze).
- Vertiefungskapitel tragen „(Vertiefung)" im Titel und direkt unter dem
  Titel einen grauen Hinweis mit der eigenen Klasse `advanced` (definiert in
  `my_styling.css`):

  ````markdown
  ```{admonition} Vertiefung
  :class: advanced
  Dieses Kapitel ist eine Vertiefung. Es ist optional und kein Prüfungsstoff der
  CA-Tests.
  ```
  ````

---

## Sprache und Stil

- Sprache: **Deutsch**.
- Kein Gedankenstrich (`-`) im Fließtext. Satzkonstruktionen umformulieren
  oder einen Punkt setzen.
- Kein `d.h.` oder `z.B.` mitten im Satz. Entweder ausschreiben oder in
  Klammern setzen.
- **Fettdruck** wird ausschließlich beim erstmaligen Einführen eines
  Fachbegriffs verwendet, nicht zur allgemeinen Hervorhebung im Fließtext.
- **Anrede:** Im Fließtext konsequent Wir-Formulierungen. Die einzige
  Ausnahme sind die Lernziele, die "Sie" verwenden.
- Ton: klar, präzise, aber motivierend. Näher an einem gesprochenen Vortrag
  als an einem Lehrbuch. Nicht trocken.
- **Rhetorische Fragen** sind ausdrücklich erwünscht, um Aufmerksamkeit zu
  lenken und Spannung zu erzeugen. Sie werden *kursiv* gesetzt:
  *Aber was passiert, wenn die Determinante gleich Null ist?*
- Absatzlänge: 3 bis 6 Sätze. Keine Stichpunktlisten im Fließtext, außer
  in den Lernzielen und Definitionsboxen.
- Dezimalzahlen mit Punkt als Trennzeichen: $1.5$, nicht $1{,}5$. Das gilt
  auch für Beschriftungen in Abbildungen. Intervallgrenzen werden mit Komma
  getrennt: $[146.5, 149.5]$.
- Keine H3-Überschriften. Ein Kapitel besteht nur aus H2-Abschnitten.

---

## Rückverweise und Vorwärtsverweise

Verweise auf andere Kapitel lenken ab. Wir setzen deshalb möglichst wenige
und nur an festen Stellen:

- Einen **Rückverweis** in der Einleitung, der an das vorherige Kapitel
  anknüpft.
- Höchstens einen **Vorwärtsverweis** in der Zusammenfassung, in der Regel
  auf das nächste Kapitel. Er soll konkret genug sein, um echte Neugier zu
  wecken, aber vage genug, um nicht die Antwort vorwegzunehmen.

In den inhaltlichen Abschnitten stehen keine Verweise wie „wie in Kapitel
1.1“ oder „das nutzen wir in Kapitel 1.4“. Verweise innerhalb desselben
Kapitels („im ersten Abschnitt“) sind erlaubt, denn sie tragen den roten
Faden.

Schlechte Vorwärtsverweise:

- "Dies wird später behandelt." (zu vage)
- "Im nächsten Abschnitt sehen wir ..." (zu selbstverständlich)

---

## YouTube-Videos

```markdown
```{dropdown} Video "Titel des Videos" von Kanalname
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID"
title="YouTube video player" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

Regeln:

- Videos werden **direkt nach dem Unterabschnitt** eingebettet, in dem das
  entsprechende Konzept eingeführt wurde. Nicht alle Videos am Ende der
  Kapitels sammeln.
- Videos sind eine Vertiefung, kein Ersatz für den Fließtext.
- Es werden nur Videos eingebunden, die schon in einem früheren Skript
  standen (etwa im Frankfurter Skript `frankfurt_uas_mathe01`) und damit
  geprüft sind. Keine Platzhalter und keine neu gesuchten Videos.
- Gibt es kein passendes geprüftes Video, bekommt das Kapitel keines.
- Mehr als zwei Videos pro Kapitel sind erlaubt, solange jedes direkt zu einem
  Unterabschnitt passt.

---

## LaTeX-Formeln

- Abgesetzte Formeln: `\begin{equation*} ... \end{equation*}` (keine
  Nummerierung).
- Mehrzeilige Rechnungen: `\begin{align*} ... \end{align*}`.
- Inline-Formeln: `$...$`, aber nur für kurze Terme. Was im Fließtext
  gequetscht aussieht (Bruchterme mit Summen in Zähler oder Nenner, Ketten
  von Brüchen, Proben mit mehreren Brüchen), wird abgesetzt. Einfache Brüche
  wie $\frac{1}{4}$ dürfen im Text stehen.
- Lösungswege von Gleichungen stehen in `align*`, eine Gleichung pro Zeile,
  mit `\Rightarrow\quad &` am Zeilenanfang und der Begründung des nächsten
  Schritts rechts: `&& \mid -3`, `&& \mid :a, \text{ erlaubt wegen } a \neq 0`,
  `&& \mid \text{Wurzel ziehen, beide Vorzeichen}`. Jeder Schritt wird
  begründet, bei Bedarf mit dem Hinweis, warum er erlaubt ist.
  Fallunterscheidungen mit `\;\text{ oder }\;` in derselben Zeile. Danach
  folgt immer die Probe.
- Lösungswege von Ungleichungen haben dasselbe Format, aber mit
  `\Leftrightarrow\quad &` am Zeilenanfang. Bei unendlich vielen Lösungen ist
  eine Probe mit jeder einzelnen nicht möglich, also muss jeder Schritt
  umkehrbar sein. Statt der Probe folgt eine Kontrolle mit einem Randpunkt und
  je einem Wert innerhalb und außerhalb der Lösungsmenge. Dreht sich das
  Ungleichheitszeichen um, steht das in der Begründung:
  `&& \mid :(-2), \text{ Zeichen umdrehen wegen } -2 < 0`.
- Die Lösungsmenge heißt `\mathbb{L}`.
- Das Gleichheitszeichen verbindet nur Terme (Termumformung), der Pfeil nur
  Gleichungen. Im Text unterscheiden wir Termumformungen von
  Äquivalenzumformungen; Schritte, die keine Äquivalenzumformungen sind (etwa
  Quadrieren), werden in der Begründung als solche benannt.
- Stellen wir eine Forderung als Ansatz auf, steht ein Ausrufezeichen über dem
  Gleichheitszeichen: `\overset{!}{=}`. Das gilt nur für den Ansatz selbst, nicht
  für die folgenden Umformungen und nicht für berechnete Ergebnisse.
- Vektoren: `\vec{v}`, Matrizen: `\mathbf{A}`.
- Punkte und Vektoren: Punkte werden als Zeile angegeben,
  `$P = (1.4 \mid 0.5 \mid 0)$`, Vektoren immer als Spalte (`pmatrix`). Beim
  Rechnen, etwa in $Q + \vec{v}$, stehen auch die Koordinaten der Punkte als
  Spalte. Das Ergebnis wird im Satz danach wieder als Punkt in
  Zeilenschreibweise genannt.
- Koordinaten von Punkten tragen den Großbuchstaben des Punktes,
  `$P = (P_x \mid P_y \mid P_z)$`, Komponenten von Vektoren den Kleinbuchstaben
  des Vektors, `$v_x$`, `$v_y$`, `$v_z$`.
- Mengen: `\mathbb{R}^n`.
- Kein `$$...$$` für abgesetzte Formeln.
- Jede abgesetzte Formel wird im anschließenden Satz erklärt: Was bedeuten
  die Symbole im Kontext des laufenden Beispiels?
- Physikalische Einheiten erscheinen direkt in Formeln als `~\text{Einheit}`.
- MyST setzt Inline-Formeln, die nur aus einer Zahl bestehen, in der
  Textschrift und negative Zahlen mit Bindestrich statt Minuszeichen.
  Geschweifte Klammern verhindern das: `${0.8}$` statt `$0.8$` und `${-1}$`
  statt `$-1$`. Wir setzen sie bei jeder Inline-Formel, die nur aus einer Zahl
  besteht, im Fließtext ebenso wie in Boxen und Tabellen. siunitx funktioniert
  in MyST nicht.

## TikZ-Abbildungen

Alle Abbildungen werden als eigenständige `standalone`-Dokumente in LaTeX
erstellt, nach SVG exportiert und über eine `{figure}`-Direktive in die
MyST-Markdown-Quelldatei eingebunden.

### Präambel-Vorlage

Jede TikZ-Datei verwendet ausnahmslos die folgende Präambel:

```latex
\documentclass[11pt]{standalone}
\usepackage{amssymb}
\usepackage{amsmath}
\usepackage[no-math]{fontspec}
\usepackage{unicode-math}
\usepackage{libertinus}
\usepackage{pgf,xcolor}
\usepackage{tikz}
\usetikzlibrary{arrows.meta, backgrounds}
\usepackage{pgfplots}
\pgfplotsset{compat=newest}
```

`pgfplots` wird in jeder Datei eingebunden, auch wenn die Abbildung nur
reines TikZ verwendet, damit die Präambel über alle Dateien identisch bleibt.
Die Kompilierung erfolgt mit `lualatex` (wegen `fontspec` und `libertinus`).

### Schrift

Die Schrift ist durchgehend **Libertinus**: Libertinus Serif für Textlabels
und Libertinus Math für mathematische Symbole. Damit stimmen Labels in
Abbildungen visuell mit dem Inline-Text des Jupyter Books überein.

Keine anderen Schriftfamilien verwenden (insbesondere nicht TeX Gyre Heros
oder Computer Modern).

### Farbpalette

Alle sieben Farben werden in jeder Datei definiert, auch wenn nur eine
Teilmenge verwendet wird:

```latex
\definecolor{my_darkgray}{HTML}{484949}
\definecolor{my_lightgray}{HTML}{F3F4F4}
\definecolor{my_darkblue}{HTML}{005A94}
\definecolor{my_lightblue}{HTML}{CCDEE9}
\definecolor{my_yellow}{HTML}{FFEC7F}
\definecolor{my_red}{HTML}{E60000}
\definecolor{my_orange}{HTML}{E87846}
```

Keine ad-hoc-Farbnamen wie `lightblue`, `myblue` oder `highlight`
einführen. Alle Farben kommen ausnahmslos aus dieser Palette.

**Rangfolge der Farben:** `my_lightblue` und `my_darkblue` sind die Hauptfarben.
Reichen sie nicht aus, kommt zuerst `my_red` dazu, dann `my_orange` und erst als
fünfte Farbe `my_yellow`. Einzelne Flächen und Ebenen sind hellblau. Soll sich
eine Fläche von einer hellblauen abheben, wird sie dunkelblau gefüllt (mit
weißer Beschriftung) oder durchscheinend dunkelblau (`opacity=0.35`).

**Zweifarbige Abbildungen (Standardfall):** `my_darkblue` für das primäre
Element (Konturlinie, Hauptkurve, dominante Region) und `my_lightblue` für
das sekundäre Element (Füllung, Hintergrundregion, zweite Kurve).

**Dreifarbige Funktionsgraphen:** `my_darkblue` für die erste Kurve,
`my_red` für die zweite, `my_orange` für die dritte. `my_yellow` nicht für
Kurvenlinien verwenden (zu wenig Kontrast auf hellgrauem Hintergrund).
`my_yellow` kommt nur für Füllregionen infrage, wenn die vier anderen Farben
schon vergeben sind.

**Text und Annotationen:** `my_darkgray` für sekundäre Labels. `my_darkblue`
für Labels, die mathematische Objekte bezeichnen. Standard-TikZ-Schwarz ist
für Elementlabels innerhalb von Diagrammen zulässig.

### Hintergrundpanel

Jede Abbildung hat ein explizites Hintergrundpanel mit `my_lightgray`. Dies
gewährleistet korrekte Darstellung in hellen und dunklen Browser-Themes.

```latex
\begin{tikzpicture}[
    show background rectangle,
    background rectangle/.style={fill=my_lightgray, rounded corners=8pt},
    inner frame sep=0.8cm
]
```

`inner frame sep=0.3cm` nur für breite, flache Abbildungen wie Zahlenstrahlen
verwenden. In allen anderen Fällen `0.8cm`.

### Achsenstil für Funktionsgraphen (pgfplots)

```latex
\begin{axis}[
    axis lines = center,
    xlabel = {$x$},
    ylabel = {$y$},
    grid = both,
    axis equal,
    axis line style={thick},
]
```

`axis equal` nur weglassen, wenn das natürliche Seitenverhältnis der Funktion
den Graphen bei gleicher Skalierung unleserlich macht. Die Ausnahme mit einem
Kommentar dokumentieren.

Alle Kurven:

```latex
\addplot[draw=my_darkblue, samples=300, ultra thick, domain=a:b]{ ... };
```

Bei Polstellen oder anderen Singularitäten: die Domain auf separate
`\addplot`-Aufrufe aufteilen, einen pro stetigem Ast.

### Intervalle auf der Zahlengeraden

Ein ausgefüllter Punkt bedeutet, dass der Randpunkt zum Intervall gehört, ein
nicht ausgefüllter Punkt, dass er fehlt. Dafür gibt es zwei Stile:

```latex
closed/.style={circle, draw=#1, fill=#1, inner sep=2.2pt},
open/.style={circle, draw=#1, fill=my_lightgray, thick, inner sep=2.2pt}
```

### Rechte Winkel

Ein rechter Winkel wird wie in Deutschland üblich mit einem Viertelkreisbogen
und einem Punkt darin gekennzeichnet, nicht mit einem Quadrat. Für einen
rechten Winkel am Punkt `(F)`, der sich nach links oben öffnet:

```latex
\draw[my_darkgray, thick] (F) ++(180:0.6) arc[start angle=180, end angle=90, radius=0.6];
\fill[my_darkgray] (F) ++(135:0.33) circle[radius=1.3pt];
```

### Legenden

Bei mehr als einer Kurve eine Legende einfügen:

```latex
legend pos=north west,
legend style={font=\small},
legend cell align=left,
```

`\addlegendentry{...}` direkt nach dem jeweiligen `\addplot`-Aufruf setzen.
Nicht den `legend entries={...}`-Schlüssel am Axis-Objekt verwenden.

### Abbildungsunterschriften

Jede Abbildung in der MyST-Quelldatei erhält eine Beschriftung der Form:

```figure
Darstellung von [was die Abbildung zeigt].
(Quelle: eigene Abbildung; Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))
```

Den beschreibenden Teil auf einen Satz begrenzen. Keine Informationen
wiederholen, die bereits im umgebenden Text stehen.

### Dateinamen

Dateinamen beschreibend und in Kleinbuchstaben mit Unterstrichen. Kein
Kapitelnummer im Dateinamen. Das Sprachkürzel `_DE` oder
`_EN` nur anhängen, wenn zwei Sprachversionen derselben Abbildung existieren.

---

## Qualitätskriterien vor dem Abliefern

Vor dem Ausgeben eines Kapitels prüfen:

- [ ] YAML-Front-Matter-Block vorhanden?
- [ ] Einleitung knüpft an das vorherige Kapitel an, enthält einen kurzen
  MB-Hinweis und beginnt nicht mit einer Definition?
- [ ] Lernziele mit `* [ ]` formatiert.
- [ ] Prinzip "Erst Beispiel, dann abstrakt" in jedem Abschnitt eingehalten?
- [ ] Durchgehendes Beispiel mit konkreten Zahlen vorhanden und am Ende
  vollständig abgeschlossen?
- [ ] Definitionsboxen erscheinen nach der informellen Einführung?
- [ ] Jede Definitionsbox sofort auf das Beispiel angewendet?
- [ ] Ergebnis explizit verifiziert (Einsetzen, Randwert, o.Ä.)?
- [ ] Unterabschnittsüberschriften als Fragen oder natürliche Aussagen
  formuliert?
- [ ] Mindestens eine rhetorische Frage im Fließtext, kursiv gesetzt?
- [ ] MB-Bezug nur als kurzer Hinweis in der Einleitung, Abschnitte ohne
  Vorwissen aus anderen Fächern verständlich?
- [ ] Rückverweis nur in der Einleitung, höchstens ein Vorwärtsverweis in
  der Zusammenfassung, keine Verweise auf andere Kapitel in den Abschnitten?
- [ ] Kein Gedankenstrich im Fließtext?
- [ ] Kein Fettdruck außer bei der Ersteinführung eines Fachbegriffs?
- [ ] Videos direkt nach dem jeweiligen Unterabschnitt eingebettet?
- [ ] Zusammenfassung mit konkretem Ausblick auf das nächste Kapitel?
- [ ] TikZ-Dateien konform mit Präambel, Farbpalette und Hintergrundpanel?
