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
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/3.Interpreter-2.png?raw=true" />
</p>

### Zastosowanie
Omawiany wzorzec projektowy można wykorzystać w sytuacjach, gdy zdania, zapisane w pewnym interpretowalnym języku, mogą być reprezentowane jako drzewa składniowe oraz istnieje prosta gramatyka opisująca ten język. Jednakże brak doświadczenia programisty może utrudniać rozpoznanie, czy dany przypadek wymaga zastosowania tego wzorca. Według Jamesa Williama Coopera są trzy przypadki, kiedy wzorzec ten jest pomocny:

1. Użytkownik tworzy różnego rodzaju zapytania o różne dane i wzorzec Interpreter pomoże tutaj w przetworzeniu tych zapytań i poleceń.
2. Program musi dokonać obliczeń na podstawie wyrażeń algebraicznych, zapisów funkcji lub równań. Wówczas wzorzec Interpreter spełni swoje zadanie przetwarzając tekst na modele matematyczne.
3. Program generujący zmieniające się dane w różnej kolejności i ilości, tzw. generatory raportów. Wzorzec Interpreter pozwoli na dowolną manipulację danymi, aby otrzymać żądany raport.

Do przykładowych zastosowań tego wzorca należy interpretacja rzymskiego systemu liczbowego, interpretacja wyrażeń zapisanych w odwrotnej notacji polskiej oraz sprawdzanie poprawności pewnych reguł. Stosowany jest także w kompilatorach (np. kompilatorze języka Smalltalk).

### Zalety i wady
**Zalety:**
* Modyfikowanie gotowej gramatyki jest stosunkowo proste - wystarczy utworzyć nowe klasy, ktore będą reprezentowały nowe produkcje. Przedstawianie każdej reguły gramatyki w klasie sprawia, że jest prosty w implementacji. W przypadku "oskryptowania" wielu elementow działania systemu unika się długiego procesu rekompilacji czy restartu systemu.

**Wady:**
* Jest niepraktyczny jeśli gramatyka składa się z więcej niż kilku produkcji (wzrasta wtedy liczebność klas)

### Podobne wzorce
* Wzorzec Strategia podobnie jak Interpreter wykorzystuje klasę kontekstową. Również tam stosuje się abstrakcyjną metodę, aby przełączać za pomocą kontekstu jej konkretne implementacje. Interpreter stosuje tą zasadę z tą różnicą, że kontekst nie jest aktywny i nie steruje implementacjami, ale jest biernym odbiorcą przechowującym dane (najczęściej w stosie).