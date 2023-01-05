# "Hello world"
Die einfachsten Objekte von "Reni" sind **ganze Zahlen**. Da gibt es nicht viel zu sagen: Folgen von Ziffern 0-9, eventuell mit einem vorangestellten Minuszeichen (-).

Ein wenig komplexere Objekte sind **Zeichenketten**. Das sind irgendwelche Zeichen, die von einfachen (') oder doppelten (") Anführungsstrichen begrenzt sind.

Folgendes ist dabei zu beachten:

1. Die Anführungsstriche am Anfang und am Ende müssen gleich sein.
Beispiele:
 `"asdf"`
oder
`'qwer'`
2. Wenn die Zeichen der Zeichenkette das Anführungsstrichzeichen enthalten müssen, so muss es verdoppelt werden.
   Beispiele:
   `"Sag ""Tschüss"", Dieter"`
   oder
   `'L''Oreal'`.
   Aber:
   `"L'Oreal"`
   oder
   `'Sag "Tschüss", Dieter'`
3. Eine Zeichenkette kann nicht über mehr als eine Zeile gehen.

Es gibt einige **vordefinierte Namen** für Sachen. Eins davon ist "dump_print". Damit wird etwas in die Console, ein Logfile oder das Debug-Output-Fenster ausgegeben.


- Beispiel:
 `42 dump_print`
Dieses erste kleine Programm wird eine 42 in die Console oder so schreiben.
2. Beispiel:
   `"Hello world" dump_print`
Das ist das allseits berühmte Hello-World-Programm in "Reni".

# Namensgebung
Beim Programmieren ist es wichtig, Dingen einen Namen zu geben. Das geht so:

    x: 157

Das Beispiel definiert ein Synonym "x" für die Zahl 157.

Es gibt zwei Sorten von Namen.

Die erste Variante besteht aus einer Folge von Buchstaben, Ziffern und dem Unterstrich (_). Sie wird **alphanumerischer Name** genannt,

Folgendes ist dabei zu beachten:

1. Diese Namen dürfen nicht mit einer Ziffer beginnen.
2. Groß- und Kleinschreibung ist wichtig.

Beispiele: `_` `a` `A` `asdf` `a12` `a_d` `FileName` `_1`
Beispiele, die keine Namen sind: `1a` `1` `1_`

Die zweite Variante besteht aus einem oder mehreren Symbolen. Sie wird **Symbol** oder **Symbolgruppe** genannt.
Es sind folgende Symbole erlaubt: `°^!²§³$%&/=?\@€*+~><|:.-`. Solche Namen werden immer aus aufeinander folgenden Symbolen gebildet. Zum Beispiel ist `*-` ein Name.

Für beide Arten von Namen ist noch folgendes zu beachten:

1. Manche Namen haben in bestimmten Situation eine vordefinierte Bedeutung. Ein Beispiel ist das bereits beschriebene dump_print.
4. Manche Namen sind reserviert. Beispiele folgen.

# Und und und...

Programme, die aus nur einer Zeile bestehen, sind zumeist nicht sehr sinnvoll. Deshalb kann man auch mehrere Sachen hintereinamder schreiben. Das geht so:

    x : 157;
    *- : "Ein Stern und ein Minus"

Hier werden zwei Synonyme definiert: das "x" für die Zahl 157 und die Symbolgruppe "\*-" für die Zeichenkette "Ein Stern und ein Minus". Die zwei einzelnen Definitionen werden durch ein Semikolon (;), ein Komma (,) oder einen Punkt (.) getrennt. Welches von dreien man verwendet, ist egal, es muß nur bei längeren solchen **Listen** immer dassselbe sein, sonst gibts einen Fehler.
Ob man einen Zeilenumbruch verwendet oder nicht, ist für die Bedeutung des Programms unerheblich. Es steigert aber unter Umständen die Lesbarkeit.

Nicht jede solche Anweisung muss einen Namen definieren:

    x : 157;
    x dump_print;
    *- : "Ein Stern und ein Minus";
    *- dump_print

Hiermit werden wieder "x" und "*-" definert und danach ihre Werte in die Konsole ausgegeben. Also: `157Ein Stern und ein Minus`. (Man beachte, dass beide Ausgaben blöderweise direkt hintereinander erfolgen. Wie das besser geht, kommt später.)

So eine Folge von Ausdrücken kann an allen Stellen verwendet werden. Beispiel:

    x: (4, 8, 15, 16, 23, 42);
    ("Die Lottozahlen lauten: "; x; "Wir gratulieren den Gewinnern.") dump_print


Damit das eindeutig wird, muß man hier Klammern setzen. Die Konsole enthält nach diesen Anweisungen: `(Die Lottozahlen lauten: , (4, 8, 15, 16, 23, 42), Wir gratulieren den Gewinnern.)`
Auch bei den Klammern ist man nicht auf eine Sorte festgelegt. Man kann, wie im Beispiel runde Klammern verwenden, aber auch eckige ([) (]) oder geschweifte ({) (}). Bei den Klammern ist es fast unerheblich, welche verwendet werden. Sie müssen lediglich zusammen passen. Das hilft, wenn es mal komplexer wird:

    AlleKanzler :
    {
    	[0, (Name: "Adenauer", Vorname: "Konrad", Start: 1949)];
    	[1, (Name: "Ehrhard", Vorname: "Ludwig", Start: 1963)];
    	[2, (Name: "Kiesinger", Vorname: {"Kurt", "Georg"}, Start: 1966)];
    	[3, (Name: "Brandt", Vorname: "Willy", Start: 1969)];
    	[4, (Name: "Schmidt", Vorname: "Helmut", Start: 1974)];
    	[5, (Name: "Kohl", Vorname: "Helmut", Start: 1982)];
    	[6, (Name: "Schröder", Vorname: "Gerhard", Start: 1998)];
    	[7, (Name: "Merkel", Vorname: "Angela", Start: 2005)];
    	[8, (Name: "Scholz", Vorname:  "Olaf", Start: 2021)];
    }

Später werden wir noch sehen, dass die verschiedenen Klammern dezente Unterschiede aufweisen. Es geht darum, ob die Listenelemente von Aussen referenziert werden können.

# Ausdrücke
Statt Zahlen oder Zeichenketten kann man auch kompliziertere Ausdrücke benutzen. Es gibt eine Menge vordefinierter Operationen, die dafür verwendet werden könnten. Später werden wir noch sehen, wie man auch selbst neue Operationen definieren kann.

Für Zahlen gibt es die Rechenoperationen Plus (+), Minus (-), Mal (*), Geteilt-durch (/) und Modulo (\\). Diese Operationen ergeben wieder eine Zahl.

Ausserdem gibt es die Vergleichsoperatoren Kleiner (<), Größer (>), Gleich (=), Kleiner-Gleich (<=), Größer-Gleich (>=) und Ungleich (<>). Diese ergeben einen booleschen Wert, der "true" oder "false" sein kann.

Für Listen gibt es den absichtlich häßlichen Operator "\_A\_T\_", mit dem man auf einzelne Elemente der Liste zugreifen kann. Das wird benötigt, wenn man auf Elemente ohne Synonym zugreifen muß. Zum Beispiel ergibt `AlleKanzler _A_T_ 2 _A_T_ 1 Name` das Ergebnis "Kiesinger". Man hätte auch - noch schlimmer - `AlleKanzler _A_T_ 2 _A_T_ 1 _A_T_ 0` schreiben können.

*Bemerkung: Der At-Operator ist normalerweise nicht freigeschaltet. Damit das Beispiel tatsächlich funktioniert, müßten noch Zugriffsrechte erweitert werden. Wie das funktioniert, wird später erklärt.*

Beispiel:

    x : 157;
    y : x * 3 - 451;
    z : (sum: x+y; diff: x-y);
    b : z sum < z diff;
    (x, y, z, b) dump_print

Es wird `(157, 20, (177, 137), false))` ausgegeben.
## Klammerung
Wenn man 3+4\*5 hinschreibt, so ist klar, dass man zuerst  4\*5 rechnet und das Ergebnis zu 3 addiert. Das ist so, weil die Priorität der Operation "Mal" höher ist als die Priorität der Operation "Plus". Möchte man es anders, so muss man Klammern verwenden: (3+4)\*5. Jetzt wird zuerst 3+4 gerechnet und das Ergebnis mit 5 multipliziert.
Prioritäten und Klammern werden auch in Reni verwendet, um aus einem "Haufen" von Namen und Symbolen ein strukturiertes Programm zu machen.
Die Prioritätstabelle von Reni sieht folgendermassen aus:

1. Listentrennzeichen Punkt
1. Listentrennzeichen Semikolon
1. Listentrennzeichen Komma
1. Der Doppelpunkt
1. Die Lambda-Symbole "@", "@!" und "@@"
1. Das Ausrufezeichen
1. then und else
1. Der Wertänderungsoperator ":="
2. Das logische Oder "|"
3. Das logische Und "&"
4. Das logische Not "~"
5. Die Vergleichsoperatoren "=" und "<>"
6. Die Vergleichsoperatoren "<", "<=", ">" und ">="
7. Die "Strichoperationen" Plus und Minus
8. Die "Punktoperationen" Mal, Geteilt-Durch und Modulo
9. Die Verkettungsoperatoren "<<" und "<<:=" sowie die Instanzoperatoren ">>" und "\_A\_T\_"
10. Alles andere

Hier sind jetzt auch schon Operatoren enthalten, die später behandelt werden.

# Funktionen

## Einfache Funktionen

Für richtige Programme unumgänglich sind **Funktionen**. Sie geben Vorschriften an und können in Ausdrücken verwendet werden.
Um eine Funktion zu definieren, werden das Lambda-Symbol "@" und eventuell das Argumentsymbol "^" verwendet. Hier ein einfaches Beispiel:

    EinsDazu : @ ^ + 1;
    EinsDazu(15) dump_print

Es wird `16` ausgegeben.

Funktionen können, wie andere Ausdrücke auch an so ziemlich allen Stellen deklariert und verwendet werden.

Beispiel:

    x : 157;
    y : x * 3 - 451;
    z : @(sum: ^ + y; diff: ^ - y);
    b : z(x) sum < z(x) diff;
    (x, y, z(x), b) dump_print

Es wird wieder `(157, 20, (177, 137), false))` ausgegeben.

## Funktionen, die wie Variablen aussehen

Betrachten wir eine spezielle Klasse von Funktionen: Solche, die keinen Parameter verwenden.

Beispiel:

    x : 10;
    y : @ x * 3;
    y() dump_print

(Es wird `30` ausgegeben.)

Im Beispiel ist y so eine Funktion. In Reni kann man die Funktion nun so vereinbaren, dass die Klammern weggelassen werden können, also eigentlich weggelassen werden müssen. Das nennt man dann **Property**:

Beispiel:

    x : 10;
    y : @! x + 3;
    y dump_print

(Es wird `13` ausgegeben.)

Man beachte, dass das Lambdasymbol nun `@!` ist und nicht nur `@`.

*Bemerkung: In einer solchen Funktion liefert die Verwendung des Argumentsymbols (`^`) einen Fehler.*

Da entsteht natürlich sofort die Frage nach der Möglichkeit, die Property auch zu setzen, also so etwas wie `y:=2` zu erlauben.
Die Antwort ist: Natürlich geht das! Man muss dann aber spezifizieren, was gemacht werden soll bei `y:=2`.

Beispiel:

    !mutable x : 10;
    y : x:= new_value - 3 @! x + 3;
    y := 2;
    (x, y) dump_print;

(Es wird `(1, 2)` ausgegeben.)

Die Wertzuweisung (`y:=2`) wird in einen besonderen Funktionsaufruf verwandelt, bei dem das Argumentsymbol (`^`) nicht definiert ist, aber statt dessen ein anderes Symbol ins Spiel kommt: `new_value`. Es enthält den Wert, der auf der rechten Seite der Wertzuweisung steht. Damit wird der Ausdruck, der vor dem Lambdasymbol steht, ausgeführt.

Im Beispiel wird da das Element `x` auf den Wert `new_value-3` gesetzt. Das Schlüsselwort `!mutable` bei der Deklaration von `x` ist erforderlich, damit das Element eine Variable wird. Genaueres später.

Eine Property kann also quasi zwei Teilfunktionen deklarieren, eine zum Setzen des Wertes ("Setter") und eine zum Bestimmen des Wertes ("Getter"). Die erstere notiert man vor dem Lambda-Symbol und die zweite danach.
Also im Beispiel ist

    x:= new_value - 3

der Setter und

    x + 3

der Getter.

Im Beispiel wird der Wert von `y` auf den Wert von `x` zurückgeführt. `y` ist immer um 3 größer als `x`. Das Beispiel mag in seiner Einfachkeit nicht sehr sinnvoll aussehen, aber derartige Anwendungen für Properties - wenngleich etwas komplizierter - gibt es beim Programmieren zuhauf.

*Bemerkung 1: Die Möglichkeit, einen Setter zu deklarieren gibt es nicht nur für Properties sondern auch für mit dem Symbol `@` deklarierten Funktionen. Das ist etwas seltsam und wird vermutlich nicht wirklich oft benötigt. Es gibt aber keinen Grund, es zu verbieten.*

*Bemerkung 2: Eine Benutzung von `new_value` in einem Getter oder einer gewöhnlichen Funktion liefert einen Fehler.*

*Bemerkung 3: Es ist auch möglich, nur den Setter zu spezifizieren. Dann kann man auf die Funktion oder Property nur mit dem Setter zugreifen.*

(leicht perverses) Beispiel:

    String: ("Value at ", ^, " will be ", new_value) dump_print @;
    String(23) := 42

(Es wird `(Value at , 23,  will be , 42)` ausgegeben.)

## Kompliziertere Funktionen

Betrachten wir das folgende Beispiel:

    Sum: @ ^x + ^y
    Sum(x:2,y:3) dump_print

Es wird `5` ausgegeben.

Das Argumentsymbol repräsentiert im Beispielaufruf den Wert `(x:2; y:3)`. In der Funktion Sum werden das `x` und das `y` des Argumentes addiert.

Zusätzliche Argumentfelder werden ignoriert. Würde man folgendes schreiben:

    Sum: @ ^x + ^y
    Sum(x:2,y:3,z:123) dump_print

würde dasselbe herauskommen.

Fehlende Argumentfelder liefern einen Fehler.

Dass das so ist, liegt an der einfachen Art wie Sum definiert ist. Man kann auch eine Parametervalidierung in der Funktion durchführen. Das erfordert aber aber Sprachkomponenten, die in einem späteren Kapitel erklärt werden (Metaprogrammierung).

Mit Hilfe des hässlichen At-Operators kann man auch Funktionen schreiben, die sogenannte Stellungsparameter haben:

    Sum: @ ^ _A_T_ 0 + ^ _A_T_ 1
    Sum(2,3) dump_print

Naja, also mir gefällt das nicht...

Vielleicht schreibt man dann besser so:

    Sum: @
    (
      x: ^ _A_T_ 0;
      y: ^ _A_T_ 1;
      return: x+y
    ) return;
    Sum(2,3) dump_print

Hier sieht man auch mal ein Beispiel für einen Block von Anweisungen mit einem Returnwert.
Der Block mit den drei Deklarationen liefert den Wert `(x:2, y:3, return:5)`. Das return nach der Klammer pickt sich daraus die 5 und das wird das Ergebnis des Funktionsaufrufes.
Man beachte, dass das Element return auch Weihnachtsmann heißen könnte (Aber return sagt natürlich besser aus, was sie tut.):

    Sum: @
    (
      x: ^ _A_T_ 0;
      y: ^ _A_T_ 1;
      Weihnachtsmann: x+y
    ) Weihnachtsmann;
    Sum(2,3) dump_print

Auch für einen solchen Fall kann (und sollte) man noch eine Parametervalidierung anfügen.

Wichtig ist auch, dass die Reihenfolge der drei Deklarationen keine Rolle spielt. Der Compiler macht das schon. Nur bei Seiteneffekten müsste man aufpassen, die gibt's aber hier nicht.

Wie das mit Seiteneffekten genau funktioniert und was dabei zu beachten ist, wird auch später erklärt.

Bei zyklischen Referenzen kommt eine Fehlermeldung.

# Compound

Wie im vorigen Text schon angedeutet, kann man Listen von Ausdrücken verwenden:

    x : 157;
    x dump_print;
    *- : "Ein Stern und ein Minus";
    *- dump_print

Eine solche Liste definiert ein zusammengesetztes Objekt (**Compound**), im Gegensatz zu einem einfachen Objekt wie einer Zahl oder einer Zeichenkette.

## Klammern und Sichtbarkeit

Wenn eine solche Liste mit einer Klammer versehen wird, so werden unter Umständen die einzelen Elemente nicht mehr von Aussen zugreifbar.
Das folgende Beispiel zeigt eine Zahl vom mathematischen Typ "komplex" unter Verwendung der runden Klammern:

    complex : (re: 2, im: 1);
    (complex re, "+", complex im, "*i") dump_print;
    pair: (23, 42);
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Die runden Klammern lassen alles zu. Es gibt keinen Fehler.

Verwenden wir nun mal eckige Klammern:

    complex : [re: 2, im 1];
    (complex re, "+", complex im, "*i") dump_print;
    pair: [23, 42];
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Die zweite Zeile wird Fehler melden: "Undefinded element 're'", sowie "Undefinded element 'im'".
Das liegt daran, dass bei der eckigen Klammer die Elementnamen nicht nach Aussen publiziert werden. Möchte man auf ein Element zugreifen, muß man es als "public" markieren (Kommt später).
Das häßliche At-Symbol ist aber erlaubt.

Aber nicht bei geschweiften Klammern:

    complex : {re: 2, im: 1};
    (complex re, "+", complex im, "*i") dump_print;
    pair: {23, 42};
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Hier werden beide dump_print-Anweisungen Fehler melden.

## Zugriffsmarkierung und Sichtbarkeit

Die Zugriffsmöglichkeiten, die die Klammern festlegen, sind nur als Vorgabe zu verstehen. Man kann sie durch **Tags** an die Bedürfnisse anpassen.
Ein Tag ist eine Markierung eines Ausdruckes und dient verschieden Zwecken.
Hier werden die Zugriffsmarkierugen ("Access tags") eingeführt.
Es gibt folgende:

- !public
- !non_public
- !positional
- !non_positional

Mit denen kann man die Zugriffsrechte explizit setzen.
Die Zugriffsmarkierung kann vor der Klammer stehen oder vor jedem einzelnen Element.
Wenn sie direkt vor einer Klammer steht, so bestimmt sie die Vorgabe der Zugriffsrechte für die direkten Elemente der Klammer.
Verschachtelte Klammern haben wieder ihre normalen Zugriffsrechte.

Ein Beispiel:

    complex : !public {re: 2, im: 1};
    (complex re, "+", complex im, "*i") dump_print;
    pair: !positional {23, 42};
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Das kompiliert!

Oder:

    complex : {!public re: 2, !public im: 1};
    (complex re, "+", complex im, "*i") dump_print;
    pair: {!positional 23, !positional 42};
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Das auch.

Man kann die Elemnte auch verstecken:

    complex : !non_public (re: 2, im 1);
    (complex re, "+", complex im, "*i") dump_print;
    pair: !non_positional (23, 42);
    (pair _A_T_ 0, "/", pair _A_T_ 1) dump_print;

Das liefert wieder die Fehlermeldungen "Undefined element" bei `complex` und `pair`.

Natürlich kann diese Tags beliebig kombinieren und so Strukturen erschaffen, die sowohl nach Aussen sichtbare als auch private Elemente haben.

*Bemerkung: Die Funktion `dump_print` ist eine Debug-Funktion und kümmert sich absolut nicht um public und positional.*

## Variable, Wertzuweisung und Typen

Mit Hilfe des Tags `!mutable` wird aus einem normalen Element eine **Variable**. Variablen können mittels der Wertzuweisung ihren Wert ändern.

    !mutable money : {!public !mutable value: 20, !public currency: "Yen"};
    money value := 10; # ok
    money curreny := "Dollar"; # Error!!!!

Hier wird eine Struktur definiert, die einen Geldbetrag darstellt. Es gibt einen Wert und eine Währung.
Der Wert hat den Tag `!mutable`, die Währung nicht.
Deshalb wird der Versuch, die Währung zu ändern, einen Kompilerfehler auslösen.
Die gesamte Struktur (`money`) muß auch als Variable erklärt werden, damit eine Änderung eines Elementes erlaubt ist.

*Bemerkung: Funktionen und Properties können nicht zu Variablen erklärt werden.*

Um eine Wertzuweisung richtig zu verstehen benötigt man ein weiteres Konzept: das eines Types.
Jeder Wert hat einen Typ. Zum Beispiel hat 20 den Typ number(6).
In unserer Deklaration hat also `money value` den Type number(6).
Die Wertzuweisung kann nur den Wert ändern. Der Typ bleibt immer gleich.
Deshalb muß in der Anweisung `money value := 10` die 10, die den Typ number(5) hat in einen Wert vom Typ number(6) konvertiert werden.
Das ist in diesem Fall relativ harmlos: es wird das höchste bit mit dem Wert 0 ergänzt.

Was passiert, wenn man zum Beispiel `money value := 1000` schreibt?
Es wird eine Kompilermeldung ausgegeben: "Invalid Conversion".
Die Variable `money value` muß groß genug definiert werden:

    !mutable money : {!public !mutable value: 1000000000000, !public currency: "Yen"};
    money value := 10; # ok
    money value := 1000; # ok

Man kann auch einen Typ direkt festlegen. Das erfordert etwas mehr Wissen über Reni. Hier zum "Schnuppern" mal zwei Varianten:

    !mutable money : {!public !mutable value: 1000000000000 type instance(10), !public currency: "Yen"};

oder

    !mutable money : {!public !mutable value: system MaxNumber64 type instance(10), !public currency: "Yen"};

Die Idee ist, dass man den Wert mit dem instance-Operator anlegt. Dabei steht vorn der Typ und in der Klammer der Wert.

Den Typ erhält man, indem auf einen Wert der type-Suffix angewendet wird.

`system MaxNumber64` ist ein vordefinierter Wert, der die größte Zahl mit 64 Bit repräsentiert.
Dafür benötigt man jedoch die Standardlibrary.

Das waren jetzt eine Menge neuer Konzepte. Diese werden nach und nach in späteren Kapiteln erläutert.

# Vordefinierte Typen

## Nichts

Der einfachste Typ ist das Nichts oder **void**. Es gibt wahrscheinlich keinen Wert dieses Typs. Jedenfall hat noch keiner einen Wert gesehen. Egal auf welcher Maschine, mit welchem Kompiler, der void-Typ braucht keinerlei Speicherplatz.
Nur wenige Ausdrücke sind vom Typ void: Eine leere Klammer, eine Wertzuweisung und ein halber bedingter Ausdruck (siehe Bedingte Ausdrücke).

Es gibt aber auch andere Ausdrücke, die keinen Speicher benötigen: Typen und Funktionen. Da kommen wir später noch drauf zu sprechen.

## Bits

Der zweiteinfachste Typ ist das **Bit**. Es kann **false** oder **true** sein.
Bits werden haupsächlich in bedingten Ausdrücken und logischen Operationen benutzt.

Ein Ausdruck der Form

    <Bedingung> then <Folge> else <Alternative>

ist ein **bedingter Ausdruck**. `Bedingung`, `Folge` und `Alternative` sind wieder Ausdrücke.
`Bedingung` muß einen Typ haben, der nach `bit` konvertierbar ist.
`Folge` und `Alternative` müssen in einen gemeinsamen Typ konvertierbar sein. Dieser ist der Wert des bedingten Ausdrucks.

Ein Ausdruck der Form

    <Bedingung> then <Folge>

ist ein **halber bedingter Ausdruck**. `Bedingung`, `Folge` sind wieder Ausdrücke.
`Folge` muss hier nach `void` konvertierbar sein.
Der Wert eines halben bedingten Ausdrucks ist immer `void`.

Operationen, die ein Bit als Ergebnis liefern, werden **logische Operationen** genannt.
Die Vergleichsoperationen sind Beispiele dafür.
Es gibt in der Basissprache keine Implementierung von `|` und `&`. Dafür benutzt man verschachtelte bedingte Ausdrücke.
Das logische Oder sowie das logische Und werden in der Standardlibrary bereitgestellt.
Um sie als Funktionen zu schreiben, benötigt man Sprachmittel, welche später dargestellt werden (Pseudomember und Makrofunktionen).

Für den Moment genügt es, sich folgende Funktionsdefinitionen vorzustellen:

    & : @
    {
        left: ^ _A_T_ 0;
        right:^ _A_T_ 1;
        return: left then right else false
    } return;

    | : @
    {
        left: ^ _A_T_ 0;
        right:^ _A_T_ 1;
        return: left then true else right
    } return;


## Ganze Zahlen

Folgen von Ziffern 0-9 - eventuell angeführt von einem Vorzeichen - werden als ganze Zahlen bezeichnet.
Die Zahlen werden als Bitfolgen dargestellt. Für Negative Zahlen wird das sogennannte Zweiercomplement verwendet.
Die Frage ist, wieviel Bits hat eine Zahl?

Jede Ganze Zahl hat in Reni den Typ number(\<n\>), wobei n die Anzahl der Bits angibt.
Wenn man eine Zahl hinschreibt, so bekommt sie vom Kompiler einen Typ zugewiesen. Die Anzahl der Bits folgt aus der Größe der Zahl.

Beispiele:

Positive Zahlen haben immer das erste Bit auf 0 gesetzt:

<table>
  <thead>
    <tr>
      <th>Zahl</th>
      <th>Bitfolge</th>
      <th>Länge</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0</td>
      <td>1</td>
    </tr>
    <tr>
      <td>1</td>
      <td>01</td>
      <td>2</td>
    </tr>
    <tr>
      <td>2</td>
      <td>010</td>
      <td>3</td>
    </tr>
    <tr>
      <td>3</td>
      <td>011</td>
      <td>3</td>
    </tr>
    <tr>
      <td>4</td>
      <td>0100</td>
      <td>4</td>
    </tr>
  </tbody>
</table>

Negative Zahlen haben immer das erste Bit auf 1 gesetzt:

<table>
  <thead>
    <tr>
      <th>Zahl</th>
      <th>Bitfolge</th>
      <th>Länge</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>-1</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <td>-2</td>
      <td>10</td>
      <td>2</td>
    </tr>
    <tr>
      <td>-3</td>
      <td>101</td>
      <td>3</td>
    </tr>
    <tr>
      <td>-4</td>
      <td>100</td>
      <td>4</td>
    </tr>
  </tbody>
</table>

Diese Methode hat den Vorteil, dass man bei positiven Zahlen beliebig viele Nullen und bei negativen Zahlen beliebig viele Einsen an den höchsten Stellen hinzufügen kann.
Das nennt man Vorzeichenexpansion und erleichtert die Konvertiertung ungemein.

<table>
  <thead>
    <tr>
      <th>Zahl</th>
      <th>Bitfolge</th>
      <th>Länge</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0</td>
      <td>1</td>
    </tr>
    <tr>
      <td>0</td>
      <td>00</td>
      <td>2</td>
    </tr>
    <tr>
      <td>0</td>
      <td>000</td>
      <td>3</td>
    </tr>
    <tr>
      <td>0</td>
      <td>0...0</td>
      <td></td>
    </tr>
    <tr>
      <td>1</td>
      <td>01</td>
      <td>2</td>
    </tr>
    <tr>
      <td>1</td>
      <td>001</td>
      <td>3</td>
    </tr>
    <tr>
      <td>1</td>
      <td>0001</td>
      <td>4</td>
    </tr>
    <tr>
      <td>1</td>
      <td>0...01</td>
      <td></td>
    </tr>
    <tr>
      <td>-1</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <td>-1</td>
      <td>11</td>
      <td>2</td>
    </tr>
    <tr>
      <td>-1</td>
      <td>111</td>
      <td>3</td>
    </tr>
    <tr>
      <td>-1</td>
      <td>1...1</td>
      <td></td>
    </tr>
  </tbody>
</table>

Wenn man jetzt mit Zahlen rechnet, dann wird der Typ des Ergebnisses aus den Typen der Operanden und der Operation nach folgenden Regeln bestimmt:

<table>
  <thead>
    <tr>
      <th>Operation</th>
      <th>Länge der Operanden</th>
      <th>Länge des Ergebnisses</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>+</td>
      <td>m, n</td>
      <td>max(m,n)+1</td>
    </tr>
    <tr>
      <td>-</td>
      <td>m, n</td>
      <td>max(m,n)+1</td>
    </tr>
    <tr>
      <td>*</td>
      <td>m, n</td>
      <td>m + n + 1</td>
    </tr>
    <tr>
      <td>/</td>
      <td>m, n</td>
      <td>max(0, m - n) + 2</td>
    </tr>
    <tr>
      <td>+ (Vorzeichen)</td>
      <td>m</td>
      <td>m</td>
    </tr>
    <tr>
      <td>- (Vorzeichen)</td>
      <td>m</td>
      <td>m+1</td>
    </tr>
  </tbody>
</table>

Man beachte, dass die Werte dabei keine Rolle spielen. Die Regeln sollen sicher stellen, dass die Operationen keinen Überlauf erzeugen - egal welche Werte die Operanden haben.

Das sieht sehr einfach aus und man kann kaum glauben, dass das immer so funktioniert.
Das tut es auch nur solange, bis Variablen ins Spiel kommen. Und dabei ist die Wertzuweisung der Spielverderber.

Beispiel:

    !mutable value : 5; # Typ ist bit*4
    value := value+1; # Fehler "Invalid Conversion"

Nach den Regeln hat `value+1` den Typ number(5), da value number(4) und 1 number(2) ist, und wir es mit einer Addition zu tun haben. Damit würde die Wertzuweisung eine Konvertierung erfordern, die möglicherweise den Wert verfälscht. Man nennt das auch Überlauf.

In Reni wird bei dieser Schreibweise garnicht gecheckt, ob es wirklich einen Überlauf gäbe.

Man kann auch sagen, "Ich weiss, was ich tue, mach einfach und beschwer dich nicht!". Das heißt in Reni **enable_cut**:

    !mutable value : 5; # Typ ist bit*4
    value := (value+1) enable_cut;

Dann sagt man dem Kompiler, dass Abschneiden hier kein Problem ist. Das kompiliert dann so. Aber spätestens nach zwei weiteren Erhöhungen von value ist das Geld futsch bzw. zu Schulden geworden. Denn auch hier wird nicht gecheckt ob ein Überlauf stattfindet.
Wenn man das will, muß man selbst einen Test programmieren.

*Bemerkung für Experten: Die interne Darstellung der Zahlen kann auch mehr Bits haben als Anzahl der Bits des Typs. Vermutlich wird da immer auf ganze Byte oder Machschinenwortlänge aufgerundet. Das hängt vom Kompiler ab.*

## Binär-, Oktal- und Hexadezimalzahlen

Die Zahlen werden, wie beschrieben im Dezimalsystem notiert. Was aber wenn man ein anderes Zahlensystem benötigt?
Kein Problem, solange die Basis des Zahlensystems nicht größer als 36 ist.
Das wird ermöglicht durch den Operator **to_number_of_base**.

    binary: '1110' to_number_of_base 2,
    octal: '16' to_number_of_base 8,
    hexadecimal: 'e' to_number_of_base 16,

Der Wert ist immer 14.

Der String vor dem Operator kann Ziffern und Buchstaben enthalten. Es gehen nur die 26 Buchstaben des lateinischen Alphabets.

*Bemerkung: Die Vorzeichenregelung ist nicht geändert. Die Werte von to_number_of_base sind immer positiv. Deshalb ist der Wert des Objekts `binary` auch 14 und nicht -2.*

## Festkommazahlen, Gleitkommazahlen

_Noch nicht definiert. Vielleicht wird es so:_

Festkommazahlen haben den Typ fixed(\<bits,fractional_bits\>). Gleitkommazahlen haben den Typ float(\<bits,exponent_bits\>). Zum Erzeugen gibt es die Operatoren **to_fixed** und **to_float**

    fixed1: "1" to_fixed(10,5),
    float1: "1" to_float(64,8),
    fixedPi: "3.141592653589793238462643383279" to_fixed(10,5),
    floatPi: "3.141592653589793238462643383279" to_float(64,8)

Die Arithmetik hat dann auch ähnliche Regeln für die Genauigkeit.

_Das geht alles nicht so richtig, weil es eine viel zu starke Maschinenabhängikeit gibt.
Am besten wäre es, diese Zahlen würden von Reni nicht definiert. Die Implementierung erfolgt komplett in Bilbliotheken.
Um die Rechenoperationen performant zu gestalten, 
muß man diese Bibliotheken irgendwie mit auf den Zielprozessor zugeschnittenen Maschinenbefehlen versehen. 
Wie genau das gehen kann, ist noch mir nicht klar. Das ist vermutlich ziemliche Rocketscience.
Vielleicht wird es über Mods gelöst. Mit Mods wird man den Compiler erweitern können_

## Arrays

Eine (endliche) Folge von Werten gleichen Typs wird als **Array** bezeichnet.
Arrays haben einen Typ, der auf der Basis eines anderen Typs erstellt wird - der Typ, den die Elemente des Arrays haben.
Ein Array kann man folgendermassen definieren:

    arrayOfNumbers: 5 type * 10 instance()

Das wären 10 Elemente vom Typ number(4). Oder die Typbezeichnung wäre number(4)\*10.
Dieses Array kann man aber für nichts verwenden, da es standardmäßig schreibgeschützt ist.
Um es schreiben zu können muß man wieder mutable verwenden. Diesmal aber eine spezielle Version für Arrays:

    arrayOfNumbers: (5 type * 10) mutable instance()

Jetzt kann man eine Wertzuweisung verwenden, um die Positionen des Array zu setzen:

    arrayOfNumbers: (5 type * 10) mutable instance();
    arrayOfNumbers(0) := 6;

Damit wird das vorderste Element des Arrays auf 6 gesetzt.
Man sieht, die Zählung fängt bei 0 an.
Das Setzen liefert keinen Conversion-Error, da 5 und 6 zufällig die gleiche Anzahl Bits brauchen.

    arrayOfNumbers: (5 type * 10) mutable instance();
    arrayOfNumbers(0) := 8; Fehler "Invalid Conversion"

würde einen Fehler melden.

Auch die folgenden beiden Anweisungen funktionieren nicht:

    arrayOfNumbers: (5 type * 10) mutable instance();
    arrayOfNumbers(-1) := 6; # Fehler: Index out of range
    arrayOfNumbers(10) := 6; # Fehler: Index out of range

Der Fehler ist "Index out of range". Das funktioniert, weil die Arraygröße zur Kompilerzeit bekannt ist.

Das wirft jetzt natürlich eine andere Frage auf: Gibt es auch Arrays mit zur Laufzeit bestimmbarer Größe? Die Antwort ist Jein. Aber das erfordert noch Zutaten, die erst später behandelt werden (Referenzen und Speicherverwaltung).
Aber seid unbesorgt. Es gibt eine Lösung. Nur nicht mit Arrays direkt.

Es gibt noch andere Formen, wie man ein Array anlegen kann.

    arrayOfNumbers: (55 type * 10) mutable instance(@ ^);

Der Instanzoperator erhält eine Funktion als Argument. Diese wird zum Initialisieren für jedes Element mit seinem Index aufgerufen. Der Typ des Indexparameters ist in diesem Fall `9 type`.
Die Function `@ ^` wird so kompliliert, dass sie für alle Indizees einen Wert vom Typ `9 type` liefert, auch für Indizees kleiner als 9.
Deshalb würde ein Elementtyp von `5 type` hier Fehlermeldungen auslösen. Denn die Instanzerzeugefunktion muß kompatible Werte erzeugen.

Oder:

    arrayOfNumbers: <<5 <<6;

Das legt ein Array mit zwei 4-Bitzahlen 5 und 6 an.
Hat man zwei Arrays A und B, so kann man sie zusammenbauen:

    C: A << B;

Die Elementtypen von A und B müssen irgendwie kompatibel sein. C ist dann ein Array mit `A count + B count` Elementen, dieses gemeinsamen Typs.

Wenn eines der beiden Arrays mutable ist, so ist das zusammengesetzte Array auch mutable.
Beim Zusammenbau kann man mit einem speziellen Zusammenbauoperator mutable erzeugen:

    C: A <<:= B;

`<<:=` ist mit vier Zeichen der wohl längste Operator aller Zeiten.
Soweit Arrays.

Nun ratet mal, was ein **String** ist?
Na auch ein Array. Naja aber kein gewöhnliches Array.
Ein Array hat außer mutable noch eine andere Option: **text_item**. Die besagt folgendes:
Wenn es ein Bit-Array ist, legt text_item fest, dass es sich bei dem Bitarray um ein druckbares (oder lesbares) Zeichen handelt. Wenn es ein Array von druckbaren Zeichen ist, bestimmt text_item, dass das ein String ist.
Damit kann man Stringtypen mit beliebig großen Zeichen definieren:

    twoByteUnicodeStringLength20: ((false type * 16) text_item) * 20 instance();

Das mag umständlich erscheinen. Ist es auch, aber wann braucht man das schon. Einmal in der Standard-Library.

Naja, und natürlich wäre eine variable Länge auch ganz toll. Variable Länge für Strings gibts dann auch, wenn variable Arrays behandelt werden (Referenzen und Speicherverwaltung). Ist vollkommen dasselbe.

# Objektorientierung

Reden wir über Objektorientierung.
Objekte sind die Grundbestandteile der Sprache.
Das Programm wird gebildet indem Objekte durch Operationen verknüpft werden.
Die Operationen sind im Wesentlichen Eigenschaften der Objekte.
Das ist nicht ganz präzise. Eigentlich ist es so: Die Objekte haben einen Typ und dieser hat die Operationen als Eigenschaften.
Beispielsweise ist 10 ein Objekt vom Typ number(5). Der Typ number(5) stellt zum Beispiel die Operationen Plus, Minus, Mal und Geteilt bereit.
Im vorigen Kapitel wurden einige Typen vorgestellt.
Diese haben die Besonderheit, dass die Eigenschaften vorgegeben sind.
Objektorientierung bedeutet aber üblicherweise, dass man eigene Typen erstellen kann, mit eigenen Eigenschaften.
Die Basis dafür sind die bereits besprochenen Compounds.
Hier nochmal zu Erinnerung:

    !mutable money : {!public !mutable value: 20, !public currency: "Yen"};

Die Variable money ist ein Objekt vom Typ compound(!public !mutable value: 20, !public currency: "Yen").
Solche Typen nennen wir manchmal auch Klassen, analog der gängigen Terminologie.
Sehr oft kommen solche Definitionen innerhalb einer Funktion vor. Man will ja schliesslich nicht nur ein Objekt eines Typs haben.

    CreateMoneyValue : @ {!public !mutable value: ^ _A_T_ 0, !public currency: ^ _A_T_ 1};
    !mutable money : CreateMoneyValue(20,"Yen");

Was da beim Typ in der Klammer steht entspricht ziemlich genau die Deklaration der Variablen money.
Dieses Objekt hat genau die Eigenschaften, die wir ihm in der Deklaration verliehen haben.
Man sagt auch, "die Eigenschafen sind gekapselt" (**Kapselung**).
Das bedeutet, die Eigenschaften "value" und "currency" haben nur für Objekte dieses Typs diese Bedeutung.
Man kann diese Eigenschaften in einer anderen "Kapsel" - d. h. in einem anderen Typ - deklarieren, mit einer völlig anderen Bedeutung.
Weil man aber immer sowas schreibt wie `money value` oder `MountainSize value` weiß man auch immer, welche Bedeutung gemeint ist.
Das nennt man **Polymorphie**.
Hätte man diese Feature nicht, würde es vielleicht so aussehen `MoneyValue(value)` bzw. `HeightValue(MountainSize)`.
Man müsste also die Namen der Eigenschaften so wählen, dass sie progammweit eindeutig sind .
Ein Unterfangen, das offensichtlich nur bei kleinen Programmen halbwegs funktioniert.

*Bemerkung: Polymorphie hat noch eine andere Seite. Funktionen können sich unterschiedlich verhalten, in Abhängigkeit vom Typ der beim Aufruf verwendeten Argumente. Das gehört nicht direkt zur Objektorientierung. Es wird später noch genauer behandelt.*

In richtigen Anwendungen passiert es sehr häufig, dass Klassen entstehen, die sehr groß bis riesig sind.
Ich will versuchen, das an am Beispiel einer Kundenverwaltung zu illustrieren
Unser obiges Beispiel benötigt noch Arithmetik, Währungsumrechnung, nutzerfreundliche Darstellung unter verschiedenen Bedingungen, und und und.
Um dies zu managen, ist es unter Umständen hilfreich, die Klasse in Aspekte aufzuteilen. Aspekte sind natürlich auch wieder Klassen.



Die dritte wichtige Eigenschaft einer objektorientierten Programmiersprache ist **Vererbung**.


## Mix-ins

Ein **Mix-in** ist die Möglichkeit das Verhalten eines Objektes durch ein anderes oder mehrere andere zu erweiteren.
