# Stan
Stan to behawioralny wzorzec projektowy pozwalający obiektowi zmienić swoje zachowanie gdy zmieni się jego stan wewnętrzny. Wygląda to tak, jakby obiekt zmienił swoją klasę.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/9.State-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/czynnościowe/9.State-2.png?raw=true" />
</p>

### Zastosowanie
**Stosuj wzorzec Stan gdy masz do czynienia z obiektem którego zachowanie jest zależne od jego stanu, liczba możliwych stanów jest wielka, a kod specyficzny dla danego stanu często ulega zmianom.**

Wzorzec proponuje ekstrakcję całego kodu właściwego poszczególnym stanom do zestawu osobnych klas. W wyniku tego można będzie dodawać nowe stany lub zmieniać istniejące niezależnie od siebie, zmniejszając koszty utrzymania.

**Stosuj ten wzorzec gdy masz klasę zaśmieconą rozbudowanymi instrukcjami warunkowymi zmieniającymi zachowanie klasy zależnie od wartości jej pól.**

Wzorzec Stan pozwala wyekstrahować rozgałęzienia tych instrukcji warunkowych do metod które znajdą się w klasach reprezentujących poszczególne stany. W ten sposób uprzątnąć można przy okazji tymczasowe pola i metody pomocnicze związane z kodem odnoszącym się do stanów.

**Wzorzec Stan pomaga poradzić sobie z dużą ilością kodu który się powtarza w wielu stanach i przejściach między stanami automatu skończonego, bazującego na instrukcjach warunkowych.**

Wzorzec Stan pozwala komponować hierarchie klas stanów i zmniejszyć ilość powtórzeń kodu poprzez ekstrakcję wspólnego kodu do abstrakcyjnych klas bazowych.

### Zalety i wady
**Zalety:**
* Zasada pojedynczej odpowiedzialności. Zorganizuj kod związany z konkretnymi stanami w osobne klasy.
* Zasada otwarte/zamknięte. Można wprowadzać nowe stany bez zmiany istniejących klas stanu lub kontekstu.
* Upraszcza kod kontekstu eliminując obszerne instrukcje warunkowe automatu skończonego.

**Wady:**
* Zastosowanie tego wzorca może być przesadą jeśli mamy do czynienia zaledwie z kilkoma stanami i rzadkimi zmianami.

### Powiązania z innymi wzorcami
* Most, Stan, Strategia (i w pewnym stopniu Adapter) mają podobną strukturę. Wszystkie oparte są na kompozycji, co oznacza delegowanie zadań innym obiektom. Jednak każdy z tych wzorców rozwiązuje inne problemy. Wzorzec nie jest bowiem tylko receptą na ustrukturyzowanie kodu w pewien sposób, lecz także informacją dla innych deweloperów o charakterze rozwiązywanego problemu.
* Stan można uważać za rozszerzenie Strategii. Oba wzorce oparte są o kompozycję: zmieniają zachowanie kontekstu przez delegowanie części zadań obiektom pomocniczym. Strategia czyni te obiekty całkowicie niezależnymi i nieświadomymi siebie nawzajem. Jednakże Stan nie ogranicza zależności pomiędzy konkretnymi stanami i pozwala im zmieniać stan kontekstu według uznania.