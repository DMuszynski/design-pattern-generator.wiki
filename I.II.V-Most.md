# Most
Most jest strukturalnym wzorcem projektowym pozwalającym na rozdzielenie dużej klasy lub zestawu spokrewnionych klas na dwie hierarchie — abstrakcję oraz implementację. Nad obiema można wówczas pracować niezależnie.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/kreacyjne/1.Builder-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/kreacyjne/1.Builder-2.png?raw=true" />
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

