# Most
Most jest strukturalnym wzorcem projektowym pozwalającym na rozdzielenie dużej klasy lub zestawu spokrewnionych klas na dwie hierarchie — abstrakcję oraz implementację. Nad obiema można wówczas pracować niezależnie.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/5.Bridge-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/5.Bridge-2.png?raw=true" />
</p>

### Zastosowanie
**Stosuj wzorzec Most gdy chcesz rozdzielić i przeorganizować monolityczną klasę posiadającą wiele wariantów takiej samej funkcjonalności (na przykład, jeśli klasa ma współpracować z wieloma serwerami bazodanowymi).**

Im większa staje się klasa, tym ciężej zrozumieć jej działanie, a dodawanie kolejnych zmian staje się coraz bardziej czasochłonne. Zmiana jednego wariantu funkcjonalności może wymagać dokonania zmian na przestrzeni całej klasy, a to z kolei wiąże się z wprowadzaniem błędów lub przegapieniem jakichś krytycznych efektów ubocznych.

Wzorzec Most pozwala rozdzielić monolityczną klasę w wiele hierarchii klas. Możemy wówczas zmieniać klasy w jednej z hierarchii niezależnie od klas w drugiej. Podejście to upraszcza utrzymanie kodu i pozwala zminimalizować ryzyko zepsucia istniejącego kodu.

**Użyj tego wzorca gdy chcesz rozszerzyć klasę na kilku niezależnych płaszczyznach.**

Most proponuje ekstrakcję osobnej hierarchii klas dla każdej z takich płaszczyzn rozbudowy. Pierwotna klasa deleguje pracę obiektom należącym do tych hierarchii zamiast wykonywać ją sama.

**Most pozwala spełnić wymóg możliwości wyboru implementacji w trakcie działania programu.**

Chociaż jest to opcjonalne, Most umożliwia zamianę obiektu implementacji znajdującego się w abstrakcji. Jest to tak proste, jak przypisanie polu klasy nowej wartości.

Tak przy okazji, ostatnia cecha Mostu jest głównym powodem, dla którego wiele ludzi myli Most ze wzorcem Strategia. Pamiętaj, że wzorzec to więcej niż pewien sposób strukturyzowania klas. Może bowiem też sugerować pewien zamiar i wskazać rozwiązanie jakiegoś problemu.

### Zalety i wady
**Zalety:**
* Możesz tworzyć niezależne od platformy klasy i aplikacje.
* Kod klienta działa na wyższym poziomie abstrakcji. Nie musi mieć do czynienia ze szczegółami platformy.
* Zasada otwarte/zamknięte. Możesz wprowadzać nowe abstrakcje i implementacje niezależnie od siebie.
* Zasada pojedynczej odpowiedzialności. W abstrakcji możesz skupić się na wysokopoziomowej logice, zaś w implementacji na szczegółach platformy.

**Wady:**
* Kod może stać się bardziej skomplikowany gdy zastosuje się ten wzorzec w przypadku wysoce zwartej klasy.

### Powiązania z innymi wzorcami
* Most zazwyczaj wykorzystuje się od początku projektu, by pozwolić na niezależną pracę nad poszczególnymi częściami aplikacji. Z drugiej strony, Adapter jest rozwiązaniem stosowanym w istniejącej aplikacji w celu umożliwienia współpracy pomiędzy niekompatybilnymi klasami.
* Most, Stan, Strategia (i w pewnym stopniu Adapter) mają podobną strukturę. Wszystkie oparte są na kompozycji, co oznacza delegowanie zadań innym obiektom. Jednak każdy z tych wzorców rozwiązuje inne problemy. Wzorzec nie jest bowiem tylko receptą na ustrukturyzowanie kodu w pewien sposób, lecz także informacją dla innych deweloperów o charakterze rozwiązywanego problemu.
* Fabryka abstrakcyjna może być stosowana wraz z Mostem. Takie sparowanie jest użyteczne gdy niektóre abstrakcje zdefiniowane przez Most mogą współdziałać wyłącznie z określonymi implementacjami. W tym przypadku, Fabryka abstrakcyjna może hermetyzować te relacje i ukryć zawiłości przed kodem klienckim.
* Możliwe jest połączenie wzorców Budowniczy i Most: klasa kierownik pełni rolę abstrakcji, zaś poszczególni budowniczy stanowią implementacje.