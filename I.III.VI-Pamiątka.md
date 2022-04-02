# Pamiątka
Pamiątka to behawioralny wzorzec projektowy pozwalający zapisywać i przywracać wcześniejszy stan obiektu bez ujawniania szczegółów jego implementacji.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/6.Memento-1.png?raw=true" />
</p>

## Struktura
**Implementacja w oparciu o zagnieżdżone klasy**
Klasyczna implementacja wzorca polega na zagnieżdżaniu klas, które jest możliwe w wielu popularnych językach programowania (jak C++, C# i Java).

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/6.Memento-2.png?raw=true" />
</p>

**Implementacja na podstawie interfejsu pośredniego**
Istnieje alternatywna implementacja, odpowiednia w przypadku języków programowania które nie wspierają zagnieżdżania klas (mówię o tobie, PHP!).

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/6.Memento-2.png?raw=true" />
</p>

### Zastosowanie
**Stosuj wzorzec Pamiątka gdy chcesz tworzyć migawki stanu obiektu i móc przywracać poprzedni jego stan.**

Wzorzec Pamiątka pozwala tworzyć pełne kopie stanu obiektu, wraz z jego danymi prywatnymi i przechowywać je poza obiektem. Chociaż większość kojarzy ten wzorzec z przypadkiem użycia “cofnij”, to jest on również nieodzowny w przypadku transakcji (np. gdy chcesz cofnąć wykonywane działanie w razie pojawienia się błędu).

**Stosuj ten wzorzec gdy bezpośredni dostęp do pól/getterów/setterów obiektu psuje hermetyzację.**

Pamiątka czyni obiekt odpowiedzialnym za tworzenie migawek swojego stanu. Żaden inny obiekt nie ma prawa odczytać migawki, co zabezpiecza stan pierwotnego obiektu.

### Zalety i wady
**Zalety:**
* Można tworzyć migawki stanu obiektów bez naruszania ich hermetyzacji.
* Można uprościć kod źródła, pozwalając zarządcy śledzić historię stanu źródła.

**Wady:**
* Aplikacja może wymagać dużej ilości pamięci RAM jeśli klienci zbyt często będą tworzyć pamiątki.
* Zarządcy powinni śledzić cykl życia źródła, aby być w stanie kasować zbędne pamiątki.
* Większość dynamicznych języków programowania, jak PHP, Python i JavaScript nie daje gwarancji niezmienialności stanu pamiątki.

### Powiązania z innymi wzorcami
* Można stosować Polecenie i Pamiątkę jednocześnie — implementując funkcjonalność “cofnij”. W takim przypadku, polecenia są odpowiedzialne za wykonywanie różnych działań na obiekcie docelowym, zaś pamiątki służą zapamiętaniu stanu obiektu tuż przed wykonaniem polecenia.
* Można zastosować Pamiątkę wraz z Iteratorem by zapisać bieżący stan iteracji, co pozwoli w razie potrzeby do niego powrócić.
* Czasem Prototyp może być prostszą alternatywą dla Pamiątki. Jest to możliwe jeśli obiekt, którego stan chcesz przechować w historii, jest w miarę nieskomplikowany. Obiekt taki nie powinien też mieć powiązań z zewnętrznymi zasobami, albo muszą one być łatwe do ponownego nawiązania.