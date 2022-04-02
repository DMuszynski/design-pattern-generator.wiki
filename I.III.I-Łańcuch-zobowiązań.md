# Łańcuch zobowiązań
Łańcuch zobowiązań jest behawioralnym wzorcem projektowym, który pozwala przekazywać żądania wzdłuż łańcucha obiektów obsługujących. Otrzymawszy żądanie, każdy z obiektów obsługujących decyduje o przetworzeniu żądania lub przekazaniu go do kolejnego obiektu obsługującego w łańcuchu.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/1.Chain-Of-Responsibility-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/1.Chain-Of-Responsibility-2.png?raw=true" />
</p>

### Zastosowanie
**Stosuj wzorzec Łańcuch zobowiązań gdy twój program ma obsługiwać różne rodzaje żądań na różne sposoby, ale dokładne typy żądań i ich sekwencji nie są wcześniej znane.**

Wzorzec pozwala połączyć wiele obiektów obsługujących w jeden łańcuch i otrzymawszy żądanie “odpytać” każde ogniwo czy jest w stanie je obsłużyć. W ten sposób wszystkie obiekty obsługujące mają okazję przetworzyć żądanie.

**Stosuj ten wzorzec gdy istotne jest uruchomienie wielu obiektów obsługujących w pewnej kolejności.**

Skoro można połączyć obiekty obsługujące w dowolnej kolejności, wszystkie żądania przejdą przez łańcuch w takim porządku, jaki zaplanowano.

**Łańcuch zobowiązań pozwala ustawić obiekty obsługujące i ich kolejność w czasie działania programu.**

Jeśli eksponujesz w klasie obsługującej metodę setter, ustawiające pole przechowujące odniesienie, będzie można wstawiać, usuwać lub zmieniać kolejność ogniw łańcucha dynamicznie.

### Zalety i wady
**Zalety:**
* Można ustalać porządek obsługi żądania.
* Zasada pojedynczej odpowiedzialności. Można rozprzęgnąć klasy wywołujące działania klas od klas wykonujących działania.
* Zasada otwarte/zamknięte. Można wprowadzać do programu nowe obiekty obsługujące bez psucia istniejącego kodu klienta. 

**Wady:**
* Niektóre żądania mogą wcale nie zostać obsłużone.

### Powiązania z innymi wzorcami
* Wzorce Łańcuch zobowiązań, Polecenie, Mediator i Obserwator dotyczą różnych sposobów na łączenie nadawców z odbiorcami żądań:
> * Łańcuch zobowiązań przekazuje żądanie sekwencyjnie wzdłuż dynamicznego łańcucha potencjalnych odbiorców, aż któryś z nich je obsłuży.
> * Polecenie pozwala nawiązywać jednokierunkowe połączenia pomiędzy nadawcami i odbiorcami.
> * Mediator eliminuje bezpośrednie połączenia pomiędzy nadawcami a odbiorcami, zmuszając ich do komunikacji za pośrednictwem obiektu mediator.
> * Obserwator pozwala odbiorcom dynamicznie zasubskrybować się i zrezygnować z subskrypcji żądań.

* Łańcuch zobowiązań często stosuje się w połączeniu z Kompozytem. W takim przypadku, gdy komponent-liść otrzymuje żądanie, może je przekazać poprzez łańcuch nadrzędnych komponentów aż do korzenia drzewa obiektów.

* Obsługujący w Łańcuchu zobowiązań mogą być zaimplementowani jako Polecenia. Można wówczas wykonać wiele różnych działań reprezentowanych jako żądania na tym samym obiekcie-kontekście.

> Istnieje jednak jeszcze jedno podejście, według którego samo żądanie jest obiektem Polecenie. W takim przypadku możesz wykonać to samo działanie na łańcuchu różnych kontekstów.

* Łańcuch zobowiązań i Dekorator mają bardzo podobne struktury klas. Oba wzorce bazują na rekursywnej kompozycji w celu przekazania obowiązku wykonania przez ciąg obiektów. Istnieją jednak kluczowe różnice.

> Obsługujący Łańcucha zobowiązań mogą wykonywać działania niezależnie od siebie. Mogą również zatrzymać dalsze przekazywanie żądania na dowolnym etapie. Z drugiej strony, różne Dekoratory mogą rozszerzać obowiązki obiektu zachowując zgodność z interfejsem bazowym. Dodatkowo, dekoratory nie mają możliwości przerwania przepływu żądania.