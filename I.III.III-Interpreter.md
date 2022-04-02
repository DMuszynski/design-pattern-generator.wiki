# Interpreter
Wzorzec Interpreter używamy do reprezentowania gramatyki języka.
Wiele narzędzi używa tego wzorca podczas analizowania różnych aspektów gramatyki.

### Problem
Mamy do zinterpretowania gramatykę, może to być notacja muzyczna
lub równania matematyczne, lub nawet w inny język.
Kompilatory używają wzorca Interpreter często by analizować kod źródłowy.
Na przykład kompilator javy interpretuje kod źródłowy do kodu bitowego.
Interpretor to tłumacz, translator.
Google translator to drugi przykład wzorca interpreter.

### Rozwiązanie
Implentujemy abstrakcyjne wyrażenie (expression) do wykonania operacji.
Ta operacja to metoda do interpretacji.
Wyrażenie jest podzielone na wyrażenie końcowe (terminal expression) które jest liściem drzewa,
lub po prostu nie zawiera innego wyrażenia oraz wyrażenia, które nie są końcowe
tzn. złożone z co najmniej jednego, które jest wykonane rekursywnie dopóki będzie końcowe.
Tworzymy jedną klasę per role.


## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/kreacyjne/1.Builder-2.png?raw=true" />
</p>

### Zastosowanie

### Zalety i wady
**Zalety:**
* Modyfikowanie gotowej gramatyki jest stosunkowo proste - wystarczy utworzyć nowe klasy, ktore będą reprezentowały nowe produkcje. Przedstawianie każdej reguły gramatyki w klasie sprawia, że jest prosty w implementacji. W przypadku "oskryptowania" wielu elementow działania systemu unika się długiego procesu rekompilacji czy restartu systemu.

**Wady:**
* Jest niepraktyczny jeśli gramatyka składa się z więcej niż kilku produkcji (wzrasta wtedy liczebność klas)